# How The Agent Uses Tools, Runs Them In Parallel, And Returns Results

This note explains the flow in this repo using the real code in:

- `packages/opencode/src/session/llm.ts`
- `packages/opencode/src/session/processor.ts`
- `packages/opencode/src/session/prompt.ts`
- `packages/opencode/src/session/message-v2.ts`
- `packages/opencode/src/tool/batch.ts`
- `packages/opencode/src/server/routes/session.ts`

If you are new to TypeScript, read the `TypeScript quick primer` section first.

---

## Big Picture

Think of the agent like a project manager in an office:

1. The user gives the manager a job.
2. The manager gives the job, available tools, and rules to the model.
3. The model says either:
   - "Here is my answer", or
   - "I need these tools first."
4. Each tool run gets tracked as its own record.
5. When tool results come back, they are added to the conversation history.
6. The model sees those results and continues working.
7. The backend exposes the updated message and parts through the session API.

So the core loop is:

`user message -> model stream -> tool calls -> tool results -> model continues -> final answer`

---

## The Main Pieces

### 1. `SessionPrompt.loop()`: the foreman

File: `packages/opencode/src/session/prompt.ts`

This is the main orchestration loop. It:

- loads prior messages
- chooses the model and agent
- resolves the tools the model is allowed to use
- starts a new assistant message
- calls `LLM.stream(...)`
- keeps looping until the model is actually done

Analogy: this is the floor supervisor deciding who works next.

---

### 2. `LLM.stream()`: the model call

File: `packages/opencode/src/session/llm.ts`

This function prepares:

- system prompt
- model settings
- headers
- tools
- message history

Then it calls `streamText(...)` from the AI SDK.

Important point: the tools are passed in as a map:

```ts
type StreamInput = {
  tools: Record<string, Tool>
}
```

That means:

- key = tool name like `"read"` or `"bash"`
- value = the executable tool definition

Analogy: the manager gives the worker a toolbox and labels every drawer.

---

### 3. `SessionProcessor.process()`: the event recorder

File: `packages/opencode/src/session/processor.ts`

This is where streamed model events are consumed one by one:

- `text-start`
- `text-delta`
- `tool-input-start`
- `tool-call`
- `tool-result`
- `tool-error`
- `finish-step`

Every tool call becomes a `tool` part in the message state.

Analogy: this is the clerk writing every action into the job logbook.

---

### 4. `MessageV2`

File: `packages/opencode/src/session/message-v2.ts`

This defines the stored shapes for:

- user messages
- assistant messages
- text parts
- reasoning parts
- tool parts

The most important one here is `ToolPart`:

```ts
type ToolPart = {
  type: "tool"
  callID: string
  tool: string
  state: ToolState
}
```

And `ToolState` can be:

- `pending`
- `running`
- `completed`
- `error`

So a tool call is not just "something happened". It is a state machine.

Analogy: like a delivery tracker:

- label created
- out for delivery
- delivered
- failed

---

## How A Normal Tool Call Works

Here is the flow in plain English.

### Step 1: the loop starts the model

`SessionPrompt.loop()` builds context and calls:

```ts
const stream = await LLM.stream({
  agent,
  user: lastUser,
  sessionID,
  model,
  tools,
  messages,
  abort,
  system: [],
})
```

### Step 2: the model emits tool events

The AI SDK stream can emit events like:

- `tool-input-start`
- `tool-call`
- `tool-result`

If the model wants two tools, those events appear twice with different IDs.

### Step 3: the processor records each tool

In `SessionProcessor.process()`:

- `tool-input-start` creates a pending `ToolPart`
- `tool-call` moves that part to `running`
- `tool-result` moves it to `completed`
- `tool-error` moves it to `error`

Conceptually it behaves like this:

```ts
if (event.type === "tool-call") {
  savePart({
    type: "tool",
    callID: event.toolCallId,
    tool: event.toolName,
    state: {
      status: "running",
      input: event.input,
    },
  })
}

if (event.type === "tool-result") {
  updatePart(event.toolCallId, {
    status: "completed",
    output: event.output.output,
  })
}
```

This is not the exact repo code, but it is the same idea.

---

## How Parallel Tool Calls Work

There are two meanings of "parallel" in this repo.

## A. Model-level parallel tool calls

This is the normal agent behavior.

The prompt explicitly encourages the model to do this when the calls are independent. For example:

- `read file A`
- `read file B`
- `grep for symbol X`

Those do not depend on each other, so the model can request them in one response.

Analogy: a manager asks three interns to inspect three different folders at the same time.

### What that looks like logically

The model may produce something like:

```ts
[
  {
    type: "tool-call",
    toolCallId: "call_1",
    toolName: "read",
    input: { filePath: "src/a.ts" },
  },
  {
    type: "tool-call",
    toolCallId: "call_2",
    toolName: "read",
    input: { filePath: "src/b.ts" },
  },
]
```

Each call has its own `toolCallId`, so the backend can track them separately.

### Where the backend keeps them separate

`SessionProcessor` stores them in:

```ts
const toolcalls: Record<string, MessageV2.ToolPart> = {}
```

So:

- key = tool call ID
- value = that tool's live state

That means parallel calls do not overwrite each other.

### How results come back

Later, result events arrive with the same `toolCallId`:

```ts
{
  type: "tool-result",
  toolCallId: "call_1",
  output: ...
}
```

The processor matches by ID, updates the right part, and stores the output.

So the real rule is:

`parallelism works because every tool call has its own ID and state record`

---

## B. Explicit backend parallelism with the `batch` tool

File: `packages/opencode/src/tool/batch.ts`

This is different.

Here the model calls **one tool** named `batch`, and the backend itself runs many tools in parallel using `Promise.all(...)`.

That is real backend fan-out.

### Real code pattern

This file does:

```ts
const results = await Promise.all(toolCalls.map((call) => executeCall(call)))
```

That means all `executeCall(...)` operations start together and the backend waits until all are done.

Analogy: instead of asking the worker to use one tool at a time, you hand one dispatcher a list of jobs and the dispatcher sends them all out at once.

### Simplified example

```ts
const jobs = [
  { tool: "read", parameters: { filePath: "src/a.ts" } },
  { tool: "read", parameters: { filePath: "src/b.ts" } },
  { tool: "grep", parameters: { pattern: "SessionPrompt" } },
]

const results = await Promise.all(jobs.map(runTool))
```

### Why this matters

Model-level parallel calls:

- the model asks for several tools in one turn
- the AI SDK/runtime coordinates them

`batch` tool parallel calls:

- one tool call enters the backend
- the backend manually launches several tool executions itself

Both are "parallel", but at different layers.

---

## Where The Provider Flag Fits

In the OpenAI Responses adapter, this repo also forwards a provider option that can allow the model/provider layer to emit parallel tool calls:

```ts
parallel_tool_calls: openaiOptions?.parallelToolCalls
```

That lives in:

- `packages/opencode/src/provider/sdk/copilot/responses/openai-responses-language-model.ts`

So there are really three layers to keep in mind:

1. Prompting layer: the prompt tells the model to make independent tool calls in parallel.
2. Provider transport layer: some providers support a `parallel_tool_calls` style flag.
3. Backend execution layer: tools are tracked separately by `toolCallId`, and the `batch` tool can use `Promise.all(...)` directly.

Analogy: the manager can encourage parallel work, the phone system can support placing multiple dispatches, and the warehouse can still track each shipment separately.

---

## How Results Get Returned To The Backend

This is the key part of your question.

### Short answer

The backend is already in the middle of the tool loop.

The model stream sends tool call and tool result events back into the backend runtime, and `SessionProcessor.process()` stores them as message parts.

So "returned to the backend" means:

1. provider/SDK emits `tool-call`
2. tool executes
3. provider/runtime emits `tool-result`
4. processor updates the stored `ToolPart`

### The storage shape

Each finished tool result becomes a stored part roughly like:

```ts
{
  type: "tool",
  callID: "call_1",
  tool: "read",
  state: {
    status: "completed",
    input: { filePath: "src/a.ts" },
    output: "...file contents...",
    time: {
      start: 123,
      end: 456,
    },
  },
}
```

That stored part is now backend state.

---

## How Results Get Returned Through The API

File: `packages/opencode/src/server/routes/session.ts`

The backend exposes session data through routes like:

- `POST /:sessionID/message`
- `GET /:sessionID/message`
- `GET /:sessionID/message/:messageID`

The route that sends a prompt is:

```ts
.post("/:sessionID/message", async (c) => {
  const msg = await SessionPrompt.prompt({ ...body, sessionID })
  stream.write(JSON.stringify(msg))
})
```

That returned `msg` is a `MessageV2.WithParts` object:

```ts
type WithParts = {
  info: Info
  parts: Part[]
}
```

So the API returns:

- the assistant message info
- all parts, including tool parts

If multiple parallel tools ran, you get multiple `tool` parts back in `parts[]`.

Analogy: the final package sent back by the backend is one envelope containing many report pages.

---

## How Previous Tool Results Go Back Into The Next Model Call

This part is easy to miss.

After tool execution, the next model step needs to *see* the tool outputs.

That is handled by `MessageV2.toModelMessages(...)`.

It converts stored conversation history into model-ready messages, including:

- assistant text
- tool calls
- tool results

So a stored completed tool part becomes a model message part like:

```ts
{
  type: "tool-read",
  state: "output-available",
  toolCallId: part.callID,
  input: part.state.input,
  output: part.state.output,
}
```

This is how the model can continue after tools finish.

Analogy: after the interns finish their research, their reports get stapled back into the case file before the manager reads it again.

---

## TypeScript Quick Primer

If JavaScript is like casual spoken English, TypeScript is that same English with labels attached so mistakes are caught earlier.

### 1. Type annotations

```ts
const n: number = 3
const name: string = "Ada"
```

This says:

- `n` must be a number
- `name` must be a string

### 2. Object types

```ts
type Job = {
  tool: string
  parameters: Record<string, unknown>
}
```

This means a `Job` object must have:

- `tool`
- `parameters`

### 3. Generics

You will see things like:

```ts
Record<string, MessageV2.ToolPart>
```

Read it as:

"an object whose keys are strings and whose values are `ToolPart`s"

Example:

```ts
const map: Record<string, number> = {
  a: 1,
  b: 2,
}
```

### 4. Union types

```ts
type Status = "pending" | "running" | "completed" | "error"
```

This means only those exact values are allowed.

That is why tool states are reliable.

### 5. `async` / `await`

```ts
const result = await fetchThing()
```

This means:

- start an asynchronous operation
- pause this function until it finishes

For parallel work, you often see:

```ts
const results = await Promise.all([a(), b(), c()])
```

That means:

- start all 3 now
- wait until all 3 finish

This is the core of backend parallel execution.

---

## A Real-World Mental Model

Use this model when reading the code:

- `SessionPrompt.loop()` = site manager
- `LLM.stream()` = talking to the worker
- `Tool` definitions = available machines in the workshop
- `SessionProcessor.process()` = event logger
- `MessageV2.ToolPart` = job ticket for one machine run
- `MessageV2.toModelMessages()` = putting finished reports back into the case file
- `server/routes/session.ts` = front desk API

When several tools run in parallel:

- each tool gets its own ticket
- each ticket has its own ID
- results update the matching ticket
- all tickets are returned as parts of the same assistant message

---

## Minimal End-To-End Example

Imagine the model needs two files.

### 1. The model asks for both tools

```ts
[
  { toolCallId: "1", toolName: "read", input: { filePath: "a.ts" } },
  { toolCallId: "2", toolName: "read", input: { filePath: "b.ts" } },
]
```

### 2. The processor creates two running tool parts

```ts
toolcalls["1"] = { tool: "read", state: { status: "running", input: { filePath: "a.ts" } } }
toolcalls["2"] = { tool: "read", state: { status: "running", input: { filePath: "b.ts" } } }
```

### 3. Results arrive independently

```ts
{ toolCallId: "2", output: "contents of b.ts" }
{ toolCallId: "1", output: "contents of a.ts" }
```

Notice they can finish in either order.

### 4. The backend matches by ID

```ts
update("2", "completed")
update("1", "completed")
```

### 5. The API returns one assistant message with two tool parts

```ts
{
  info: { role: "assistant", ... },
  parts: [
    { type: "tool", callID: "1", tool: "read", state: { status: "completed", ... } },
    { type: "tool", callID: "2", tool: "read", state: { status: "completed", ... } },
  ],
}
```

That is the cleanest way to think about parallel tool calls in this codebase.

---

## The Most Important Takeaways

1. The agent loop lives in `SessionPrompt.loop()`.
2. Tools are passed into `LLM.stream()` as a named map.
3. The streamed model emits `tool-call` and `tool-result` events.
4. `SessionProcessor.process()` stores each tool run as a separate `ToolPart`.
5. Parallel tool calls work because every call has its own `toolCallId`.
6. The `batch` tool is separate: it runs backend tool executions in parallel using `Promise.all(...)`.
7. API responses return one message plus many parts, so multiple parallel tool runs come back as multiple `tool` parts in `parts[]`.

If you want, the next useful follow-up would be a second note with a diagram of the exact call chain:

`HTTP route -> SessionPrompt.loop -> LLM.stream -> SessionProcessor -> MessageV2 storage -> API response`


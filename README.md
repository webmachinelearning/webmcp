# WebMCP 🧪

WebMCP makes it easy for web pages to expose their functionality as callable **tools**—regular JavaScript functions that can be discovered and run cleanly inside the browser.

That unlocks two things with a single, lightweight API:

- **AI agent collaboration:** Give browser-integrated agents, extensions, and embedded assistants structured, reliable actions on your page—reusing your existing client-side code and keeping the visible UI in sync, instead of relying on brittle DOM scraping or a separate backend MCP server.
- **Cross-window function calling:** Call functions directly across iframes and windows with rich JavaScript values (`Blob`, `Map`, `Date`, and more), without hand-rolling `postMessage()` protocols.

**[Specification](https://webmachinelearning.github.io/webmcp/)** · **[Implementation Status](./implementation-status.md)** · **[Best Practices](#best-practices)** · **[`webmcp-types`](https://www.npmjs.com/package/webmcp-types)** · **[`@w3c/webmcp-polyfill`](https://www.npmjs.com/package/@w3c/webmcp-polyfill)**

## Quick Start

A page registers tools on `window.toolManager`. Adding `naturalLanguageProperties` describes the tool for AI agents (with JSON schemas for its inputs and outputs), while omitting it registers a plain Web-to-Web tool that can pass any structured-cloneable value.

```js
// Register a tool on your page
await window.toolManager.registerTool({
  name: "add-todo",
  naturalLanguageProperties: {
    description: "Add a new item to the user's active todo list.",
    inputSchema: {
      type: "object",
      properties: { text: { type: "string" } },
      required: ["text"],
    },
    outputSchema: {
      type: "object",
      properties: { id: { type: "string" }, text: { type: "string" } },
    },
  },
  async execute({ text }) {
    return await addTodoItem(text);
  },
});
```

Built-in browser agents can now discover and invoke `add-todo` directly. Alternatively, another frame or window can discover and call tools using `ToolSource`:

```js
// Discover and call tools exposed by another window (e.g., an iframe or parent).
const source = new ToolSource(iframe.contentWindow);

source.addEventListener("change", async () => {
  const addTodo = source.tools.find((t) => t.name === "add-todo");
  if (!addTodo) return;

  const result = await addTodo.execute({ text: "Buy groceries" });
  console.log("Created todo:", result);
});
```

This is the core loop:

1. Register tools with `window.toolManager`.
2. Track a browsing context's tools with `ToolSource`.
3. Invoke discovered tools with `tool.execute()`.

The rest of this explainer walks through the motivation, lifecycle, cross-origin controls, error handling, and best practices.

## Motivation and Use Cases

The web platform is the world's largest gateway to information and capabilities. WebMCP serves two complementary layers built on the same browser-mediated invocation infrastructure:

1. **Web-to-Model (AI Agent Tools):** Today, external AI platforms integrate with services via bespoke **backend integrations**, such as [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) or [OpenAPI](https://www.openapis.org/), while browser-use agents fall back to observing the page through screenshots or accessibility snapshots and simulating human input. Backend integrations work well for server-side actions, but pose significant challenges for interactive web applications:
   - **UI Disintermediation & Context Loss:** Backend integrations take place directly between the agent and the service, bypassing the service's web UI / browser experience.
   - **Replication of State & Auth:** Web developers must replicate the user's state, active context, and authentication credentials on a separate server.
   - **Developer Burden:** Exposing a site's client-side capabilities requires writing a dedicated backend server, rather than reusing familiar client-side JavaScript.

   **WebMCP** introduces a client-side alternative. It allows web developers to define tools directly in the browser page's script, enabling visually rich, cooperative interplay between a user, a web page, and an agent with shared context.
2. **Web-to-Web (Generic Function Calling):** The base infrastructure in WebMCP is function calling/RPC, which authors currently polyfill over `postMessage()` with libraries like [Comlink](https://github.com/googlechromelabs/comlink). By making `naturalLanguageProperties` optional, WebMCP provides a first-class, origin-checked, cancellable RPC primitive that passes any structured-cloneable Web value (`Blob`, `Map`, `Date`, `ArrayBuffer`, etc.) without forcing JSON serialization or exposing internal tools to AI agents.

```mermaid
sequenceDiagram
    participant Page as Running Page<br/>index.html
    participant Agent as Browser-integrated<br/>AI agent
    participant AI as AI agent platform
    participant Service as Third-party origin<br/>example.com

    Agent->>AI: 1. Send user prompt
    AI-->>Agent: 2. Inspect or act on<br/>the current page
    Agent->>Page: 3. Invoke page-provided<br/>WebMCP tool
    Page->>Service: 4. Make API call as needed
    Service-->>Page: API response
    Page->>Page: 5. Update application state<br/>and visible UI
    Page-->>Agent: 6. WebMCP tool result
    Agent-->>AI: Tool result

    Note over Page,Agent: Site-owned code performs the<br/>action and keeps its UI in sync
```

The proposed API will not conflict with existing automation techniques. If an agent or assistive tool finds that the task it is trying to accomplish is not achievable through the WebMCP tools that the page provides, then it can fall back to general-purpose browser automation to try and accomplish its task.

### Goals and Non-Goals

**Goals:**
- **Enable human-in-the-loop workflows**: Support cooperative scenarios where users delegate tasks to AI agents while maintaining visibility, history, and control over web pages.
- **Simplify AI agent integration**: Enable AI agents to be more reliable and helpful by interacting with web sites through well-defined client-side tools instead of through brittle UI actuation (DOM scraping, simulated clicks).
- **Prevent web content disintermediation**: Prevent disintermediation of web apps by backend integrations by adapting front-ends for use by agents, rather than replacing them.
- **Code reuse**: Any task that a user can accomplish through a page's UI can be turned into a tool by reusing much of the page's existing client-side code.
- **Web-native cross-context RPC**: Provide a clean, cancellable function-calling primitive across frames and windows with structured-cloneable inputs and outputs.
- **Improve accessibility through agents**: Enable agents to assist users of accessibility technology. WebMCP itself is not designed for ingestion by accessibility technology, nor is it designed to interact directly with a page's accessibility tree; rather, it enables agents to act as highly capable intermediaries (see [Issue #91](https://github.com/webmachinelearning/webmcp/issues/91)).
- **Headless browsing scenarios**: Tools exposed for human-in-the-loop can also be used for task completion in headless scenarios, and are particularly useful when switching between human-in-the-loop and headless experiences.

**Non-Goals:**
- **Fully autonomous workflows**: The API is not intended for fully autonomous agents where a browser UI is not present; it is meant to be a client-side implementation that can also call server-side APIs. It would not make sense for purely server-side task completion.
- **Replacement of backend integrations**: WebMCP is designed to complement, not replace, existing backend-focused protocols like MCP.
- **Replacement of human interfaces**: The human web interface remains primary; agent tools augment rather than replace user interaction.

## Core Concepts

WebMCP is structured around three `SecureContext` interfaces:

- **`window.toolManager` (`ToolManager`)** — Registers tools on the current document and signals async tool readiness.
- **`new ToolSource(windowProxy, options)` (`ToolSource`)** — Tracks the tools exposed by a target browsing context (`iframe.contentWindow`, `window.parent`, `window.top`, `window.opener`, or `window.open()`) across navigations and BFCache restores.
- **`Tool`** — An immutable snapshot handle in the caller's realm bound to one specific tool registration, with `tool.execute(input, options)` to run it.

Every tool call follows the same lifecycle: **Register** (`toolManager.registerTool`) → **Discover** (browser agent or `ToolSource`) → **Invoke** (`tool.execute`) → **Execute** (`execute(input, { signal })` in the owner's document) → **Respond or Reject** (result value or `ToolExecutionError`).

| Aspect | Generic Tools (Web-to-Web) | Model-Facing Tools (Web-to-Model) |
|---|---|---|
| Registration | Omit `naturalLanguageProperties` | Provide `naturalLanguageProperties` (`description`, `inputSchema`, `outputSchema`, optional `title` & `annotations`) |
| Input & output types | Any [structured-cloneable](https://html.spec.whatwg.org/C#serializable-objects) value (`Blob`, `Map`, `Date`, etc.); `undefined` result stays `undefined` | JSON values only; `undefined` result becomes `null` |
| Visible to browser agent? | No | Yes |
| Visible to Web callers (`ToolSource`)? | Yes (same-origin + `exposedToOrigins`) | Yes (same-origin + `exposedToOrigins`) |

## Registering Tools (`window.toolManager`)

### Model-Facing Tools (`naturalLanguageProperties`)

Call `window.toolManager.registerTool(tool, options)` with `naturalLanguageProperties` to register a tool that both the browser's built-in agent and authorized Web callers can discover and invoke.

- **`name`** (required): `1`–`128` characters matching `[A-Za-z0-9_.-]`, unique within the document.
- **`naturalLanguageProperties.title`** (optional): Short human-readable label for user-agent UI (recommended to localize to `navigator.language`).
- **`naturalLanguageProperties.description`** (required, non-empty): Natural language description telling agents what the tool does and when to call it.
- **`naturalLanguageProperties.inputSchema` / `outputSchema`** (required): JSON-serializable objects describing the expected input and output using [JSON Schema](https://json-schema.org/draft/2020-12/json-schema-core.html).
- **`naturalLanguageProperties.annotations`** (optional): Behavioral hints in [`ToolAnnotations`](https://webmachinelearning.github.io/webmcp/#dictdef-toolannotations). Each one defaults to `"unknown"`, so agents can tell a hint the author left out apart from one they chose:

| Annotation | Values |
|---|---|
| `effectHint` | `"none"`: the tool only reads data and does not modify state. `"modifies"`: the tool changes state, but nothing significant (e.g. adding an item to a cart). `"consequential"`: executing the tool causes significant, real-world, or non-reversible side effects (e.g. buying the items in a cart, transferring funds). |
| `outputTrustHint` | `"trusted"`: the page author vouches for the tool's output. `"untrusted"`: the tool's output includes data the page author considers untrusted. |
| `audienceHint` | `"user"`: intended for end-user interactions. `"developer"`: intended for developer tooling, such as debugging or testing. |

```js
await window.toolManager.registerTool({
  name: "order-prints",
  naturalLanguageProperties: {
    title: "Order Prints",
    description: "Starts checkout to print and ship the current flyer design.",
    inputSchema: {
      type: "object",
      properties: {
        copies: { type: "integer", description: "Number of copies (1–1000)." },
        pageSize: { type: "string", enum: ["Letter", "Legal", "A4"] },
      },
      required: ["copies"],
    },
    outputSchema: {
      type: "object",
      properties: {
        checkoutUrl: { type: "string" },
      },
      required: ["checkoutUrl"],
    },
    annotations: { effectHint: "consequential" },
  },
  async execute({ copies, pageSize = "Letter" }) {
    const checkoutUrl = await startPrintCheckout({ copies, pageSize });
    return { checkoutUrl };
  },
});
```

`registerTool()` returns a `Promise<undefined>` that resolves once the browser records the registration. It rejects with `InvalidStateError` (inactive document, duplicate or invalid `name`, or empty `description`), `TypeError` (invalid/unserializable schema object), `SecurityError` (non-trustworthy origin in `exposedToOrigins` or `composedUnderAncestorOrigins`, or `"*"` mixed with origins), or `signal.reason` if `options.signal` is already aborted.

### Generic Web-to-Web Tools (Structured-Cloneable I/O)

Omit `naturalLanguageProperties` when a tool is meant only for other documents (such as a parent page and an embedded editor iframe). These tools are never exposed to the browser agent, and both `inputObject` and the return value are transferred with structured cloning (like `postMessage()`):

```js
await window.toolManager.registerTool({
  name: "render-thumbnail",
  async execute({ imageBlob, width }, { signal }) {
    const bitmap = await createImageBitmap(imageBlob, { resizeWidth: width });
    const canvas = new OffscreenCanvas(bitmap.width, bitmap.height);
    canvas.getContext("2d").drawImage(bitmap, 0, 0);
    signal.throwIfAborted();
    return {
      thumbnail: await canvas.convertToBlob({ type: "image/webp" }),
      renderedAt: new Date(),
    };
  },
}, { exposedToOrigins: ["https://host.example"] });
```

Input must still be an `object` (omitted input defaults to `{}`), while the return value can be any structured-cloneable JavaScript value—including `undefined`, `Blob`, `Map`, `Set`, `Date`, `ArrayBuffer`, or `ImageData`. Transfer lists are not supported yet ([Issue #432](https://github.com/webmachinelearning/webmcp/issues/432)).

### Lifecycle: Unregistration, Readiness, and Cancellation

- **Unregistering (`options.signal`):** Pass an `AbortSignal` to `registerTool()`; aborting it unregisters the tool without cancelling invocations that are already in flight. To change a tool's description or schemas, abort the old registration and register a new one.
- **Async tool readiness (`waitForToolsUntil`):** If your app registers tools asynchronously on startup, call `window.toolManager.waitForToolsUntil(promise)` so browser agents wait (up to an implementation-defined timeout) before querying the initial tool list. Calling it multiple times extends readiness until all passed promises settle.

```js
window.toolManager.waitForToolsUntil(
  loadUserPermissions().then((perms) => registerInitialTools(perms))
);
```

- **Handling cancellation:** Every `execute(inputObject, { signal })` invocation receives an `AbortSignal` that aborts if the caller cancels.

## Discovering and Executing Tools (`ToolSource` and `Tool`)

### Tracking a Context's Tools (`ToolSource`)

Construct a [`ToolSource`](https://webmachinelearning.github.io/webmcp/#tool-source-interface) with any `WindowProxy` your document holds (`iframe.contentWindow`, `window.parent`, `window.top`, `window.opener`, or a popup from `window.open()`):

```js
const stopTracking = new AbortController();
const toolSource = new ToolSource(iframe.contentWindow, {
  fromOrigins: ["https://widget.example"],
  signal: stopTracking.signal,
});

toolSource.addEventListener("change", () => {
  // FrozenArray<Tool>, sorted by name, replaced whenever the visible tool set changes.
  renderAvailableTools(toolSource.tools);
});
```

Key behaviors:
- **Asynchronous initial snapshot:** `toolSource.tools` starts empty on construction and is populated asynchronously in a task that fires `change` (if any tools are visible).
- **Survives navigations and BFCache:** A `ToolSource` is bound to the target's browsing context, not a single `Document`, so it keeps tracking across same-origin and cross-origin navigations (revealing tools only when the active document's origin is allowed and opts in) and across BFCache restores.
- **Stopping:** Aborting `options.signal` (or unloading the consumer document) stops tracking permanently, empties `toolSource.tools`, and fires a final `change` event if it was non-empty. `toolSource.source` keeps returning the `WindowProxy` even after the target browsing context is closed (`toolSource.source.closed === true`).
- **Inspecting a `Tool`:** Each `Tool` exposes `name`, `title`, `description`, `inputSchema`, `outputSchema`, `annotations`, `origin`, and `source` (`WindowProxy?`, becoming `null` if the registering document is no longer fully active). For generic tools without `naturalLanguageProperties`, `title` and `description` are `""`, and `inputSchema`, `outputSchema`, and `annotations` are `null`.

### Executing and Cancelling (`Tool#execute()`)

Call `await tool.execute(inputObject, { signal })` to invoke a tool. Each `Tool` handle identifies the exact registration from which it was created: if that tool is unregistered and re-registered under the same name, calling `execute()` on the stale handle rejects with `NotFoundError` rather than silently running the new tool with old assumptions. Omitting `inputObject` passes `{}`.

```js
const callController = new AbortController();
stopButton.addEventListener("click", () => callController.abort(), { once: true });

const result = await searchTool.execute(
  { query: "spring flyer" },
  { signal: callController.signal }
);
```

For model-facing tools, `inputObject` is serialized to JSON and parsed in the tool's realm, and the return value is serialized to JSON and parsed back into the caller's realm (`undefined` becomes `null`). For generic tools, both input and result are structured-cloned directly across realms (`undefined` stays `undefined`).

### Error Handling (`ToolExecutionError` vs. Platform Errors)

When a tool's `execute()` callback rejects (or throws), the caller's `tool.execute()` promise rejects with a [`ToolExecutionError`](https://webmachinelearning.github.io/webmcp/#tool-execution-error-interface), a `DOMException` subclass whose `message` is the rejection reason's message and whose `cause` is a structured clone of the rejection reason itself, created in the caller's realm. So an `Error` stays an `Error` of the right type, a `DOMException` stays a `DOMException`, and a plain object keeps its data, as it would across `postMessage()`. The one difference is that `Error`s in the clone have no `stack`, which could otherwise reveal the tool owner's script URLs to a cross-origin caller, even though the tool's author never chose to send them. Otherwise, the rejection reason is forwarded in full; a tool that does not want internal details to reach a cross-origin caller rejects with a value that contains only what the caller should see, as it would with `postMessage()`.

`ToolExecutionError` is not constructible from script, and every rejection from a tool is wrapped in one, so a tool cannot make `tool.execute()` reject with something that looks like a failure the browser produced (`NotFoundError`, `AbortError`, ...). That is the only distinction the wrapper draws: `e instanceof ToolExecutionError` means "the tool said no, and here is why", which is what an agent should feed back to the model; anything else is an error produced by the platform.

`ToolExecutionError` is itself serializable, like `DOMException`, and its `cause` comes along when it is cloned. So errors chain through nested tool calls: a tool that calls another tool and rejects with the `ToolExecutionError` it got (for example, by not catching it) gives its own caller a `ToolExecutionError` whose `cause` is that error, with the original rejection reason still inside.

For the full list of platform exceptions (such as `NotFoundError`, `AbortError`, `DataCloneError`, and `OperationError`), see the specification's [tool execution error table](https://webmachinelearning.github.io/webmcp/#tool-execution-error) and [`Tool#execute()`](https://webmachinelearning.github.io/webmcp/#dom-tool-execute).

```js
try {
  const data = await tool.execute({ date: "2020-01-01" });
  return { ok: true, data };
} catch (err) {
  if (err instanceof ToolExecutionError) {
    // Tool itself rejected — forward message/cause to the agent.
    return { ok: false, error: err.message, details: err.cause };
  }
  // Platform error (unregistered, aborted, permission denied, clone error, etc.).
  throw err;
}
```

### Cross-Origin Access

Cross-origin tool sharing requires **two-sided opt-in**:
1. The **provider** lists allowed trustworthy origins in `registerTool(tool, { exposedToOrigins: ["https://agent.example"] })`. Same-origin documents are always allowed; tools with `naturalLanguageProperties` are also exposed to the browser's built-in agent (see [built-in agent exposure](#built-in-agent-default-exposure)).
2. The **consumer** lists expected trustworthy origins in `new ToolSource(win, { fromOrigins: ["https://app.example"] })`. An empty `fromOrigins` list exposes only same-origin tools.

WebMCP's APIs are available in every secure-context document, including cross-origin iframes; no permissions policy gates them. Which documents can discover and run a tool is controlled only by `exposedToOrigins` and `fromOrigins`.

Exposing an iframe's tools to the browser's built-in agent is a separate decision, and requires opt-in from both sides. The embedder delegates the [`tool-composition` Permissions Policy](https://webmachinelearning.github.io/webmcp/#permissions-policy) feature, which is enabled for same-origin iframes by default:

```html
<iframe src="https://chat-bot-provider.example/" allow="tool-composition"></iframe>
```

And the embedded document lists the cross-origin ancestors it accepts in `composedUnderAncestorOrigins` (`["*"]` accepts any ancestor; the default, `[]`, only allows same-origin ancestors):

```js
await window.toolManager.registerTool({ /* ... */ }, {
  composedUnderAncestorOrigins: ["https://app.example"]
});
```

A `Permissions-Policy: tool-composition=()` header keeps the tools of the page and of every iframe in it from being exposed to the built-in browser agent.

Currently, `Tool#execute()` is scoped to documents in the same traversable navigable (same tab/frame tree; cross-tab/popup execution is tracked in [Issue #227](https://github.com/webmachinelearning/webmcp/issues/227)), and opaque origins are not yet supported ([Issue #349](https://github.com/webmachinelearning/webmcp/issues/349)).

## End-to-End Examples

### 1. Interactive Web App with Dynamic Tools for a Browser Agent

Register tools that reflect the current view, update the visible UI when called, and mark irreversible actions with `effectHint: "consequential"`:

```js
let editorToolsController = null;

async function enterDesignEditor(design) {
  editorToolsController = new AbortController();
  const { signal } = editorToolsController;

  await window.toolManager.registerTool({
    name: "update-flyer-text",
    naturalLanguageProperties: {
      title: "Update Flyer Text",
      description: "Updates the title or event details on the active flyer canvas.",
      inputSchema: {
        type: "object",
        properties: {
          title: { type: "string", description: "Main headline text." },
          details: { type: "string", description: "Date, time, and venue." },
        },
      },
      outputSchema: {
        type: "object",
        properties: { updatedFields: { type: "array", items: { type: "string" } } },
        required: ["updatedFields"],
      },
    },
    execute({ title, details }) {
      const updatedFields = [];
      if (title !== undefined) { design.setTitle(title); updatedFields.push("title"); }
      if (details !== undefined) { design.setDetails(details); updatedFields.push("details"); }
      renderCanvas(design); // Keep visual UI synchronized with tool state.
      return { updatedFields };
    },
  }, { signal });
}

function leaveDesignEditor() {
  editorToolsController?.abort(); // Automatically removes editor-only tools.
  editorToolsController = null;
}
```

### 2. Cross-Origin Embedded Agent Calling Parent Page Tools

```html
<!-- Parent page (https://shop.example) -->
<iframe id="assistant" src="https://assistant.example/"></iframe>
<script type="module">
  await window.toolManager.registerTool({
    name: "filter-catalog",
    naturalLanguageProperties: {
      description: "Filters the visible product grid by category and maximum price.",
      inputSchema: {
        type: "object",
        properties: {
          category: { type: "string", enum: ["dresses", "jackets", "shoes"] },
          maxPriceUsd: { type: "number" },
        },
        required: ["category"],
      },
      outputSchema: {
        type: "object",
        properties: { matchCount: { type: "integer" } },
        required: ["matchCount"],
      },
      annotations: { effectHint: "none" },
    },
    execute({ category, maxPriceUsd }) {
      if (maxPriceUsd !== undefined && maxPriceUsd <= 0) {
        throw new RangeError("maxPriceUsd must be positive.");
      }
      const matches = applyCatalogFilter({ category, maxPriceUsd });
      return { matchCount: matches.length };
    },
  }, { exposedToOrigins: ["https://assistant.example"] });
</script>
```

```js
// Embedded assistant (https://assistant.example)
const parentTools = new ToolSource(window.parent, {
  fromOrigins: ["https://shop.example"],
});

parentTools.addEventListener("change", () => {
  syncModelToolDefinitions(parentTools.tools);
});

async function runTool(name, args, signal) {
  const tool = parentTools.tools.find((t) => t.name === name);
  if (!tool) throw new Error(`Tool "${name}" is not currently available.`);
  return tool.execute(args, { signal });
}
```

## Best Practices

Designing tools for AI agents requires different considerations than building traditional user interfaces or server-side APIs. For comprehensive guidance, see the [Chrome WebMCP Best Practices guide](https://developer.chrome.com/docs/ai/webmcp/best-practices) and [Creating Security-Minded Tools](https://developer.chrome.com/docs/ai/webmcp/secure-tools). Key recommendations include:

### Tool Strategy and Budget

- **Mind the tool budget and context window**: While the WebMCP specification does not define an arbitrary architectural limit on how many tools a page can register, AI models have finite context windows. Every registered tool (its name, description, and input schema) consumes tokens in the model prompt, adds to inference latency, and increases the potential for tool confusion or hallucination. Exposing too many tools (e.g., dozens or hundreds) can severely degrade agent performance or lead agent browsers to drop tools or fail to process them.
- **Single responsibility**: Each tool should represent a single, well-defined function. Avoid registering overlapping or redundant tools that perform similar actions, as this confuses the agent during tool selection.
- **Manage tool registration dynamically**: Rather than registering a large catalog of tools upfront, dynamically register tools relevant to the active page state or workflow, and unregister them when no longer applicable by aborting the `AbortSignal` passed to `registerTool()`.
- **Default to static registration for simple apps**: For simpler web applications with a handful of tools, static registration on page load is recommended. Dynamic lifecycle management is most valuable for complex, multi-state applications.
- **Trust the agent**: Frame tool descriptions around what the tool accomplishes and what inputs it requires, rather than trying to enforce rigid step-by-step procedural chains through prompt text.

### Keeping agent-facing parts of a tool definition updated

- **A tool's implementation can be dynamic**: As long as a tool's name, description, and input schema remain accurate, its `execute` callback can delegate to another function that an application can change over time. The tool does not need to be re-registered merely because its implementation changes.
- **Re-register changed agent-facing metadata**: A tool's name, description, and input schema are loaded into the model's context statically. To change them, unregister the tool and re-register it with updated information for the model to consume. Unregistration and registration each produce a `change` event on any observing `ToolSource`, so consumers can refresh their tool list accordingly.
- **Validation at execution time**: A tool's input schema is consumed by the model when the tool was first observed, but application state can change before the tool is invoked. The tool's `execute` callback should still validate current inputs, authorization, and preconditions before running.

WebMCP does not currently define an in-place `updateTool()` method, lazy schemas, or disabled and grouped tool states. See [issue #167](https://github.com/webmachinelearning/webmcp/issues/167) and [issue #255](https://github.com/webmachinelearning/webmcp/issues/255) for more discussion.

### Clear Language and Semantic Naming

- **Precise verbs and distinctions**: Distinguish immediate execution from initiating a workflow (e.g., `create-event` to immediately book an event vs. `start-event-creation` to navigate to an event form).
- **Positive, descriptive instructions**: Tool descriptions should clearly state what the tool does and when to use it. Prefer positive framing ("This tool searches products by keyword...") over negative constraints ("Do not use this for orders").

### Minimize Cognitive Computing for the Model

- **Accept raw user input**: Do not require the model to perform mental math, convert time zones, or transform complex strings. Accept raw input where reasonable and handle normalization in your client code.
- **Use self-explanatory enum values and types**: Prefer natural language strings in enums (e.g., `shippingMethod: "express"`) rather than arbitrary internal IDs (e.g., `shippingId: 1`).
- **Document schemas with descriptions**: Provide helpful `description` fields on all input parameters in `inputSchema` to help the agent supply appropriate values.

### Reliability and Error Handling

- **Validate strictly in code, loosely in schema**: Schema constraints provide hints to models, but strict schema validation failures can cause agents to stall. Perform detailed validation in your `execute` handler and throw clear, actionable errors (surfaced via `ToolExecutionError`) so the agent can self-correct and retry with valid arguments.
- **Handle rate limits and failures gracefully**: If an action is rate-limited or fails, return an informative error message or instruct the agent to ask the user to complete the task manually in the UI.
- **Synchronize visual UI state**: Ensure the web page's visual UI updates immediately to reflect actions taken by tools. AI agents and human users collaborate in the same browser session, so shared, synchronized state is essential.

## Alternatives Considered

### 1. Direct Adoption of the Backend MCP Specification

We considered directly adopting the full Model Context Protocol (MCP) spec in the browser without creating a web-native API. However:
- MCP was built primarily for server-to-client and stdio/SSE process communication. It lacks native web concepts like origins, standard browser permissions, DOM integration, and tab-level lifecycle management.
- Coupling a web API directly to an actively evolving backend protocol would hinder backward compatibility and platform stability.

Instead, WebMCP derives direct inspiration and shares a **common vocabulary** with MCP (e.g., tools, schemas, parameters), but provides a form-fitting, client-safe solution designed natively for the web platform.

### 2. Static Declarative Manifests

We considered declaring tools solely inside static manifest files (like the Web App Manifest). While useful for offline or background discovery:
- Static manifests prevent web developers from dynamically adding, updating, or removing tools based on the active page state or user authentication status.
- Manifests cannot contain executable code, meaning developers would still need an imperative way to register execution handlers.

Our current approach allows imperative script-based registration, with the potential for static declarations to be layered on in the future.

### 3. Event-Based Tool Execution (`'toolcall'`)

Another alternative was to handle tool execution exclusively via window-level events:

```js
document.agent.addEventListener('toolcall', async (e) => {
  if (e.name === 'add-todo') {
    e.respondWith(handleAddTodo(e.arguments));
  }
});
```
- *Disadvantages*: This approach separates a tool's schema declaration from its implementation, making it harder to keep definitions and code in sync. It also leads to large `switch-case` statement blocks in event handlers.
- *Hybrid Approach*: We may still consider a hybrid model where a `"toolcall"` event is dispatched on the window *before* falling back to executing the registered imperative `execute` callback, allowing advanced interception.

### 4. Other Tool Discovery Shapes

Before settling on `ToolSource`, we explored `document.modelContext.getTools()` (which coupled discovery to the whole frame tree), a cross-origin `Window#getTools()` method (whose same-origin return objects would live in the target's realm instead of the caller's), and a `ToolObserver` callback interface (which diverged from the TAG's preference for `EventTarget` when tracking a single source is the common case). `ToolSource` keeps `.tools` and `change` events on one `EventTarget` in the caller's realm, surviving navigations in the target browsing context.

## Prior Art

- **Model Context Protocol (MCP)**: Developed by Anthropic, MCP is supported by Claude Desktop and enables applications to connect with AI models.
- **WebMCP (MCP-B)**: An open-source project (see [MCP-B](https://mcp-b.ai/)) implementing browser tab and extension transports for local in-page communication.
- **OpenAPI**: The standard specification for describing HTTP APIs, used in platform-specific extensions like ChatGPT Actions.
- **Comlink**: A library (see [Comlink](https://github.com/googlechromelabs/comlink)) providing RPC-style function calling over `postMessage()`.
- **Agent2Agent (A2A) Protocol**: A protocol focused on connecting distinct autonomous AI agents to one another.

## Security and Privacy Considerations

Interacting with AI agents crosses traditional trust boundaries. Security, privacy, permissions policy, and origin isolation are crucial aspects of this proposal.

For our current considerations, refer to the [Security and Privacy Considerations](https://webmachinelearning.github.io/webmcp/#security-privacy) section of the specification and the [Security & Privacy Questionnaire](./security-privacy-questionnaire.md).

## Future Work and Open Questions

As the WebMCP proposal continues to evolve with community and stakeholder feedback, we are tracking several active design discussions and technical challenges:

- **Input and output schema validation**: Investigating native validation of tool inputs and outputs against a defined JSON Schema 2020-12 subset before invoking the page's JS execution callback, or letting the output reach the model. See [Issue #92](https://github.com/webmachinelearning/webmcp/issues/92) and the [draft schema-validation proposal](https://gist.github.com/domfarolino/5d847e7a0638fa67a866a4b1c5d7381f).

- **Multimodal input/output and JSON-compatible Web types**: AI agents are increasingly multimodal, and we should consider how tools can consume binary media as inputs and return them as outputs (e.g., `ImageData`, audio, streams, media blobs) via standardized JSON-compatible mappings. See [Issue #41](https://github.com/webmachinelearning/webmcp/issues/41), [Issue #86](https://github.com/webmachinelearning/webmcp/issues/86), [Issue #81](https://github.com/webmachinelearning/webmcp/issues/81), and [Prompt API: Multimodal inputs](https://github.com/webmachinelearning/prompt-api#multimodal-inputs).

- **Cross-document tool response**: How should WebMCP handle tool responses when a tool (a form submission, for example) causes the page to navigate to another document? See [Issue #135](https://github.com/webmachinelearning/webmcp/issues/135) and the [Continuations Explainer](./continuations-explainer.md).

- **Built-in agent exposure by default**: <p id=built-in-agent-default-exposure>The [`exposedToOrigins`](https://webmachinelearning.github.io/webmcp/#dom-toolmanagerregistertooloptions-exposedtoorigins) array only takes origins, but we're considering introducing a new keyword like `native-agent`, letting authors control a tool's exposure to a built-in agent. The running idea is that by default in the top-level document, a missing `exposedToOrigins` array would expose tools to the built-in agent, and in iframes, a missing `exposedToOrigins` array would not expose tools to the built-in agent (see [Issue #406](https://github.com/webmachinelearning/webmcp/issues/406)). For cross-origin iframes, both sides already opt in through the `tool-composition` permissions policy and `composedUnderAncestorOrigins`; Web-to-Web access is governed solely by `exposedToOrigins` and `fromOrigins`.</p>

- **Transferable/streamable tool inputs and outputs**: AI models inherently support streaming data. WebMCP should consider enabling streaming tool inputs and outputs (such as chunked generation or large data transfers) without blocking on a massive copy, as well as supporting transferable values in `Tool#execute()`. See [Issue #82](https://github.com/webmachinelearning/webmcp/issues/82), [Issue #432](https://github.com/webmachinelearning/webmcp/issues/432), [MCP discussion](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions/263), and [MCP Apps streaming tool inputs](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx#notifications-host--view).

- **Composed tool sets and cross-tab execution**: Collecting tools from relevant descendant frames (solving query-root frame selection and Shadow DOM encapsulation so embedders don't leak internal frames) and executing tools across tabs or popups. See [Issue #227](https://github.com/webmachinelearning/webmcp/issues/227).

- **Worker and Service Worker integration**: Extending `ToolManager` to `WorkerGlobalScope` (and letting `ToolSource` observe a `Worker`), and extending WebMCP to background Service Workers to allow agents to discover and invoke tools on sites the user doesn't currently have open—detailed in the supplementary [Service Workers Explainer](./docs/service-workers.md).

- **`Tool` handle serialization**: Allowing `Tool` handles to be passed via `postMessage()` so a document brokering a worker's or subframe's tools can hand consumers direct handles without proxying every call.

- **API shape refinements**: Grouping `Tool`'s natural-language metadata under `tool.naturalLanguageProperties`, dropping default `false` values on `ToolAnnotations` ([Issue #53](https://github.com/webmachinelearning/webmcp/issues/53)), and wildcard origins in `exposedToOrigins`/`fromOrigins` ([Issue #317](https://github.com/webmachinelearning/webmcp/issues/317)).

- **Skills Integration**: Determining if the author should expose a higher-level "skill" to help the agent coordinate multiple related tools to fulfill a user journey. See [Issue #161](https://github.com/webmachinelearning/webmcp/issues/161) and the supplementary [Skills Explainer](./docs/skills.md), which proposes letting a document register skills that the browser exposes in the entry format of the MCP Skills extension ([SEP-2640](https://modelcontextprotocol.io/seps/2640-skills-extension)).

- **User prompting and elicitation**: Exploring a way for a tool to prompt the user for confirmation when tools require explicit user authorization. This could be done by delegating to the agent and its harness, or by invoking native browser permission dialogue outside of the agent loop. See [Issue #165](https://github.com/webmachinelearning/webmcp/issues/165) and [Issue #50](https://github.com/webmachinelearning/webmcp/issues/50) for discussion about the `ModelContextClient` interface.

- **Tool progress reporting**: For long-running tasks (e.g., batch processing or generating content), the agent may want a way to track a tool's progress. We are exploring how this intersects with the established [MCP Progress](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/progress) specification.

- **Declarative HTML `<form>` API**: Exploring synthesizing tool definitions from HTML `<form>` elements as a complement to the imperative API. See the [Declarative API Explainer](./declarative-api-explainer.md).

## Acknowledgments

> First published August 13, 2025
>
> Brandon Walderman <code>&lt;brwalder@microsoft.com&gt;</code><br>
> Leo Lee <code>&lt;leo.lee@microsoft.com&gt;</code><br>
> Andrew Nolan <code>&lt;annolan@microsoft.com&gt;</code><br>
> David Bokan <code>&lt;bokan@google.com&gt;</code><br>
> Khushal Sagar <code>&lt;khushalsagar@google.com&gt;</code><br>
> Hannah Van Opstal <code>&lt;hvanopstal@google.com&gt;</code>

Since then, the specification draft has evolved significantly, primarily driven by [Dominic Farolino](https://github.com/domfarolino).

Many thanks to [Alex Nahas](https://github.com/MiguelsPizza) and [Jason McGhee](https://github.com/jasonjmcghee/) for sharing their valuable [implementation](https://github.com/MiguelsPizza/WebMCP) [experience](https://github.com/jasonjmcghee/WebMCP).

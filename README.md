# WebMCP 🧪

WebMCP lets web pages expose client-side JavaScript functions as **tools** that can be discovered and invoked in a browser-mediated, origin-aware way—both by **AI agents** (built into the browser, running in extensions, or embedded in pages/iframes) and by **other web documents** as a structured-clone RPC primitive.

- **[Specification](https://webmachinelearning.github.io/webmcp/)** · **[Implementation Status](./implementation-status.md)** · **[Best Practices](#best-practices)**
- **Packages:** [`webmcp-types`](https://www.npmjs.com/package/webmcp-types) (TypeScript definitions) · [`@w3c/webmcp-polyfill`](https://www.npmjs.com/package/@w3c/webmcp-polyfill) (polyfill)
- A complementary [declarative HTML `<form>` API](./declarative-api-explainer.md) is also being explored separately.

## Quick Start

Register a tool on `window.toolManager` (add `naturalLanguageProperties` to expose it to AI agents; omit it for generic Web-to-Web RPC):

```js
// Provider document (e.g., https://app.example)
const controller = new AbortController();

await window.toolManager.registerTool({
  name: "add-todo",
  naturalLanguageProperties: {
    title: "Add Todo",
    description: "Add a new item to the user's active todo list.",
    inputSchema: {
      type: "object",
      properties: {
        text: { type: "string", description: "The todo item text." },
      },
      required: ["text"],
    },
    outputSchema: {
      type: "object",
      properties: {
        id: { type: "string" },
        text: { type: "string" },
      },
      required: ["id", "text"],
    },
  },
  async execute({ text }, { signal }) {
    const item = await addTodoItem(text, { signal });
    return { id: item.id, text: item.text };
  },
}, {
  exposedTo: ["https://agent.example"],
  signal: controller.signal,
});

// Unregister later when the tool is no longer applicable:
// controller.abort();
```

Discover and invoke tools from another browsing context with `ToolSource` and `Tool#execute()`:

```js
// Consumer document (e.g., https://agent.example)
const source = new ToolSource(window.parent, {
  fromOrigins: ["https://app.example"],
});

source.addEventListener("change", async () => {
  const addTodo = source.tools.find((t) => t.name === "add-todo");
  if (!addTodo) return;

  try {
    const result = await addTodo.execute({ text: "Buy groceries" });
    console.log("Created todo:", result);
  } catch (err) {
    if (err instanceof ToolExecutionError) {
      // Userland failure from the tool itself — safe to surface to the model.
      console.warn("Tool rejected:", err.message, err.cause);
    } else {
      // Platform/transport error (e.g. NotFoundError, AbortError, DataCloneError).
      console.error("Execution failed:", err);
    }
  }
});
```

## Motivation and Use Cases

WebMCP serves two complementary layers built on the same browser-mediated invocation infrastructure:

1. **Web-to-Model (AI Agent Tools):** Today, external AI platforms integrate with services through server-side protocols like [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) or [OpenAPI](https://www.openapis.org/), while in-browser agents fall back to brittle DOM scraping and simulated clicks. Backend integrations bypass the web UI (disintermediating the app and losing shared visual state), duplicate user auth and session context on a separate server, and require maintaining parallel server-side logic. WebMCP lets pages act as in-browser tool providers that reuse existing client-side logic and keep the visible UI in sync as the user and agent collaborate.
2. **Web-to-Web (Generic Function Calling):** Web apps frequently call functions across iframes and windows, today hand-rolled over `postMessage()` or libraries like [Comlink](https://github.com/googlechromelabs/comlink). By making `naturalLanguageProperties` optional, WebMCP provides a first-class, origin-checked, cancellable RPC primitive that passes any structured-cloneable Web value (`Blob`, `Map`, `Date`, `ArrayBuffer`, etc.) without forcing JSON serialization or exposing internal tools to AI agents.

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

WebMCP does not replace general-purpose browser automation or backend MCP servers: if a task cannot be accomplished through registered tools, an agent can still fall back to standard actuation, and sites can continue offering backend MCP for headless server-side flows.

### Goals and Non-Goals

**Goals:**
- **Human-in-the-loop collaboration:** Let users and agents share the same page state, auth session, and visual UI without disintermediating the web app.
- **Reliable client-side agent actuation & code reuse:** Replace brittle DOM scraping with structured tools that reuse existing front-end code, including helping assistive agents act on behalf of users ([Issue #91](https://github.com/webmachinelearning/webmcp/issues/91)).
- **Web-native cross-context RPC:** Provide a clean, cancellable function-calling primitive across frames and windows with structured-clone I/O.
- **Headless continuity:** Support the same tools in headless browser workflows and transitions between interactive and headless sessions.

**Non-Goals:**
- **Replacing backend MCP or server-only automation:** Purely server-side, UI-less workflows belong in backend protocols like MCP.
- **Replacing human web UIs:** Tools augment the page's human interface rather than replacing it.

## Core Concepts

WebMCP is structured around three `SecureContext` interfaces:

- **`window.toolManager` (`ToolManager`)** — Registers tools on the current document, signals async tool readiness, and emits execution lifecycle events (`toolactivated`, `toolcancel`).
- **`new ToolSource(windowProxy, options)` (`ToolSource`)** — Tracks the tools exposed by a target browsing context (`iframe.contentWindow`, `window.parent`, `window.top`, `window.opener`, or `window.open()`) across navigations and BFCache restores.
- **`Tool`** — An immutable snapshot handle in the caller's realm bound to one specific tool registration, with `tool.execute(input, options)` to run it.

Every tool call follows the same lifecycle: **Register** (`toolManager.registerTool`) → **Discover** (browser agent or `ToolSource`) → **Invoke** (`tool.execute`) → **Execute** (`execute(input, { signal })` in the owner's document) → **Respond or Reject** (result value or `ToolExecutionError`).

| Aspect | Generic Tools (Web-to-Web) | Model-Facing Tools (Web-to-Model) |
|---|---|---|
| Registration | Omit `naturalLanguageProperties` | Provide `naturalLanguageProperties` (`description`, `inputSchema`, `outputSchema`, optional `title` & `annotations`) |
| Input & output types | Any [structured-cloneable](https://html.spec.whatwg.org/C#serializable-objects) value (`Blob`, `Map`, `Date`, etc.); `undefined` result stays `undefined` | JSON values only; `undefined` result becomes `null` |
| Visible to browser agent? | No | Yes |
| Visible to Web callers (`ToolSource`)? | Yes (same-origin + `exposedTo`) | Yes (same-origin + `exposedTo`) |

## Registering Tools (`window.toolManager`)

### Model-Facing Tools (`naturalLanguageProperties`)

Call `window.toolManager.registerTool(tool, options)` with `naturalLanguageProperties` to register a tool that both the browser's built-in agent and authorized Web callers can discover and invoke.

- **`name`** (required): `1`–`128` characters matching `[A-Za-z0-9_.-]`, unique within the document.
- **`naturalLanguageProperties.title`** (optional): Short human-readable label for user-agent UI (recommended to localize to `navigator.language`).
- **`naturalLanguageProperties.description`** (required, non-empty): Natural language description telling agents what the tool does and when to call it.
- **`naturalLanguageProperties.inputSchema` / `outputSchema`** (required): JSON-serializable objects describing the expected input and output using [JSON Schema](https://json-schema.org/draft/2020-12/json-schema-core.html).
- **`naturalLanguageProperties.annotations`** (optional): Behavioral hints in [`ToolAnnotations`](https://webmachinelearning.github.io/webmcp/#dictdef-toolannotations) (all default to `false`):

| Annotation | Meaning when `true` |
|---|---|
| `readOnlyHint` | The tool only reads data and does not modify state. |
| `untrustedContentHint` | The tool's output includes data the page author considers untrusted. |
| `consequentialHint` | Executing the tool causes significant, real-world, or non-reversible side effects (e.g. booking a flight, transferring funds). |
| `debugging` | Intended for developer tooling/debugging rather than end-user interactions. |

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
    annotations: { consequentialHint: true },
  },
  async execute({ copies, pageSize = "Letter" }) {
    const checkoutUrl = await startPrintCheckout({ copies, pageSize });
    return { checkoutUrl };
  },
});
```

`registerTool()` returns a `Promise<undefined>` that resolves once the browser records the registration. It rejects with `InvalidStateError` (inactive document, duplicate or invalid `name`, or empty `description`), `NotAllowedError` (`"tools"` permissions policy disabled), `TypeError` (invalid/unserializable schema object), `SecurityError` (non-trustworthy origin in `exposedTo`), or `signal.reason` if `options.signal` is already aborted.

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
}, { exposedTo: ["https://host.example"] });
```

Input must still be an `object` (omitted input defaults to `{}`), while the return value can be any structured-cloneable JavaScript value—including `undefined`, `Blob`, `Map`, `Set`, `Date`, `ArrayBuffer`, or `ImageData`. Transfer lists are not supported yet ([Issue #432](https://github.com/webmachinelearning/webmcp/issues/432)).

### Lifecycle: Unregistration, Readiness, and Events

- **Unregistering (`options.signal`):** Pass an `AbortSignal` to `registerTool()`; aborting it unregisters the tool without cancelling invocations that are already in flight. To change a tool's description or schemas, abort the old registration and register a new one.
- **Async tool readiness (`waitForToolsUntil`):** If your app registers tools asynchronously on startup, call `window.toolManager.waitForToolsUntil(promise)` so browser agents wait (up to an implementation-defined timeout) before querying the initial tool list. Calling it multiple times extends readiness until all passed promises settle.

```js
window.toolManager.waitForToolsUntil(
  loadUserPermissions().then((perms) => registerInitialTools(perms))
);
```

- **Handling cancellation & execution events:** Every `execute(inputObject, { signal })` invocation receives an `AbortSignal` that aborts if the caller cancels. `window.toolManager` also fires `toolactivated` (`ToolActivatedEvent`, with `.toolName`) when a tool begins executing and `toolcancel` (`ToolCancelEvent`, with `.toolName`) if an in-flight execution is cancelled:

```js
window.toolManager.addEventListener("toolactivated", (e) => {
  showAgentBanner(`Running ${e.toolName}…`);
});
window.toolManager.addEventListener("toolcancel", (e) => {
  showAgentBanner(`Cancelled ${e.toolName}`);
});
```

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

Tools signal userland failures the natural JavaScript way—by throwing or returning a rejected `Promise`. The browser wraps every tool rejection in a [`ToolExecutionError`](https://webmachinelearning.github.io/webmcp/#tool-execution-error-interface) (a non-constructible `DOMException` subclass):

- **`err.message`** carries the rejection's message (from `reason.message` if it's an object, `String(reason)` for strings, or `""`).
- **`err.cause`** is a structured clone of the rejection reason in the caller's realm—so `Error`, `DOMException`, and plain objects keep their types and fields, with `Error.prototype.stack` stripped to avoid leaking the tool owner's script URLs across origins.
- **`ToolExecutionError` is serializable**, so nested tool calls preserve the chain of causes automatically.
- Because `ToolExecutionError` cannot be constructed from script, callers can reliably separate **userland tool failures** (`err instanceof ToolExecutionError`, appropriate to feed back to an AI model to self-correct) from **platform/transport failures** (every other exception):

| Platform error | When it occurs |
|---|---|
| `NotFoundError` | Tool was unregistered (or is no longer exposed to the caller's origin). |
| `InvalidStateError` | Caller or target document is not fully active (including if input serialization detached the caller), or target browsing context was discarded. |
| `NotAllowedError` | Caller document is disallowed by the `"tools"` permissions policy. |
| `SecurityError` | Non-trustworthy origin passed in `exposedTo` or `fromOrigins`. |
| `AbortError` | Target document unloaded mid-execution (caller-initiated abort rejects with `signal.reason`). |
| `DataCloneError` | Structured input cannot be cloned, or structured input/result cannot be deserialized in the receiving realm (e.g., cross-origin `FileSystemHandle` or cross-agent-cluster `SharedArrayBuffer`). |
| `OperationError` | Tool's result cannot be serialized (JSON or structured clone). |
| `TypeError` | Model-facing input cannot be serialized as a JSON object, or schema object is unserializable. |
| `NotSupportedError` | Target document has an opaque origin ([Issue #349](https://github.com/webmachinelearning/webmcp/issues/349)). |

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

### Cross-Origin Access and Permissions Policy

Cross-origin tool sharing requires **two-sided opt-in**:
1. The **provider** lists allowed trustworthy origins in `registerTool(tool, { exposedTo: ["https://agent.example"] })`. Same-origin documents are always allowed; tools with `naturalLanguageProperties` are also exposed to the browser's built-in agent (see [built-in agent exposure](#built-in-agent-default-exposure)).
2. The **consumer** lists expected trustworthy origins in `new ToolSource(win, { fromOrigins: ["https://app.example"] })`. An empty `fromOrigins` list exposes only same-origin tools.

Access is additionally governed by the [`"tools"` Permissions Policy](https://webmachinelearning.github.io/webmcp/#permissions-policy) (default `'self'`), which gates `registerTool()`, `waitForToolsUntil()`, and `Tool#execute()`. Delegate access to cross-origin iframes via `<iframe src="https://agent.example/" allow="tools">` or disable it with `Permissions-Policy: tools=()`.

Currently, `Tool#execute()` is scoped to documents in the same traversable navigable (same tab/frame tree; cross-tab/popup execution is tracked in [Issue #227](https://github.com/webmachinelearning/webmcp/issues/227)), and opaque origins are not yet supported ([Issue #349](https://github.com/webmachinelearning/webmcp/issues/349)).

## End-to-End Examples

### 1. Interactive Web App with Dynamic Tools for a Browser Agent

Register tools that reflect the current view, update the visible UI when called, and mark irreversible actions with `consequentialHint`:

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
<iframe id="assistant" src="https://assistant.example/" allow="tools"></iframe>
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
      annotations: { readOnlyHint: true },
    },
    execute({ category, maxPriceUsd }) {
      if (maxPriceUsd !== undefined && maxPriceUsd <= 0) {
        throw new RangeError("maxPriceUsd must be positive.");
      }
      const matches = applyCatalogFilter({ category, maxPriceUsd });
      return { matchCount: matches.length };
    },
  }, { exposedTo: ["https://assistant.example"] });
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

For comprehensive guidance, see [Chrome's WebMCP Best Practices](https://developer.chrome.com/docs/ai/webmcp/best-practices) and [Creating Security-Minded Tools](https://developer.chrome.com/docs/ai/webmcp/secure-tools). Key principles:

- **Mind the tool budget and stay dynamic:** Every registered tool consumes model context tokens and increases selection confusion. Keep each tool single-purpose, and dynamically register/unregister tools via `AbortSignal` as application state changes (static registration is fine for small apps).
- **Re-register when metadata changes; keep implementation flexible:** Your `execute` callback can delegate dynamically without re-registering, but whenever a tool's `name`, `description`, or schemas change, abort the old registration and register a new one so consumers see the update (no in-place `updateTool()` exists today; see [#167](https://github.com/webmachinelearning/webmcp/issues/167), [#255](https://github.com/webmachinelearning/webmcp/issues/255)).
- **Write clear, positive descriptions and self-explanatory schemas:** Use precise verbs (`create-event` vs. `start-event-creation`), human-readable enum strings (`"express"` rather than `1`), and parameter descriptions; accept raw user input and normalize in JS rather than asking the model to do math.
- **Validate in code, throw actionable errors, and sync the UI:** Validate inputs, auth, and current preconditions inside `execute()`, throw descriptive errors (surfaced via `ToolExecutionError`) so the model can self-correct, and update the page's visible UI immediately.

## Alternatives Considered and Prior Art

- **Adopting backend MCP directly in the browser:** Backend MCP targets server/stdio/SSE transports and lacks web primitives like origins, Permissions Policy, DOM lifecycle, and structured cloning. WebMCP shares MCP's conceptual vocabulary while fitting natively into the web platform.
- **Static manifests only:** Static files cannot express dynamic state-dependent tools or bind executable JS callbacks; declarative/manifest layers can still build on top of the imperative core.
- **Window-level `'toolcall'` events:** Decouples schema registration from execution handlers and pushes developers into giant `switch` statements, though an interception event could still be layered on later.
- **Other discovery shapes (`document.modelContext.getTools()`, `Window#getTools()`, `ToolObserver`):** `document.modelContext.getTools()` coupled discovery to the whole frame tree; a cross-origin `Window#getTools()` creates realm-mismatch issues for same-origin targets; and `ToolObserver` diverged from the TAG's preference for `EventTarget` when single-source tracking is the common case. `ToolSource` combines synchronous `.tools` snapshots, `change` events, `AbortSignal` cleanup, and navigation survival in the caller's realm.

**Prior art:** [Model Context Protocol (MCP)](https://modelcontextprotocol.io/), [MCP-B](https://mcp-b.ai/), [OpenAPI](https://www.openapis.org/), [Comlink](https://github.com/googlechromelabs/comlink), and [Agent2Agent (A2A)](https://github.com/google/A2A).

## Security and Privacy

Crossing between web origins, frames, and AI agents introduces prompt-injection, privilege-escalation, and cross-origin leakage risks. See the specification's [Security and Privacy Considerations](https://webmachinelearning.github.io/webmcp/#security-privacy) and the [Security & Privacy Questionnaire](./security-privacy-questionnaire.md) for the full threat model and mitigations.

## Future Work and Open Questions

- **Schema subset and runtime validation:** Specifying the exact JSON Schema 2020-12 subset and browser-enforced input/output validation ([Issue #92](https://github.com/webmachinelearning/webmcp/issues/92), [draft proposal](https://gist.github.com/domfarolino/5d847e7a0638fa67a866a4b1c5d7381f)).
- **JSON-compatible Web types, multimodal I/O, and streaming:** Standardizing model-facing representations for rich Web types like `ImageData`, binary/media I/O ([#41](https://github.com/webmachinelearning/webmcp/issues/41), [#81](https://github.com/webmachinelearning/webmcp/issues/81), [#86](https://github.com/webmachinelearning/webmcp/issues/86)), and streaming inputs/outputs ([#82](https://github.com/webmachinelearning/webmcp/issues/82)).
- **Built-in agent exposure and policy split:** <span id="built-in-agent-default-exposure">Controlling built-in browser agent exposure explicitly (e.g., a `native-agent` keyword in `exposedTo` or requiring cross-origin iframes to opt in, [#389](https://github.com/webmachinelearning/webmcp/issues/389)), and whether to split the `"tools"` policy so a `"user-agent-tools"` policy gates only browser-agent exposure while generic Web-to-Web tools rely solely on `exposedTo`.</span>
- **API shape refinements:** Grouping `Tool`'s natural-language metadata under `tool.naturalLanguageProperties`, dropping default `false` values on `ToolAnnotations` ([#53](https://github.com/webmachinelearning/webmcp/issues/53)), and wildcard origins in `exposedTo`/`fromOrigins` ([#317](https://github.com/webmachinelearning/webmcp/issues/317)).
- **Composed tool sets and cross-tab execution:** Collecting tools across descendant frames (with query-root frame selection and Shadow DOM encapsulation) and executing tools across tabs/popups ([#227](https://github.com/webmachinelearning/webmcp/issues/227)).
- **Workers and Service Workers:** Exposing `ToolManager` on `WorkerGlobalScope`, allowing `ToolSource` to observe a `Worker`, and enabling background discovery/execution via Service Workers (see [Service Workers Explainer](./docs/service-workers.md)).
- **`Tool` handle serialization and transferables:** Allowing `Tool` handles to be passed via `postMessage()` so brokers don't have to proxy calls, and supporting transferable values (`ArrayBuffer`, `MessagePort`, etc.) in `Tool#execute()` ([#432](https://github.com/webmachinelearning/webmcp/issues/432)).
- **Navigation-spanning calls, elicitation, progress, and skills:** Continuing tool calls across document navigations ([#135](https://github.com/webmachinelearning/webmcp/issues/135), [Continuations Explainer](./continuations-explainer.md)), user confirmation/elicitation ([#165](https://github.com/webmachinelearning/webmcp/issues/165), [#50](https://github.com/webmachinelearning/webmcp/issues/50)), progress reporting, and higher-level skills ([#161](https://github.com/webmachinelearning/webmcp/issues/161)).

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

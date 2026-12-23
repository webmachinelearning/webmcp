# WebMCP: A generic tool calling primitive

> [!NOTE]
> The proposals in this document have been integrated into the main
> **[WebMCP Explainer (`README.md`)](./README.md)** and the
> **[WebMCP Specification](https://webmachinelearning.github.io/webmcp/)**.
> Please refer to [`README.md`](./README.md) for up-to-date API documentation,
> examples, and future work.

## Where things moved

| Original topic | Location in `README.md` | Notes |
|---|---|---|
| Two-layer model (Web-to-Web & Web-to-Model) | [Motivation and Use Cases](./README.md#motivation-and-use-cases) & [Core Concepts](./README.md#core-concepts) | — |
| `ToolManager` (`registerTool`, `waitForToolsUntil`, events) | [Registering Tools](./README.md#registering-tools-windowtoolmanager) | — |
| Tool discovery (`Window#getTools()`, `ToolObserver`) | [Tracking a Context's Tools (`ToolSource`)](./README.md#tracking-a-contexts-tools-toolsource) | Evolved into `ToolSource` (`EventTarget` with `.tools` and `change`) |
| `Tool#execute()` & `ToolExecutionError` | [Executing and Cancelling](./README.md#executing-and-cancelling-toolexecute) & [Error Handling](./README.md#error-handling-toolexecutionerror-vs-platform-errors) | — |
| Structured-cloneable I/O & `NaturalLanguageProperties` | [Generic Web-to-Web Tools](./README.md#generic-web-to-web-tools-structured-cloneable-io) | — |
| Schema validation, Workers, Composed Tool Set, Tool Serialization | [Future Work and Open Questions](./README.md#future-work-and-open-questions) | — |

Earlier drafts of this document remain available in git history.

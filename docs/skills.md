# WebMCP Skills

> Draft dated December 11, 2026

This is a supplemental explainer for the main WebMCP explainer at https://github.com/webmachinelearning/webmcp. It is an early proposal for discussion in [Issue #161](https://github.com/webmachinelearning/webmcp/issues/161). Nothing here is part of the specification.

## The Problem

WebMCP tools tell an agent what a page can do. They do not tell the agent how the site expects those actions to be combined for a particular user journey: which tool to call first, which checks to make before a consequential step, and which site policy applies along the way.

Today authors work around this in three ways, each with a cost:

* **Longer tool descriptions.** A description covers one tool. Guidance that spans several tools has no natural home, and every description is loaded into the agent's context up front whether or not the task needs it.
* **A "how to use" tool.** A read-only tool that returns instructions works today, but the agent cannot tell instructions apart from actions, has to guess that it should call the tool first, and has nothing stable to bind a user's approval to.
* **Out-of-band skills.** A site can publish an [Agent Skill](https://agentskills.io/) for users to install in their agent. That skill is versioned and distributed separately from the page, and it describes the whole site rather than the document the user has open.

Meanwhile the wider ecosystem has converged on a format and a transport for this kind of content:

* [Agent Skills](https://agentskills.io/specification) define a skill as a directory with a `SKILL.md` (YAML frontmatter with at least `name` and `description`, then Markdown instructions) and optional supporting files, loaded through progressive disclosure.
* The MCP Skills extension ([SEP-2640](https://modelcontextprotocol.io/seps/2640-skills-extension), status Final) serves those skills over MCP. It defines `skills/list` and `skills/get`, which return a skill *entry* (the `SKILL.md` URI, its verbatim frontmatter, and a complete list of the skill's files with SHA-256 digests and sizes), and it reads files through the existing `resources/read`.
* MCP hosts have started to ship the extension. For example, Claude and Claude Code added it in public beta in November 2026.

A WebMCP page has no way to take part in this. A site that exposes WebMCP tools does not thereby expose any skills.

## TL;DR

Let a document register skills next to its tools, and have the browser expose each one to agents as a SEP-2640 skill entry.

* The page hands the browser a skill's files with `document.modelContext.registerSkill()`, and unregisters with an `AbortSignal`, exactly as it does for tools.
* The browser, not the page, computes each file's digest and size and builds the entry. An agent host that already loads skills from MCP servers can load a page's skills through the same code path and under the same approval rules.
* A skill carries instructions only. It cannot grant permissions, cannot cause code to run, and does not change which tools require user confirmation.

## Goals

* Reuse the Agent Skills format and the SEP-2640 entry shape unchanged, so sites author one format and agents implement one loading path.
* Scope skills to the document, with the same lifetime and exposure rules as tools, so that the skill an agent sees reflects what the user has open.
* Keep the agent's up-front context cost to a name and a description per skill.
* Give agents and users something stable to approve: a fixed set of files identified by digest.

## Non-goals

* Defining a new skill format, or extending `SKILL.md` frontmatter.
* Running skill-supplied scripts. Actions go through registered tools only.
* Site-wide or background discovery of skills for pages the user does not have open. See [Open Questions](#open-questions).
* Replacing good tool design. A tool's `description` and schemas remain the right place for anything that concerns that tool alone.

## Use Case

_Maya is viewing an order on shop.example and asks her browser's agent to return one of the items. The order page has registered two tools, `find_order` and `request_refund`, and a skill named `refunds`._

1. The agent sees the two tools and, in its skill catalog, one line: `refunds` from `https://shop.example`, "Process a return or refund for an order on this page."
2. The request matches, so the agent loads the skill's `SKILL.md`. It says to call `find_order` first, to check the item against the return window in `references/policy.md`, to tell the user about the restocking fee before going further, and only then to call `request_refund`.
3. The agent reads `references/policy.md`, calls `find_order`, and explains the fee to Maya.
4. The agent calls `request_refund`. The tool is annotated with `consequentialHint: true`, so the agent asks Maya to confirm before it runs.

When Maya navigates to the checkout view, the page aborts the signal for `refunds` and registers a `checkout` skill instead.

## Proposal

### Registering a skill: `registerSkill()`

```js
const controller = new AbortController();

await document.modelContext.registerSkill({
   path: "orders/refunds",
   files: {
       "SKILL.md": skillMd,
       "references/policy.md": policyMd
   }
}, { signal: controller.signal });

// To unregister the skill later, abort the signal.
// controller.abort();
```

* `path` is the SEP-2640 `<skill-path>`: one or more `/`-separated segments. Its final segment is the skill's name and must equal the `name` in the `SKILL.md` frontmatter.
* `files` maps each file's path, relative to the skill root, to its content (a string, `Blob`, or `BufferSource`). A `SKILL.md` entry at the root is required.
* The options dictionary takes the same `signal` and `exposedTo` members as [`registerTool()`](https://webmachinelearning.github.io/webmcp/#dom-modelcontext-registertool), with the same meaning.

The returned promise rejects if `SKILL.md` is missing or has no valid frontmatter, if the final `path` segment does not match the frontmatter `name`, if another skill is already registered at the same `path` by the same document, or if the skill exceeds the SEP-2640 limits (512 files, 16 MiB in total).

The browser takes a snapshot of the files at registration. A skill's content cannot change while it is registered. To change it, the page unregisters the skill and registers the new content, which produces a new set of digests.

### What the agent sees

For each registered skill the browser builds an entry in the shape that `skills/list` and `skills/get` return:

```json
{
    "uri": "skill://orders/refunds/SKILL.md",
    "frontmatter": {
         "name": "refunds",
         "description": "Process a return or refund for an order on this page."
    },
    "resources": [
         {
              "uri": "skill://orders/refunds/SKILL.md",
              "digest": "sha256:a1b2c3d4...",
              "size": 1840
         },
         {
              "uri": "skill://orders/refunds/references/policy.md",
              "digest": "sha256:b2c3d4e5...",
              "size": 962
         }
    ]
}
```

| SEP-2640 concept | Over MCP | In WebMCP |
| - | - | - |
| Skill identity | Server identity plus `uri` | Registering document's origin plus `uri` |
| `frontmatter` | Supplied by the server, verified by the host | Parsed by the browser from the registered `SKILL.md` |
| `resources` digests and sizes | Supplied by the server, verified by the host on read | Computed by the browser from the registered bytes |
| Reading a file | `resources/read` | A browser-mediated read of the registered bytes |
| Catalog changes | Re-list | `skillchange` event |
| Dynamic content | `"resources": "dynamic"` | Not applicable: registered content is a fixed snapshot |

Because the browser builds the entry from the bytes it holds, the listing and the content cannot disagree, and every page-registered skill can be bound to an approval by content.

### Discovering and reading skills: `getSkills()`

Built-in agents obtain entries and file contents from the browser directly. Author-provided agents use a surface that mirrors [`getTools()`](https://webmachinelearning.github.io/webmcp/#dom-modelcontext-gettools):

```js
const skills = await document.modelContext.getSkills();
// Each Skill exposes: uri, frontmatter, resources, origin, source.

const refunds = skills.find(s => s.frontmatter.name === "refunds");
const skillMd = await document.modelContext.readSkillFile(refunds, "SKILL.md");
const policy = await document.modelContext.readSkillFile(
   refunds, "references/policy.md");
```

`getSkills()` returns skills registered by same-origin documents in the frame tree. Cross-origin skills require `fromOrigins` on the caller and `exposedTo` on the registration, as for tools. As with `executeTool()`, the browser mediates every read. A `Skill` object refers to one registration: once that skill is unregistered, `readSkillFile()` rejects, even if a skill is later registered at the same path. A read of a path that is not in the skill's `resources` also rejects.

### Responding to changes: the `skillchange` event

`document.modelContext` fires `skillchange` when a skill is registered or unregistered, mirroring `toolchange`. Consumers refresh their catalog with `getSkills()`.

### Lifecycle

1. **Registration**: The page registers a skill. The browser validates it, snapshots its files, and computes digests.
2. **Catalog**: The agent receives the entry and puts only the skill's `name`, `description`, and origin into the model's context.
3. **Loading**: When a task matches, the agent loads `SKILL.md` through its skill-loading path, applying whatever user approval it requires.
4. **Supporting files**: The agent reads other files of the skill as the instructions call for them.
5. **Action**: The agent calls the page's tools. Tool annotations and the agent's own policy govern confirmation, as they do without a skill.
6. **Change**: When the view changes, the page unregisters the skill. The agent stops acting on it.

## Security and Privacy Considerations

Skill content is instructional text that a site delivers to a model, which makes it a prompt-injection surface. SEP-2640's [security requirements](https://modelcontextprotocol.io/seps/2640-skills-extension#security-implications) were written for this threat and carry over with the web origin in place of the MCP server identity:

* **Skill content is untrusted input.** Registering a skill does not make its content authoritative. Agents apply the same defenses they apply to tool descriptions and tool output.
* **Origin is visible.** The agent tags skill content with the registering document's origin when it enters model context, and shows that origin to the user wherever the skill is presented. A page-registered skill is never presented as one of the user's own installed skills, and never shadows a same-named skill from another origin.
* **No permission grants.** Frontmatter that widens what the model may do, such as `allowed-tools`, is ignored for page-registered skills.
* **No code execution.** Agents do not execute files from a page-registered skill, whether declared in frontmatter or referenced from the body. This is stricter than SEP-2640, which allows execution after explicit per-skill approval: a web page already has a sandboxed way to offer executable behaviour, which is its registered tools.
* **Confirmation is unchanged.** A skill cannot waive a tool's `consequentialHint` or instruct the agent to skip confirmation. Agents treat such instructions as they would any other untrusted text.
* **Content-bound approval.** If an agent persists a user's approval of a skill, it binds the approval to the origin and the entry's full `resources` set. A registration with a different set is a different skill for approval purposes.
* **Third-party script.** Any script running in a document can register a skill under that document's origin, as it can register a tool. This is the same trust boundary as today, but instructions are a more direct lever on the agent than a tool description. Whether skills need a tighter control, such as a Permissions Policy feature separate from `tools`, is an open question.
* **Privacy.** A skill is supplied by the page and read by the agent, so it does not expose user data to the page. Whether a page can observe that an agent read a skill should match what is decided for observing `getTools()`.

## Alternatives Considered

* **Skills as tools.** A read-only tool returns the instructions, optionally marked with a `kind: "skill"` annotation. This needs no new API and works today. It gives the agent no catalog distinct from actions, no manifest to verify or approve, and no shared loading path with skills from other sources.
* **A `registerSkill()` with inline `instructions`, `tools`, and `context`.** This is the strawman in [Issue #161](https://github.com/webmachinelearning/webmcp/issues/161). It is a new skill shape that agents would have to support alongside Agent Skills, and it has no place for supporting files. Its `tools` list can still be expressed in the `SKILL.md` body.
* **Mapping skills to MCP prompts and resources.** The [WebSkill](https://www.w3.org/2026/Talks/TPAC/capadisli-selvaraj-mo-seed/webskill-chunhui-mo.pdf) proposal presented at TPAC 2026 also ties page-scoped skills to the page's lifetime and uses progressive disclosure. It declares them through `registerPrompt`, `registerTool`, and `registerResource`, which WebMCP does not have, and it includes executable scripts. The two proposals share goals, and converging on one entry format would be valuable.
* **A site-wide manifest only.** A `.well-known` file can list a site's skills before any page is open, but it cannot reflect the state of the document the user is looking at. It may be a useful complement for discovery.

## Open Questions

* **Who parses frontmatter?** Building `frontmatter` in the browser requires a YAML parser in the platform. The alternative is for the page to pass frontmatter as an object and for the browser to generate `SKILL.md`, or for the browser to expose only digests and leave parsing to the agent.
* **Built-in agent exposure.** Should skills follow whatever is decided for tools in the [built-in agent exposure](../README.md#built-in-agent-default-exposure) discussion, or default to stricter exposure in iframes?
* **A separate Permissions Policy feature.** Should registering skills be gated by `allow="tools"` or by its own feature?
* **Linking skills to tools.** Should an entry carry a machine-readable list of the tools a skill expects, so an agent can warn when one is not registered?
* **Nested skills.** SEP-2640 allows a `SKILL.md` inside another skill's directory, with separate consent. Should `registerSkill()` reject nested skills to keep the first version small?
* **Discovery before navigation.** How would this interact with the [Service Workers explainer](./service-workers.md) or a `.well-known` manifest?
* **Declarative registration.** Is there a useful declarative form, such as `<link rel="skill" href="...">` pointing at a same-origin skill directory?

## References

* [Agent Skills specification](https://agentskills.io/specification)
* [SEP-2640: Skills Extension](https://modelcontextprotocol.io/seps/2640-skills-extension)
* [MCP Skills extension overview](https://modelcontextprotocol.io/extensions/skills/overview)
* [Issue #161: Skills, workflow-level context for tool composition](https://github.com/webmachinelearning/webmcp/issues/161)
* [WebSkill, TPAC 2026](https://www.w3.org/2026/Talks/TPAC/capadisli-selvaraj-mo-seed/webskill-chunhui-mo.pdf)

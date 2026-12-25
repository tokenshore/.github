<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tokenshore/.github/main/profile/assets/wordmark-dark.png">
    <img src="https://raw.githubusercontent.com/tokenshore/.github/main/profile/assets/wordmark-light.png" alt="tokenshore" width="440">
  </picture>
</p>

<p align="center"><b>Turn tokens into software you can ship.</b><br>
Open tools for building software with AI agents, each useful on its own, and a software factory that runs them together.</p>

---

Coding agents made the diff cheap. Shipping software still needs everything
around it:
- work that more than one agent can coordinate on,
- workspaces you can roll back,
- traffic you can check,
- untrusted code you can contain,
- a record of why every line exists.

**tokenshore** builds those pieces as small, sharp tools. Use any one on its own.

### What we build

| tool | what it does | install |
|---|---|---|
| **[grite](https://github.com/tokenshore/grite)** | The issue tracker that lives in your repo. Issues are an append-only log in `refs/grite` that merges without conflicts, with locks and dependencies, so agents and humans can share work with plain `git push`. | `brew install neul-labs/tap/grite` |
| **[brat](https://github.com/tokenshore/brat)** | Run coding agents in parallel on one repo: Claude Code, Codex, Aider, OpenCode and more, with crash-safe state on grite and a merge queue that lands their work. | `cargo install brat` |
| **[stkd](https://github.com/tokenshore/stkd)** | Stacked diffs for GitHub and GitLab: split a big change into small, dependent PRs that rebase automatically as earlier ones change or merge. | `cargo install stkd-cli` |
| **[ringlet](https://github.com/tokenshore/ringlet)** | One CLI for all your coding agents: isolated profiles, credentials and providers per agent, with usage and cost tracking. | `cargo install ringlet` |
| **[agentvfs](https://github.com/tokenshore/agentvfs)** | Give agents a workspace you can fork, checkpoint and roll back, mounted as real directories so every tool still works. | `cargo install agentvfs` |
| **[mpl](https://github.com/tokenshore/mpl)** | Put contracts on agent and MCP traffic: learn typed schemas from live calls, enforce them, score quality, and keep a hash-chained audit trail. | `cargo install mplx` |
| **[zviz](https://github.com/tokenshore/zviz)** | Container isolation for code you can't trust but have to run. An OCI runtime that blocks dangerous syscalls instead of emulating them, using seccomp, Landlock and no capabilities. | [build from source](https://github.com/tokenshore/zviz#readme) |

All MIT-licensed, written in Rust (zviz in Zig).

### How they fit together

```
 plan & coordinate   run agents       recover           check          land              contain
 ─────────────────   ──────────────   ───────────────   ────────────   ───────────────   ──────────────
 grite               brat · ringlet   agentvfs          mpl            stkd              zviz
 work in your repo   parallel, any    fork, checkpoint, contracts on   small stacked     untrusted code,
                     engine           roll back         every call     PRs               denied syscalls
```

### The factory

**tokenshore**, the software factory, is in private development. You shape
a pitch and bet a token budget. Twenty agent personas take it from problem to
production through a chain of gates that cannot be skipped silently:
- survey and characterise the code,
- design and split the work,
- build in parallel,
- review, QA, security, ops and docs on the same commit,
- release after one human approval.

Every step is recorded in one hash-chained log, and the engine underneath
(Claude Code, Codex or others) is swappable.

<sub>Each tool stands on its own. None of them requires the factory.</sub>

### Pick a track

New here? Pick the kind of work you enjoy. Each link is a search of open `good first issue` issues:

- **No code: docs, examples and listings.** [Docs and listing issues](https://github.com/search?q=org%3Atokenshore+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+label%3Adocumentation%2Cdocs%2Clisting&type=issues) across every project, including the awesome lists.
- **Rust.** [grite, brat, stkd, ringlet, agentvfs and mpl](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+-label%3Alisting+repo%3Atokenshore%2Fgrite+repo%3Atokenshore%2Fbrat+repo%3Atokenshore%2Fstkd+repo%3Atokenshore%2Fringlet+repo%3Atokenshore%2Fagentvfs+repo%3Atokenshore%2Fmpl&type=issues).
- **Zig and Linux isolation.** [zviz](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+-label%3Alisting+repo%3Atokenshore%2Fzviz&type=issues).
- **TypeScript.** [dial-coder](https://github.com/search?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22+-label%3Alisting+repo%3Atokenshore%2Fdial-coder&type=issues).

Comment on an issue to claim it. The [contributing guide](https://github.com/tokenshore/.github/blob/main/CONTRIBUTING.md) covers the rest.

### Finished one? Try a second project

A second project is the quickest way to learn how the pieces fit:

- **grite and brat:** brat keeps all its state in grite, so after an issue in one, the other's code will already look familiar.
- **The same feature in several projects:** brat, ringlet, mpl and dial-coder each have an issue to export OpenTelemetry data ([brat#14](https://github.com/tokenshore/brat/issues/14), [ringlet#13](https://github.com/tokenshore/ringlet/issues/13), [mpl#16](https://github.com/tokenshore/mpl/issues/16), [dial-coder#115](https://github.com/tokenshore/dial-coder/issues/115)). Done one? The others will feel familiar.
- **[`integration` issues](https://github.com/search?q=org%3Atokenshore+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues)** connect a project to the tools people already use.

Merged work is credited on the wall below, and you can list yourself in **[tokenshore talent](https://github.com/tokenshore/talent)** with your merged pull requests as proof of work. Tips: [Standing out as a tokenshore contributor](https://github.com/tokenshore/.github/blob/main/STANDING-OUT.md).

## Contributors

Shipped a merged PR here? Add yourself to the [talent hub](https://github.com/tokenshore/talent) so clients and employers can find your work.

<!-- contributors:start -->

<p align="left">
<a href="https://github.com/jhult"><img src="https://github.com/jhult.png?size=96" width="48" height="48" alt="jhult" title="jhult"></a>
<a href="https://github.com/iannini25"><img src="https://github.com/iannini25.png?size=96" width="48" height="48" alt="iannini25" title="iannini25"></a>
<a href="https://github.com/sapeyasapeya-create"><img src="https://github.com/sapeyasapeya-create.png?size=96" width="48" height="48" alt="sapeyasapeya-create" title="sapeyasapeya-create"></a>
<a href="https://github.com/lukedale7776-web"><img src="https://github.com/lukedale7776-web.png?size=96" width="48" height="48" alt="lukedale7776-web" title="lukedale7776-web"></a>
<a href="https://github.com/lutchh"><img src="https://github.com/lutchh.png?size=96" width="48" height="48" alt="lutchh" title="lutchh"></a>
<a href="https://github.com/redwing509"><img src="https://github.com/redwing509.png?size=96" width="48" height="48" alt="redwing509" title="redwing509"></a>
<a href="https://github.com/yehia-official"><img src="https://github.com/yehia-official.png?size=96" width="48" height="48" alt="yehia-official" title="yehia-official"></a>
<a href="https://github.com/Song-d-s"><img src="https://github.com/Song-d-s.png?size=96" width="48" height="48" alt="Song-d-s" title="Song-d-s"></a>
<a href="https://github.com/Azkaame"><img src="https://github.com/Azkaame.png?size=96" width="48" height="48" alt="Azkaame" title="Azkaame"></a>
<a href="https://github.com/plathrop"><img src="https://github.com/plathrop.png?size=96" width="48" height="48" alt="plathrop" title="plathrop"></a>
<a href="https://github.com/dwlf"><img src="https://github.com/dwlf.png?size=96" width="48" height="48" alt="dwlf" title="dwlf"></a>
<a href="https://github.com/freedomlovesfrank"><img src="https://github.com/freedomlovesfrank.png?size=96" width="48" height="48" alt="freedomlovesfrank" title="freedomlovesfrank"></a>
<a href="https://github.com/hyunki-bridge"><img src="https://github.com/hyunki-bridge.png?size=96" width="48" height="48" alt="hyunki-bridge" title="hyunki-bridge"></a>
<a href="https://github.com/personalautomation"><img src="https://github.com/personalautomation.png?size=96" width="48" height="48" alt="personalautomation" title="personalautomation"></a>
<a href="https://github.com/danielpanda19960118"><img src="https://github.com/danielpanda19960118.png?size=96" width="48" height="48" alt="danielpanda19960118" title="danielpanda19960118"></a>
<a href="https://github.com/thevarsek"><img src="https://github.com/thevarsek.png?size=96" width="48" height="48" alt="thevarsek" title="thevarsek"></a>
</p>

Thank you to everyone who has contributed code, issues and ideas. Want to see your face here? Start with a [good first issue](https://github.com/orgs/tokenshore/projects/1) or say hello in [Discussions](https://github.com/orgs/tokenshore/discussions).

<!-- contributors:end -->

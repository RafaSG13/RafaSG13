<p align="center">
  <img src="assets/header.svg" alt="Rafa Serrano: iOS engineer, Swift, SwiftUI, UIKit; developer tools in Go and Python" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rafaelserranogamarra"><img src="https://img.shields.io/badge/LinkedIn-rafaelserranogamarra-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:rafasrrg13@gmail.com"><img src="https://img.shields.io/badge/Email-rafasrrg13%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open_to-remote_iOS_roles-2ea44f?style=for-the-badge" alt="Open to remote iOS roles">
</p>

iOS engineer on the Zara app, a single app that serves every market. I've worked on it since 2023 at Nomasystems, mostly in Swift, SwiftUI and UIKit. Before that I was an Oracle DBA.

What pulls me in is how an app is put together: how it's split into modules, how it's tested and how its pieces depend on each other. Outside work I build developer tools in Go and Python, and an iOS app of my own. I ship them the way I'd want to receive them: CI on every pull request, tagged releases with a changelog, Homebrew formulae, and an `AGENTS.md` in each repository so coding agents start with the context they need.

## What I work on

- In-store features: appointment booking, orders destined for a store, and finding an item on the shop floor or in the stockroom.
- As part of the team, moving a monolithic codebase to Domain / Network / Presentation layers in Swift Package Manager modules, with unit tests on use cases, mappers and view models.
- Migrating legacy UIKit screens to SwiftUI and removing hidden dependencies on the way.
- Live Activities updated through push notifications, Apple Wallet passes, Quick Actions and accessibility work (Dynamic Type included).
- AI in the development workflow: module READMEs and `AGENTS.md` files so coding agents get context they can actually use.

That code lives in private repositories. The projects below are personal.

## Projects

### [Pandora](https://github.com/RafaSG13/Pandora) · a terminal vault for secrets

<p align="center">
  <a href="https://github.com/RafaSG13/Pandora"><img src="https://raw.githubusercontent.com/RafaSG13/Pandora/HEAD/assets/pandora-logo.svg" alt="Pandora" width="100%"></a>
</p>

<p align="center">
  <a href="https://github.com/RafaSG13/Pandora/releases"><img src="https://img.shields.io/github/v/release/RafaSG13/Pandora?style=for-the-badge&color=a855f7" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/macOS%20%7C%20Linux%20%7C%20Windows-555555?style=for-the-badge" alt="macOS, Linux and Windows">
</p>

A full-screen TUI plus a scriptable CLI that keep API keys, tokens and passwords out of dotfiles and shell history.

- Master-password vault: names, notes and values sealed in a single file with Argon2id and XChaCha20-Poly1305. No OS keyring needed, so it also runs on headless servers, containers and WSL.
- `get`, `add`, `run` (injects secrets into one process only), `env`, `gen`, encrypted `export`/`import` with age, tags and multi-line secrets such as SSH keys.
- Sharing between machines without a network: signed files encrypted for a trusted peer (`pandora id`, `pandora peer`, `export --to`).
- A clipboard that clears itself after 15 seconds, even after quitting, and is kept out of clipboard history on macOS, Windows and Wayland; an idle lock that drops the key from memory; safe concurrent writes from several processes.
- No network, no telemetry. Releases with checksums and build-provenance attestations, a written threat model and a [documentation site](https://rafasg13.github.io/Pandora/).

```bash
brew install rafasg13/tap/pandora
```

### [Flare](https://github.com/RafaSG13/flare) · evaluate and optimize coding-agent harnesses

<p align="center">
  <a href="https://github.com/RafaSG13/flare"><img src="https://raw.githubusercontent.com/RafaSG13/flare/HEAD/assets/flare-logo.svg" alt="Flare: a blue flame inside a circular progress gauge" width="100%"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/harnesses-claude--code%20%C2%B7%20omp%20%C2%B7%20pi-0891b2?style=for-the-badge" alt="Harnesses: claude-code, omp, pi">
  <img src="https://img.shields.io/badge/dependencies-none-2ea44f?style=for-the-badge" alt="No dependencies">
</p>

A Go CLI that answers "did this change make my agent better?" with numbers instead of impressions. It runs an experiment (cases plus evaluators) through a coding-agent harness, captures the traces and API requests, and scores every sample.

- Harness adapters for Claude Code, omp and pi, with a capture proxy that records requests, latencies and token usage on every run.
- Evaluators on the output (`exact`, `contains`, `regex`, `yes_no`) and on the trace (`tool_called`, `tool_sequence`, `skill_used`, `max_tool_calls`, `no_tool_errors`).
- Repeated samples with bootstrap confidence intervals, an adaptive sampling budget, and `flare compare`, which says adopt, reject or inconclusive instead of trusting a single run.
- Reports with findings: bloated context, duplicated skills, redundant tool calls, hesitation.
- Driven by the agent itself through the `flare-optimize` skill: baseline, one change from one hypothesis, compare, keep it only if it wins. Standard library only.

```bash
git clone https://github.com/RafaSG13/flare && cd flare && make build
```

### [minimal](https://github.com/RafaSG13/Minimal) · a minimal, extensible coding agent for the terminal

<p align="center">
  <a href="https://github.com/RafaSG13/Minimal"><img src="https://raw.githubusercontent.com/RafaSG13/Minimal/main/assets/brand/banner.svg?sanitize=true" alt="minimal — bare by default. yours by config." width="100%"></a>
</p>

<p align="center">
  <a href="https://pypi.org/project/mnml-agent/"><img src="https://img.shields.io/pypi/v/mnml-agent?style=flat-square&label=pypi&labelColor=111111&color=3a3a3a" alt="PyPI version"></a>
  <a href="https://pypi.org/project/mnml-agent/"><img src="https://img.shields.io/pypi/pyversions/mnml-agent?style=flat-square&labelColor=111111&color=3a3a3a" alt="Supported Python versions"></a>
  <a href="https://github.com/RafaSG13/Minimal/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-3a3a3a?style=flat-square&labelColor=111111" alt="MIT License"></a>
</p>

A small agent loop (model → tools → model) with a Textual UI, written so that every piece can be read in one sitting and replaced from a single Python file. Works with Claude, Gemini and any OpenAI-compatible server (OpenAI, OpenRouter, Ollama, LM Studio) on one provider-neutral history, so you can switch provider mid-conversation.

- Tools, slash commands, providers, hooks, panels, themes and modes are all extensions. The model knows the API: it writes its own, hot-reloads them and uses them in the same turn.
- Sub-agents with their own tools, model and provider, tracked by agent id; modes restrict which tools the model may use (a plan/build pair ships in the marketplace).
- Safe by default: confirmations, allow/deny permission rules, a project's extensions run only after `/trust`, global installs show a static scan of the code first, and edits are refused on files that changed since the model read them.
- [minimal-marketplace](https://github.com/RafaSG13/minimal-marketplace): the default git-based marketplace, with more than 60 extensions, tools, widgets and themes (MCP servers, skills, an OS sandbox for `bash`, plan/build modes, PR-review agents), versioned by extension API and checked in CI against every change to minimal.

```bash
uv tool install 'mnml-agent[all]'   # Claude, Gemini and OpenAI-compatible; or: brew install rafasg13/tap/minimal (Claude only)
```

### [Messup](https://github.com/RafaSG13/ios-messup) · personal finance for iOS 27

<p align="center">
  <a href="https://github.com/RafaSG13/ios-messup"><img src="https://raw.githubusercontent.com/RafaSG13/ios-messup/HEAD/docs/messup-header.png" alt="Messup: expense and payment tracking for the beautifully absent-minded" width="100%"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/iOS-27%2B-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS 27+">
  <img src="https://img.shields.io/badge/Swift-6.2-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift 6.2">
  <img src="https://img.shields.io/badge/SwiftData-local--only-0A84FF?style=for-the-badge" alt="SwiftData, local-only">
  <img src="https://img.shields.io/badge/Apple_Intelligence-on--device-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Apple Intelligence, on-device">
</p>

Expense, income and shared-money tracker, my university final project rebuilt as a local-only app: no backend, no login, no third-party dependencies. [Website](https://rafasg13.github.io/ios-messup/).

- SwiftUI with Liquid Glass, SwiftData on device, Swift 6.2 with default MainActor isolation; Model-View with `@Observable` services injected through the environment.
- On-device Apple Intelligence (Foundation Models): quick add from text, a photo or a scanned receipt, category suggestions, a streamed period summary, and an Assistant tab whose tools create, update or delete records (deletions ask first). Hidden when the model is unavailable.
- Money lent to and borrowed from people (picked from Contacts), with repayments, a balance per person and "Settle up".
- Monthly and per-category budgets with notifications at 80 % and 100 %, period comparisons with projections, spending insights and CSV export.
- An App Intent to log an expense from Siri, Shortcuts, Spotlight or the Action button.
- Shared components in a local SPM design-system package; logic covered by 169 Swift Testing tests.

### [NavigatorUI](https://github.com/RafaSG13/NavigatorUI) · navigation for SwiftUI on UINavigationController

<p align="center">
  <a href="https://github.com/RafaSG13/NavigatorUI"><img src="https://raw.githubusercontent.com/RafaSG13/NavigatorUI/HEAD/assets/banner.svg" alt="NavigatorUI: SwiftUI navigation built on UINavigationController" width="100%"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/iOS-16%2B-000000?style=for-the-badge&logo=apple&logoColor=white" alt="iOS 16+">
  <img src="https://img.shields.io/badge/Swift-6.1-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift 6.1">
  <img src="https://img.shields.io/badge/dependencies-none-2ea44f?style=for-the-badge" alt="No dependencies">
</p>

A navigation library for SwiftUI apps that does not use `NavigationStack`: every stack is a real `UINavigationController` and every screen a `UIHostingController`, so the stack can be inspected, pops can be intercepted and transitions customized, while screens stay plain SwiftUI views.

- Calls are queued and run one at a time, each after the previous transition ends, so `push(a); push(b); present(c)` is safe, even before the UI exists.
- Pop guards for the back button, swipe-back and programmatic pops; `setStack`, `pop(to:)` and stack inspection.
- Sheets and full-screen covers, each with its own navigator and stack, and `onDismiss`.
- Deep links with URL patterns, multi-screen stacks, sheets followed by pushes inside them, universal links and cold start.
- Custom transitions, an event stream for analytics, feature modules that own their routes, no dependencies. Documented with diagrams, an architecture guide and an example app with UI tests.

## Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=swift,apple,go,py,githubactions,git,bash" alt="Swift, Apple platforms, Go, Python, GitHub Actions, Git, Bash">
</p>

**iOS:** Swift · SwiftUI · UIKit · SwiftData · Swift Concurrency · Swift Package Manager · Swift Testing · XCTest · App Intents · Live Activities · PassKit · Accessibility

**Tooling:** Go · Python · Textual · Bubble Tea · uv · GoReleaser · GitHub Actions · Homebrew

## Contact

I'm looking for iOS roles at product companies, ideally fully remote and international. Reach me on [LinkedIn](https://www.linkedin.com/in/rafaelserranogamarra) or at rafasrrg13@gmail.com.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/lh_banner_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/lh_banner_light.png">
    <img src="docs/assets/lh_banner_light.png" alt="LearnHarness" width="640">
  </picture>
</p>

<p align="center"><strong>An agent harness for learning.</strong></p>

<p align="center">
  <a href="https://learnharness.ai">Download</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="docs/README.md">Documentation</a> ·
  <a href="https://github.com/amosblomqvist/learnharness/issues">Issues</a> ·
  <a href="https://discord.gg/5tCHHQEB2e">Discord</a>
</p>

LearnHarness uses AI agents to plan and teach lessons from your current understanding to your goal. It builds a detailed picture of what you understand and how you reason. That picture is updated as you learn.

Instead of just giving you an explanation, it uses your answers and thinking to decide what you need next. Teaching builds understanding one reasoning step at a time. Practice makes it usable. A persistent knowledge graph carries it across sessions.

> **Fork notes.** This fork carries **57 focused fixes**, each open upstream as a pull request (PRs #1546–#1607).
>
> **Windows x64 installer:** [v0.9.2-fixes2 release](https://github.com/sourabhrajcodes/learnharness/releases/tag/v0.9.2-fixes2) — download `LearnHarness-0.9.2-x64-setup.exe` (unsigned; built from `main` by GitHub Actions).

## Fixes in this fork

All 57 fixes are merged on this fork's `main`, each open upstream as a pull request:

| PR | Fix |
| --- | --- |
| [#1546](https://github.com/amosblomqvist/learnharness/pull/1546) | fix(markdown): [Design proposal] recover escaped code fences with unescaped double quotes |
| [#1547](https://github.com/amosblomqvist/learnharness/pull/1547) | fix(claude-code): advertise the tool bridge at /bridge instead of /mcp |
| [#1548](https://github.com/amosblomqvist/learnharness/pull/1548) | fix(pdf-reader): handle pages 'all' in render and extraction |
| [#1549](https://github.com/amosblomqvist/learnharness/pull/1549) | fix(pdf-reader): never deliver an unconsulted brief after the unread reminder |
| [#1550](https://github.com/amosblomqvist/learnharness/pull/1550) | fix(graph): keep chain simplification deterministic and skip resolved tautologies |
| [#1551](https://github.com/amosblomqvist/learnharness/pull/1551) | fix(content): keep wrapped and relative paths out of document-escape decoding |
| [#1552](https://github.com/amosblomqvist/learnharness/pull/1552) | fix(retry): project new input and retry omissions before compaction |
| [#1553](https://github.com/amosblomqvist/learnharness/pull/1553) | fix(ui): count only extractable messages in the coverage popover |
| [#1554](https://github.com/amosblomqvist/learnharness/pull/1554) | fix(pdf): bound search results and reject empty queries |
| [#1555](https://github.com/amosblomqvist/learnharness/pull/1555) | fix(math): keep legacy display math inside blockquotes and list items |
| [#1556](https://github.com/amosblomqvist/learnharness/pull/1556) | fix(content): keep layout recovery idempotent and ignore TeX comments as evidence |
| [#1557](https://github.com/amosblomqvist/learnharness/pull/1557) | fix(session): roll back optimistic dismissal when the write fails |
| [#1558](https://github.com/amosblomqvist/learnharness/pull/1558) | fix(extraction): reject local proposition ids that collide with existing nodes |
| [#1560](https://github.com/amosblomqvist/learnharness/pull/1560) | fix(store): validate chat records before reading or writing them |
| [#1561](https://github.com/amosblomqvist/learnharness/pull/1561) | fix(settings): reject prototype-keyed section names |
| [#1562](https://github.com/amosblomqvist/learnharness/pull/1562) | fix(compaction): ignore compaction markers with malformed details |
| [#1563](https://github.com/amosblomqvist/learnharness/pull/1563) | fix(compaction): count projected marker images in token estimates |
| [#1564](https://github.com/amosblomqvist/learnharness/pull/1564) | fix(keys): ignore empty environment variables as keys |
| [#1565](https://github.com/amosblomqvist/learnharness/pull/1565) | fix(costs): keep unreported stage tokens undefined |
| [#1566](https://github.com/amosblomqvist/learnharness/pull/1566) | fix(catalog): isolate malformed provider shards on restore |
| [#1567](https://github.com/amosblomqvist/learnharness/pull/1567) | fix(web): accept short readable HTML and match media types case-insensitively |
| [#1568](https://github.com/amosblomqvist/learnharness/pull/1568) | fix(steer): make repeated steer ids idempotent |
| [#1569](https://github.com/amosblomqvist/learnharness/pull/1569) | fix(read): do not count a phantom line after a trailing newline |
| [#1570](https://github.com/amosblomqvist/learnharness/pull/1570) | fix(plugins): let Enter activate the collapsed question bar |
| [#1571](https://github.com/amosblomqvist/learnharness/pull/1571) | fix(settings): revert transcript width when the save is refused |
| [#1572](https://github.com/amosblomqvist/learnharness/pull/1572) | fix(practice): do not silently strip malformed problem targets |
| [#1573](https://github.com/amosblomqvist/learnharness/pull/1573) | fix(notes): reject whitespace-only folder segments in import paths |
| [#1574](https://github.com/amosblomqvist/learnharness/pull/1574) | fix(graph): report missing nodes before the extraction gate |
| [#1575](https://github.com/amosblomqvist/learnharness/pull/1575) | fix(search): validate Tavily and Brave hits through the shared sanitizer |
| [#1576](https://github.com/amosblomqvist/learnharness/pull/1576) | fix(jobs): keep listing healthy jobs beside a malformed job file |
| [#1577](https://github.com/amosblomqvist/learnharness/pull/1577) | fix(fs): decode UTF-16 BOM text in read and grep |
| [#1578](https://github.com/amosblomqvist/learnharness/pull/1578) | fix(session-notes): keep block spans from overlapping the next line |
| [#1579](https://github.com/amosblomqvist/learnharness/pull/1579) | fix(drawing-pad): acknowledge only the matching duplicate pose call |
| [#1580](https://github.com/amosblomqvist/learnharness/pull/1580) | fix(flashcards): ignore cancel for already-terminal batches |
| [#1581](https://github.com/amosblomqvist/learnharness/pull/1581) | fix(side-chat): keep a pending side question alive when reopening the same thread |
| [#1582](https://github.com/amosblomqvist/learnharness/pull/1582) | fix(plans): allow nested brackets and parentheses in mermaid titles |
| [#1583](https://github.com/amosblomqvist/learnharness/pull/1583) | fix(plans): show a new inline plan when plan_init reuses a call id |
| [#1584](https://github.com/amosblomqvist/learnharness/pull/1584) | fix(graph): expose and purge chain-only sources after preserve-graph deletion |
| [#1585](https://github.com/amosblomqvist/learnharness/pull/1585) | fix(tools): honor tool abort signals in web fetch and search |
| [#1586](https://github.com/amosblomqvist/learnharness/pull/1586) | fix(fs): normalize local admin-share aliases in the path guard |
| [#1587](https://github.com/amosblomqvist/learnharness/pull/1587) | fix(web): recognize PDF responses by final URL and content sniff |
| [#1590](https://github.com/amosblomqvist/learnharness/pull/1590) | fix(grep): normalize only CRLF line endings |
| [#1591](https://github.com/amosblomqvist/learnharness/pull/1591) | fix(tools): show limit notices only when results are truncated |
| [#1592](https://github.com/amosblomqvist/learnharness/pull/1592) | fix(grep): honor glob when the path is a single file |
| [#1593](https://github.com/amosblomqvist/learnharness/pull/1593) | fix(text): avoid splitting surrogate pairs when truncating |
| [#1594](https://github.com/amosblomqvist/learnharness/pull/1594) | feat(dictation): add setting to hide the Dictate button |
| [#1595](https://github.com/amosblomqvist/learnharness/pull/1595) | feat(quiz): add setting to require an explicit confidence choice |
| [#1598](https://github.com/amosblomqvist/learnharness/pull/1598) | fix(settings): validate agent model overrides through the catalog |
| [#1599](https://github.com/amosblomqvist/learnharness/pull/1599) | fix(scripts): canonicalize paths in build script guards |
| [#1600](https://github.com/amosblomqvist/learnharness/pull/1600) | fix(server): apply the browser host guard to page routes |
| [#1601](https://github.com/amosblomqvist/learnharness/pull/1601) | fix(prober): refuse probe_done after a same-turn question pose |
| [#1602](https://github.com/amosblomqvist/learnharness/pull/1602) | fix(chatgpt): do not count usage for pre-dispatch refusals |
| [#1603](https://github.com/amosblomqvist/learnharness/pull/1603) | fix(chatgpt): match provider error classes case-insensitively |
| [#1604](https://github.com/amosblomqvist/learnharness/pull/1604) | fix(desktop): cap window expansion to the remaining work area |
| [#1605](https://github.com/amosblomqvist/learnharness/pull/1605) | fix(desktop): block external redirects in the app window |
| [#1606](https://github.com/amosblomqvist/learnharness/pull/1606) | fix(plugins): reject symlinked plugin agent stores and records |
| [#1607](https://github.com/amosblomqvist/learnharness/pull/1607) | fix(plugins): reject symlinked inference usage ledgers |

Focused suites, `npm run typecheck` and `npm run lint` pass locally. GitHub Actions release gates (typecheck, full test suite, lint) and the Windows x64 packaging/smoke jobs pass on the `windows-2025` runner.

![LearnHarness teaching session](docs/assets/teaching-session.png)

## How it works

1. **Measure.** Before teaching, the agent finds where your understanding ends on each part the lesson depends on. Your answers, confidence, and thinking show it where to start.
2. **Plan.** It works out a dependency map from that starting point to your goal. You can see the plan, and the lesson adapts when your understanding turns out different.
3. **Teach.** Each step builds on something you already understand. You predict, get an explanation, and check your understanding. Confusions are repaired before anything is built on them. The aim is for the goal to feel obviously true, not merely familiar.
4. **Practice.** Separate sessions pose varied problems that require the right knowledge to come to mind without being named first. Problems and hints adapt to your reasoning.

**Think out loud.** The thinking fields let you explain your reasoning, uncertainties, and reactions in your own words. This is how the agent gets a detailed picture rather than just a record of right and wrong answers. You can type or use dictation.

**Bring your files.** In the desktop app, attach PDFs, photos, or any other file with the paperclip, or drag them in. The file stays where it is: the message carries its path, and the agent reads it from there.

The agent can also research questions in the background, create visual explanations, show your own images in the lesson and mark them up with arrows and labels (including figures it crops straight out of your PDFs, such as lecture slides), and build interactive demonstrations.

## Knowledge that carries forward

What you are taught accumulates as propositions and reasoning chains: individual claims and the premises that lead to them. The graph shows this structure, with links back to the source sessions. You can also import notes.

Future teaching sessions can read the graph instead of starting from scratch. Practice sessions can draw their material from it. It stores the ideas and their connections, not ratings of your ability.

![LearnHarness knowledge graph](docs/assets/knowledge-graph.png)

## Download and get started

**[Download from learnharness.ai](https://learnharness.ai)** · [GitHub Releases](https://github.com/amosblomqvist/learnharness/releases)

- **macOS (Apple Silicon):** signed and notarized DMG. Drag the app to Applications.
- **Windows (x64):** run the installer. It is currently unsigned; Windows may show an “unknown publisher” or SmartScreen warning.
- **Linux (x64):** make the AppImage executable and open it, or install the Debian/Ubuntu `.deb`.

Choose your models, then start a session with what you want to understand. You can use provider API keys, supported subscription connections in the desktop app, an installed [Claude Code CLI](docs/claude-code.md), or a [custom OpenAI-compatible endpoint](docs/custom-providers.md), including a local model server. Dictation supports cloud services, a custom transcription server, and on-device Parakeet with an explicitly downloaded speech model.

For optional web search, add a key under Settings → Providers → Search for Tavily, Brave, Exa, Firecrawl, hosted Ollama, or DeepSeek Search. DeepSeek Search sends queries to DeepSeek and uses your account balance. Adding a DeepSeek model key alone does not activate search.

See [Getting started](docs/getting-started.md) for model setup, dictation, files, and notes imports, and [context, caching, and costs](docs/compaction-accounting.md) for advanced cache preferences.

All three platforms support in-app updates.

## Your keys, your data

- **Your keys and models.** No LearnHarness subscription or markup. Billing depends on your provider, CLI configuration, subscription, or local setup. The live cost meter estimates known API costs, not subscription, CLI, or custom-endpoint charges.
- **Local storage.** Your chats, graph, settings, and API keys live on your machine. Learning records are plain files you can inspect.
- **External services.** Models run through your configured providers. Model requests send the context needed for the task; web research and dictation also contact external services. Local storage does not mean offline processing.
- **Inspectable behavior.** System prompts are visible and editable. The app is open source under the AGPL-3.0 license.

## Development and support

```bash
npm ci
npm run plugins:setup
npm run dev        # http://localhost:3000
npm test           # fixtures and fake providers
```

See the [documentation index](docs/README.md) for all guides, [development](docs/development.md) for setup and checks, [architecture](docs/architecture.md) for the runtime, [keyboard shortcuts](docs/keyboard.md), [themes](docs/themes.md) for the theme file format, and [desktop builds and releases](docs/desktop-release.md).

For trusted local plugins, start with the [authoring guide and capability map](docs/plugin-authoring.md), or open **Settings → Community plugins → Download authoring skill** for the guide, examples and SDK in one ZIP. To publish a release ZIP for automatic Community catalog discovery, see [Get your plugin discovered](docs/plugin-authoring.md#get-your-plugin-discovered). Use [`examples/plugins/`](examples/plugins/) for small runnable templates, [`plugins/`](plugins/) for feature source projects, and the [host architecture](docs/plugin-architecture.md) for internals.

Questions, bug reports, and feature requests: [GitHub Issues](https://github.com/amosblomqvist/learnharness/issues).

Security vulnerabilities: report privately as described in [SECURITY.md](SECURITY.md), not in public issues.

## License

[AGPL-3.0](LICENSE)

The app is free and open forever. If we ever charge for anything, it will be for convenience — managed keys, hosting — never for features you can run locally.

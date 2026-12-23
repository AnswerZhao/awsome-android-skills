# Awesome Android Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> English | [中文](README.cn.md)

> A curated collection of agent skills for Android development — official skills from the Android team plus hand-picked community skills.

Agent Skills are modular `SKILL.md` instruction files that teach AI coding agents (Claude Code, Gemini CLI, Cursor, etc.) how to perform specific Android tasks — loaded on demand, grounded in current best practices.

## Contents

- [Official Skills](#official-skills) — maintained by the Android team at [android/skills](https://github.com/android/skills)
  - [Compose & UI](#compose--ui) · [Build & Toolchain](#build--toolchain) · [Performance & Profiling](#performance--profiling) · [App Development](#app-development) · [Security](#security) · [Migration](#migration) · [Play Store](#play-store) · [TV, Cars & Widgets](#tv-cars--widgets) · [New Form Factors & On-Device AI](#new-form-factors--on-device-ai) · [Kotlin & Gradle](#kotlin--gradle)
- [Maintainer's Skills](#maintainers-skills) — included in this repo
- [Community Skills](#community-skills)
  - [Compose & Kotlin](#compose--kotlin) · [Architecture, Data & KMP](#architecture-data--kmp) · [Performance & Debugging](#performance--debugging) · [Compose & UI Design](#compose--ui-design) · [Release & Play](#release--play) · [Reverse Engineering & Security](#reverse-engineering--security) · [Community Skill Packs](#community-skill-packs)
- [Skills from Production Repos](#skills-from-production-repos)
- [Vendor / SDK Skills](#vendor--sdk-skills)
- [Rules & Instructions](#rules--instructions)
- [Tools that work well with skills](#tools-that-work-well-with-skills)
- [Mobile GUI Agents & Evaluation](#mobile-gui-agents--evaluation)
- [General Engineering References (not Android-specific)](#general-engineering-references-not-android-specific)
- [Using the Skills in This Repo](#using-the-skills-in-this-repo)
- [Contributing](#contributing)

Community entries use the format ``- [name](link) — purpose. `form` · license · note``. Star counts are left out on purpose: they drift quickly and are a popularity signal, not a quality check. Links last verified 2026-12-23.

## Official Skills

Maintained by the Android team → [github.com/android/skills](https://github.com/android/skills). Upstream reorganizes paths in batch updates, so a link here may lag behind the latest layout.

Install with the Android CLI, as an agent plugin, or by copying a skill directory into your agent's skills folder:

```bash
# Android CLI: install all Android skills for every detected agent
android skills add --all

# Claude Code plugin
/plugin marketplace add android/skills
/plugin install android-skills@android-skills

# Codex plugin
codex plugin marketplace add android/skills
codex plugin add android-skills@android-skills
```

### Compose & UI

- [migrate-xml-views-to-jetpack-compose](https://github.com/android/skills/tree/main/jetpack-compose/migration/migrate-xml-views-to-jetpack-compose) — Structured workflow for migrating XML Views to Jetpack Compose.
- [adaptive](https://github.com/android/skills/tree/main/jetpack-compose/adaptive) — Make or update UI so it adapts to different screen sizes and form factors.
- [edge-to-edge](https://github.com/android/skills/tree/main/system/edge-to-edge) — Migrate a Jetpack Compose app to adaptive edge-to-edge display.
- [jetpack-compose-performance](https://github.com/android/skills/tree/main/jetpack-compose/jetpack-compose-performance) — Diagnose and optimize Jetpack Compose UI performance (recomposition, jank).
- [ink-app-builder](https://github.com/android/skills/tree/main/jetpack-compose/ink/ink-app-builder) — Add inking and freehand drawing to an app with the Ink API.
- [ink-custom-brush-builder](https://github.com/android/skills/tree/main/jetpack-compose/ink/ink-custom-brush-builder) — Create custom Ink `BrushFamily` definitions.

> The former `styles` skill (`jetpack-compose/theming/styles`) was removed upstream on 2026-10-26; no replacement is known.

### Build & Toolchain

- [agp-9-upgrade](https://github.com/android/skills/tree/main/build-system/agp/agp-9-upgrade) — Upgrade or migrate an Android project to Android Gradle Plugin 9.
- [android-cli](https://github.com/android/skills/tree/main/devtools/android-cli) — Install and use the `android` CLI: create projects, run apps on devices, manage the toolchain.

### Performance & Profiling

- [r8-analyzer](https://github.com/android/skills/tree/main/performance/r8-analyzer) — Analyze build files and R8 keep rules to find redundancies and shrinking issues.
- [android-profiler](https://github.com/android/skills/tree/main/profilers/android-profiler) — Record and analyze Android performance data (system traces, CPU, heap). Official successor location of the former `perfetto-sql` / `perfetto-trace-analysis` skills (merged upstream on 2026-08-17), with `workflows/system-trace-analysis`, `workflows/perfetto-trace-recording` and PerfettoSQL references; 1:1 feature parity with the old skills is not guaranteed.
- [anr-audit-and-fix](https://github.com/android/skills/tree/main/performance/anr-audit-and-fix) — Audit code for ANR risks and diagnose ANR stack dumps.

### App Development

- [navigation-3](https://github.com/android/skills/tree/main/navigation/navigation-3) — Install and migrate to Jetpack Navigation 3.
- [navigation-event](https://github.com/android/skills/tree/main/navigation/navigation-event) — Intercept back gestures and run Predictive Back animations with the NavigationEvent library.
- [testing-setup](https://github.com/android/skills/tree/main/testing/testing-setup) — Analyze a project and create a testing strategy for native Android apps.
- [camerax](https://github.com/android/skills/tree/main/camera/camerax) — Technical guidance for Android camera development with CameraX.
- [media3-cast-integration](https://github.com/android/skills/tree/main/media/media3-cast-integration) — Implement Google Cast support with Jetpack Media3.
- [verified-email](https://github.com/android/skills/tree/main/identity/verified-email) — Complete workflow for implementing verified email retrieval.
- [restore-credentials](https://github.com/android/skills/tree/main/identity/restore-credentials) — Implement Restore Credentials for seamless sign-in on new devices.
- [phone-number-verification](https://github.com/android/skills/tree/main/identity/digital-credentials/phone-number-verification) — Verify phone numbers without SMS via Credential Manager.
- [credential-holder](https://github.com/android/skills/tree/main/identity/digital-credentials/credential-holder) — Implement a digital credential holder (wallet): registration and presentation.
- [credential-issuer](https://github.com/android/skills/tree/main/identity/digital-credentials/credential-issuer) — Issue digital credentials to holder wallets from an Android issuer app.
- [credential-verifier](https://github.com/android/skills/tree/main/identity/digital-credentials/credential-verifier) — Request and verify digital credentials (e.g. ISO mdoc mobile driver's licenses).

### Security

- [android-intent-security](https://github.com/android/skills/tree/main/security/android-intent-security) — Best practices for auditing and hardening Android Intent usage.
- [android-permissions-security](https://github.com/android/skills/tree/main/security/android-permissions-security) — Audit and remediate permissions and IPC components, including caller verification.
- [android-jni-security](https://github.com/android/skills/tree/main/security/android-jni-security) — Audit and remediate JNI and native C/C++ boundaries.

### Migration

- [ios-to-android](https://github.com/android/skills/tree/main/migration/ios-to-android) — Coordinate porting iOS/Swift functionality to Android.

### Play Store

- [play-billing-library-version-upgrade](https://github.com/android/skills/tree/main/play/play-billing-library-version-upgrade) — Upgrade or migrate a project to a newer Play Billing Library version.
- [play-policy-insights](https://github.com/android/skills/tree/main/play/play-policy-insights) — Audit an app against Google Play policy domains; cross-references static analysis with Play Console declarations into a compliance report.
- [engage-sdk-integration](https://github.com/android/skills/tree/main/play/engage-sdk-integration) — Integrate, debug, and resolve Play Engage SDK implementation issues.

### TV, Cars & Widgets

- [leanback-to-compose-tv-migration](https://github.com/android/skills/tree/main/tv/leanback-to-compose-tv-migration) — Migrate Android TV apps from Leanback/Views to Compose for TV.
- [android-for-cars-parked-apps](https://github.com/android/skills/tree/main/cars/android-for-cars-parked-apps) — Adapt video, game and browser apps for parked use on Android Auto / Android Automotive OS.
- [glance-canonical-layouts](https://github.com/android/skills/tree/main/system/glance-canonical-layouts) — Build home-screen widgets with Jetpack Glance canonical layouts.
- [glance-appwidget-updates-and-memory](https://github.com/android/skills/tree/main/system/glance-appwidget-updates-and-memory) — Manage AppWidget state updates, background syncs and RemoteViews memory.

### New Form Factors & On-Device AI

- [appfunctions](https://github.com/android/skills/tree/main/device-ai/appfunctions) — Analyze an app to identify key user workflows and expose them via AppFunctions.
- [wear-compose-m3](https://github.com/android/skills/tree/main/wear/wear-compose-m3) — Expert guidance for Wear OS Compose Material3 development.
- [wear-widgets](https://github.com/android/skills/tree/main/wear/wear-widgets) — Create, migrate and verify Wear OS widgets with Glance Wear.
- [display-glasses-with-jetpack-compose-glimmer](https://github.com/android/skills/tree/main/xr/display-glasses-with-jetpack-compose-glimmer) — Guidelines for building projected Android XR apps for display glasses with Jetpack Compose Glimmer.
- [projected-hardware](https://github.com/android/skills/tree/main/xr/projected-hardware) — Access and manage hardware for projected Android XR experiences.
- [litert-lm](https://github.com/android/skills/tree/main/device-ai/litert/litert-lm) — Run an open text LLM on-device (CPU/GPU) with LiteRT-LM.
- [litert-runtime](https://github.com/android/skills/tree/main/device-ai/litert/litert-runtime) — Configure and implement LiteRT (`.tflite`) on-device inference.
- [ml-kit-genai-prompt-api](https://github.com/android/skills/tree/main/device-ai/ml-kit-genai-prompt-api) — Implement the ML Kit GenAI Prompt API.
- [ml-kit-genai-decision](https://github.com/android/skills/tree/main/device-ai/ml-kit-genai-decision) — Implement fast, calibrated on-device decisions with ML Kit GenAI.
- [ml-kit-genai-embedding](https://github.com/android/skills/tree/main/device-ai/ml-kit-genai-embedding) — Implement on-device text/multimodal embeddings with AppSearch.
- [mlkit-agent-api](https://github.com/android/skills/tree/main/device-ai/mlkit-agent-api) — Build on-device agentic workflows with the ML Kit Agent API.

### Kotlin & Gradle

Official skills from the Kotlin and Gradle teams (outside android/skills):

- [Kotlin/kotlin-agent-skills](https://github.com/Kotlin/kotlin-agent-skills) — Official Kotlin skills; for Android see [`kotlin-tooling-agp9-migration`](https://github.com/Kotlin/kotlin-agent-skills/tree/main/skills/kotlin-tooling-agp9-migration) (KMP → AGP 9) and [`kotlin-tooling-java-to-kotlin`](https://github.com/Kotlin/kotlin-agent-skills/tree/main/skills/kotlin-tooling-java-to-kotlin). `SKILL.md + plugin + evals` · Apache-2.0
- [gradle/gradle-skills](https://github.com/gradle/gradle-skills) — Official Gradle build audit (`gradle-best-practices`) and wrapper upgrade skills with versioned evals. Does not cover AGP-specific issues. `SKILL.md + evals` · Apache-2.0

## Maintainer's Skills

Skills included in this repo (source in [`skills/`](skills/)), authored by [zwdroid](https://github.com/zwdroid):

- [zwdroid-android-bug-analysis](skills/zwdroid-android-bug-analysis/) — Android/AAOS bug 根因分析（RCA）工作流：状态机 + 证据链纪律，boot session/时钟跳变/日志损耗感知的索引与切片，双通道定位，ANR trace/tombstone/dropbox 制品解析。
- [zwdroid-android-jadx](skills/zwdroid-android-jadx/) — 使用 jadx 反编译 Android APK / dex / jar / aar；将 logcat 与源码交叉引用以定位 Bug。
- [zwdroid-android-logcat-analysis](skills/zwdroid-android-logcat-analysis/) — 解析 Android/AAOS logcat（threadtime 格式）；结构化事件索引、时间线、异常信号检测，playbook 驱动的 framework 问题诊断。

## Community Skills

Third-party skills, linked rather than copied into this repo. Review each project's license and content before installing.

### Compose & Kotlin

- [chrisbanes/skills](https://github.com/chrisbanes/skills) — Compose (animations, component design, focus, performance, state/effects, UI testing), Kotlin API design / concurrency / control flow, benchmark comparison, `gradle-run`. The repo also contains general agent-workflow skills. `SKILL.md + plugin` · Apache-2.0
- [aldefy/compose-skill](https://github.com/aldefy/compose-skill) — Compose expert skill grounded in androidx / compose-multiplatform API references. `SKILL.md + plugin` · MIT; bundled API excerpts under `references/source-code/` noted as Apache-2.0
- [hamen/compose_skill](https://github.com/hamen/compose_skill) — Compose authoring agent plus a scored (0–100) Compose audit, each with evals. `SKILL.md + plugin + evals` · MIT · last updated 2026-07
- [Meet-Miyani/compose-skill](https://github.com/Meet-Miyani/compose-skill) — Seven Compose / Compose Multiplatform skills from architecture to platform integration; self-reported multi-model evals. `SKILL.md + plugin` · MIT
- [maxrave-dev/kotlin-footguns](https://github.com/maxrave-dev/kotlin-footguns) — 228 production-mined traps for Kotlin, Compose Multiplatform and desktop JVM, loaded on demand. `SKILL.md + plugin` · GPL-3.0 · star/fork ratio is unusual, treat popularity as unverified

### Architecture, Data & KMP

- [rcosteira79/android-skills](https://github.com/rcosteira79/android-skills) — 21 Android/KMP skills: data-layer error boundaries, coroutines/Flow, Gradle build performance, Koin, Paging, testing. `SKILL.md + Claude/Codex marketplace` · MIT
- [mmiani/kotlin-kmp-claude-agent-skills](https://github.com/mmiani/kotlin-kmp-claude-agent-skills) — 15 KMP skills: Gradle governance, data layer, navigation, deep links, testing, code review. `SKILL.md` · Apache-2.0 notice · last updated 2026-08

### Performance & Debugging

- [skydoves/compose-performance-skills](https://github.com/skydoves/compose-performance-skills) — 26 symptom-routed Compose performance skills (stability, recomposition, lazy layouts, R8, Baseline Profiles) with an `INDEX.md`. `SKILL.md` · Apache-2.0 · last updated 2026-06
- [Gracker/Perfetto-Skills](https://github.com/Gracker/Perfetto-Skills) — Portable agent skill packaging SmartPerfetto's analysis workflows without its backend/UI: a `perfetto-performance-analysis` router skill with 14 workflows, 198 executable skills, and 637 curated SQL queries; installable via the `skills` CLI into Claude Code, Codex, or OpenCode. Community complement to the official android-profiler. `SKILL.md` · LICENSE: AGPL-3.0-or-later (README also mentions Apache-2.0)
- [Gracker/SmartPerfetto](https://github.com/Gracker/SmartPerfetto) — AI-assisted Perfetto trace analysis platform: Web UI (forked Perfetto UI + AI assistant plugin), `smp` CLI, and a layered YAML skill system (atomic/composite/deep/comparison/module skills) covering startup, scrolling jank, ANR, memory, Binder, thermal, and rendering-pipeline scenarios. `platform` · AGPL-3.0-or-later

### Compose & UI Design

- [mobile-android-design (wshobson/agents)](https://github.com/wshobson/agents/tree/main/plugins/ui-design/skills/mobile-android-design) — Material Design 3 and Jetpack Compose design patterns. `SKILL.md` · MIT
- [impeccable (pbakaus/impeccable)](https://github.com/pbakaus/impeccable/tree/main/skill) — General design-review skill; native Android guidance (M3, system back, "Android slop test") lives in [`reference/android.md`](https://github.com/pbakaus/impeccable/blob/main/skill/reference/android.md). `design skill (Android reference)` · Apache-2.0 · review installer hooks before installing; install via the project's installer (`npx impeccable …`), `skill/` is the source directory, not a copy-ready skill

### Release & Play

- [mobile-release (alirezarezvani/claude-skills)](https://github.com/alirezarezvani/claude-skills/tree/main/engineering/skills/mobile-release) — Pre-submission checks (target API, 16 KB page size, exported components, Data safety) and crash/ANR-based staged-rollout gates; iOS + Android. `SKILL.md + stdlib scripts` · MIT

### Reverse Engineering & Security

> Use only on apps you own or are explicitly authorized to analyze.

- [SimoneAvogadro/android-reverse-engineering-skill](https://github.com/SimoneAvogadro/android-reverse-engineering-skill) — Decompile APK/XAPK/AAR and extract HTTP APIs (Retrofit/OkHttp/Ktor/Apollo), recovering Kotlin names under R8. `SKILL.md + plugin` · Apache-2.0 · authorized use only
- [firebase-apk-scanner (trailofbits/skills)](https://github.com/trailofbits/skills/tree/main/plugins/firebase-apk-scanner) — Scan APKs for Firebase misconfigurations; manual invocation only, makes network requests. `SKILL.md` · CC-BY-SA-4.0 (link only) · authorized targets only

### Community Skill Packs

- [new-silvermoon/awesome-android-agent-skills](https://github.com/new-silvermoon/awesome-android-agent-skills) — 17 Copilot-layout skills covering architecture/Hilt, data, coroutines, Compose, Gradle, accessibility. `SKILL.md (.github/skills)` · Apache-2.0 · last updated 2026-07
- [android-native-dev (MiniMax-AI/skills)](https://github.com/MiniMax-AI/skills/tree/main/skills/android-native-dev) — General Android native guide: Material 3, Compose, accessibility, build troubleshooting; may overlap with official skills. `SKILL.md` · MIT
- [Drjacky/claude-android-ninja](https://github.com/Drjacky/claude-android-ninja) — Single all-in-one Android skill (modular architecture, Hilt, Room, Navigation 3, Gradle) with extensive references/templates; solo-maintained, content not fully reviewed. `SKILL.md` · Apache-2.0 · last updated 2026-09
- [fluxxion82/android-emulator-skill](https://github.com/fluxxion82/android-emulator-skill) — Scripts that let a coding agent build, test and drive Android apps through `adb`, `uiautomator`, emulator tools and Gradle; parser fixtures come from real API 33/35 emulators, with CI coverage for emulator tests and Claude Code/Codex plugin installs. `SKILL.md + scripts + plugin` · MIT

## Skills from Production Repos

Skills that live inside real projects. They were written for that project's own workflow, so expect to adapt them.

- [shark-dive (square/leakcanary)](https://github.com/square/leakcanary/tree/main/.claude/skills/shark-dive) — Investigate Android/JVM `.hprof` heap dumps by driving the Shark Dive desktop app. `project SKILL.md` · Apache-2.0 · macOS only; requires building Shark Dive from the leakcanary repo (`./shark-dive.sh`); no released binary as of 2026-12
- [btrace-perfetto (getsentry/sentry-java)](https://github.com/getsentry/sentry-java/tree/main/.claude/skills/btrace-perfetto) — Capture and compare Perfetto traces across branches with btrace 3.0 on device; written for the Sentry SDK repo. `project SKILL.md` · MIT

## Vendor / SDK Skills

- [google-mobile-ads-android-migrate-to-next-gen (google/skills)](https://github.com/google/skills/tree/main/skills/ads/google-mobile-ads-android-migrate-to-next-gen) — Official skill for migrating from play-services-ads to the Google Mobile Ads Next-Gen SDK. See also the cross-platform [google-mobile-ads-get-started](https://github.com/google/skills/tree/main/skills/ads/google-mobile-ads-get-started). `SKILL.md` · Apache-2.0
- [firebase-crashlytics (firebase/agent-skills)](https://github.com/firebase/agent-skills/tree/main/skills/firebase-crashlytics) — Official Crashlytics setup and usage, with an Android setup reference. `SKILL.md` · Apache-2.0
- [apollo-kotlin (apollographql/skills)](https://github.com/apollographql/skills/tree/main/skills/apollo-kotlin) — Official Apollo Kotlin (Android/KMP GraphQL codegen). `SKILL.md` · MIT

## Rules & Instructions

- [android-sdk.mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc/blob/main/rules-mdc/android-sdk.mdc) · [jetpack-compose.mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc/blob/main/rules-mdc/jetpack-compose.mdc) · [gradle.mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc/blob/main/rules-mdc/gradle.mdc) (sanjeed5/awesome-cursor-rules-mdc) — Cursor rules for Android SDK, Jetpack Compose and Gradle. `.mdc` · CC0-1.0

## Tools that work well with skills

Tools, CLIs and MCP servers rather than skill packs. Some ship a companion skill.

- [kakao/prevue](https://github.com/kakao/prevue) — Lets agents see Compose Previews about a second after each save. `tool + SKILL.md` · Apache-2.0
- [PatilShreyas/debroid](https://github.com/PatilShreyas/debroid) — Headless JDWP debugger CLI for agents (breakpoints, memory) with a bundled skill. `CLI + SKILL.md` · Apache-2.0
- [XueHua-s/DroidXRay](https://github.com/XueHua-s/DroidXRay) — In-app debug hub and MCP bridge: inspect and mock OkHttp traffic, query/edit Room/SQLite/MMKV/DataStore, read files/logs, and inspect live View/Compose UI from a browser or agent; the release noop artifact keeps the debug surface out of release builds. `Android library + MCP + SKILL.md` · Apache-2.0 · new project as of 2026-12; use in debug builds only
- [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp) — MCP server for emulator/device UI automation. `MCP` · Apache-2.0
- [callstack/agent-device](https://github.com/callstack/agent-device) — CLI, MCP server and typed Node.js API for agents to inspect, control and verify Android/iOS and other apps through accessibility snapshots, refs, replayable sessions and reviewable evidence; local use needs no account, hosted device clouds are optional. `CLI + MCP + API` · MIT
- [skydoves/android-skills-mcp](https://github.com/skydoves/android-skills-mcp) — Serves android/skills over MCP and exports them to Cursor/Copilot/other rule formats; packaging, not new content. `MCP / packager` · Apache-2.0
- [Gracker/perfetto-tools](https://github.com/Gracker/perfetto-tools) — Reproducible Android Perfetto capture, FPS measurement, and Simpleperf workflows: pinned toolchain (Platform-Tools, Perfetto v57.2), one-click trace capture scripts, 6 preset trace configs, and automated scroll FPS reports. `scripts` · Apache-2.0

## Mobile GUI Agents & Evaluation

Phone-operation agents and benchmarks rather than development skills. They can control real devices and send screen content to models; use a test device and review permissions, credentials, network traffic and install scripts first.

- [minitap-ai/mobile-use](https://github.com/minitap-ai/mobile-use) — Open-source natural-language agent for Android devices and iOS simulators with a multi-agent planner/executor architecture, local device quickstart, benchmark runner and a `mobile-use-setup` agent skill; the AndroidWorld result is self-reported. `agent framework + SKILL.md` · Apache-2.0
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) — GitHub Actions template for parallel persona-driven Claude testers on Android emulators and iOS simulators; reports flow, localization, layout and accessibility issues with screenshots, encrypted artifacts, cost/stop limits, and explicit non-determinism boundaries. `QA template + plugin + workflows` · MIT
- [google-research/android_world](https://github.com/google-research/android_world) — Reproducible live-emulator benchmark for autonomous Android agents: 116 hand-crafted tasks across 20 apps, dynamically instantiated parameters, durable reward signals and MiniWoB++ integration. `benchmark/environment` · Apache-2.0 · older than most entries, but still maintained and used by current mobile-agent projects
- [THUDM/Android-Lab](https://github.com/THUDM/Android-Lab) — Systematic Android-agent benchmark and training framework: 138 tasks across nine offline-capable apps, predefined AVD/Docker environments, reproducible evaluation metrics, and the Android Instruct dataset. `benchmark/environment + dataset` · MIT · last updated 2025-08

## General Engineering References (not Android-specific)

General-purpose engineering skills that also help on Android projects. Replace npm/pytest examples with `./gradlew test`, `./gradlew connectedAndroidTest`, etc.

- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) — TDD, debugging, code review, security, CI/CD, git workflow skills. Skip the Web-centric `performance-optimization`. `SKILL.md` · MIT
- [obra/superpowers](https://github.com/obra/superpowers) — Systematic debugging, TDD, verification-before-completion methodology. `SKILL.md` · MIT
- [gha-security-review (getsentry/skills)](https://github.com/getsentry/skills/tree/main/skills/gha-security-review) — Review GitHub Actions workflows for security issues (keystore/secrets exposure). `SKILL.md` · Apache-2.0

## Using the Skills in This Repo

The repo's `.claude/skills/` is auto-loaded by Claude Code as **project-scoped skills** when you start a session inside the repo:

```bash
git clone https://github.com/AnswerZhao/awsome-android-skills
cd awsome-android-skills
# Open Claude Code here — skills are immediately available
```

For **global** availability, symlink a skill into your user-level skills dir:

```bash
ln -s "$PWD/skills/zwdroid-android-jadx" ~/.claude/skills/zwdroid-android-jadx
```

## Contributing

Suggestions welcome — open an issue to propose new community skills or fixes. When adding an entry, follow the awesome-list format: `- [name](link) — one-line description.` For third-party entries, append the form, license and any boundary notes (for example ``- [name](link) — purpose. `SKILL.md` · MIT · note``). Do not hard-code star counts.

## License

TBD — MIT or Apache-2.0. Official skills are licensed by Google under the terms in [android/skills](https://github.com/android/skills/blob/main/LICENSE.txt).

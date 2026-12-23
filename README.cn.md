# Awesome Android Skills [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> [English](README.md) | 中文

> Android 开发的 agent skill 精选集 —— 收录 Android 团队官方 skill 与精选社区 skill。

Agent Skill 是模块化的 `SKILL.md` 指令文件，教会 AI 编码助手（Claude Code、Gemini CLI、Cursor 等）完成特定 Android 任务 —— 按需加载，始终基于最新最佳实践。

## 目录

- [官方 Skills](#官方-skills) —— 由 Android 团队维护，见 [android/skills](https://github.com/android/skills)
  - [Compose 与 UI](#compose-与-ui) · [构建与工具链](#构建与工具链) · [性能与 Profiling](#性能与-profiling) · [应用开发](#应用开发) · [安全](#安全) · [迁移](#迁移) · [Play 商店](#play-商店) · [TV、车载与小部件](#tv车载与小部件) · [新形态与端侧 AI](#新形态与端侧-ai) · [Kotlin 与 Gradle](#kotlin-与-gradle)
- [维护者 Skills](#维护者-skills) —— 本仓库收录
- [社区 Skills](#社区-skills)
  - [Compose 与 Kotlin](#compose-与-kotlin) · [架构、数据与 KMP](#架构数据与-kmp) · [性能与调试](#性能与调试) · [Compose 与 UI 设计](#compose-与-ui-设计) · [发布与 Play](#发布与-play) · [逆向工程与安全](#逆向工程与安全) · [社区 Skill 合集](#社区-skill-合集)
- [来自生产仓库的 Skills](#来自生产仓库的-skills)
- [厂商 / SDK Skills](#厂商--sdk-skills)
- [规则与指令](#规则与指令)
- [适合与 skill 搭配的工具](#适合与-skill-搭配的工具)
- [移动 GUI Agent 与评测](#移动-gui-agent-与评测)
- [通用工程参考（非 Android 专属）](#通用工程参考非-android-专属)
- [使用本仓库的 Skills](#使用本仓库的-skills)
- [贡献](#贡献)

社区条目统一写成 ``- [名称](链接) —— 用途。`形态` · license · 备注``。正文刻意不写 star 数：star 变化很快，只能说明热度，不能证明质量。链接最近一次核验时间为 2026-12-23。

## 官方 Skills

由 Android 团队维护 → [github.com/android/skills](https://github.com/android/skills)。上游会批量调整目录，这里的链接可能暂时落后于最新结构。

可以用 Android CLI 安装，也可以作为 agent 插件安装，或者直接把 skill 目录复制到 agent 的技能目录：

```bash
# Android CLI：为检测到的所有 agent 安装全部 Android skill
android skills add --all

# Claude Code 插件
/plugin marketplace add android/skills
/plugin install android-skills@android-skills

# Codex 插件
codex plugin marketplace add android/skills
codex plugin add android-skills@android-skills
```

### Compose 与 UI

- [migrate-xml-views-to-jetpack-compose](https://github.com/android/skills/tree/main/jetpack-compose/migration/migrate-xml-views-to-jetpack-compose) —— XML View 迁移到 Jetpack Compose 的结构化工作流。
- [adaptive](https://github.com/android/skills/tree/main/jetpack-compose/adaptive) —— 让 UI 适配不同屏幕尺寸与设备形态。
- [edge-to-edge](https://github.com/android/skills/tree/main/system/edge-to-edge) —— 将 Jetpack Compose 应用迁移到自适应 edge-to-edge 显示。
- [jetpack-compose-performance](https://github.com/android/skills/tree/main/jetpack-compose/jetpack-compose-performance) —— 诊断并优化 Jetpack Compose 界面性能，重点是重组和卡顿。
- [ink-app-builder](https://github.com/android/skills/tree/main/jetpack-compose/ink/ink-app-builder) —— 用 Ink API 给应用加上手写和自由绘制能力。
- [ink-custom-brush-builder](https://github.com/android/skills/tree/main/jetpack-compose/ink/ink-custom-brush-builder) —— 自定义 Ink 的 `BrushFamily` 笔刷。

> 原来的 `styles` skill（`jetpack-compose/theming/styles`）已于 2026-10-26 被上游删除，目前没有已知的替代项。

### 构建与工具链

- [agp-9-upgrade](https://github.com/android/skills/tree/main/build-system/agp/agp-9-upgrade) —— 将 Android 项目升级/迁移到 Android Gradle Plugin 9。
- [android-cli](https://github.com/android/skills/tree/main/devtools/android-cli) —— 安装与使用 `android` CLI：创建项目、在设备上运行应用、管理工具链。

### 性能与 Profiling

- [r8-analyzer](https://github.com/android/skills/tree/main/performance/r8-analyzer) —— 分析构建文件与 R8 keep 规则，找出冗余与混淆裁剪问题。
- [android-profiler](https://github.com/android/skills/tree/main/profilers/android-profiler) —— 录制并分析 Android 性能数据（system trace、CPU、heap）。原 `perfetto-sql` / `perfetto-trace-analysis` 两个 skill 已于 2026-08-17 并入这里，它是官方的继任位置，包含 `workflows/system-trace-analysis`、`workflows/perfetto-trace-recording` 和 PerfettoSQL 参考资料；不保证与旧 skill 能力一一对应。
- [anr-audit-and-fix](https://github.com/android/skills/tree/main/performance/anr-audit-and-fix) —— 审查代码中的 ANR 风险，并分析 ANR 堆栈。

### 应用开发

- [navigation-3](https://github.com/android/skills/tree/main/navigation/navigation-3) —— 安装并迁移到 Jetpack Navigation 3。
- [navigation-event](https://github.com/android/skills/tree/main/navigation/navigation-event) —— 用 NavigationEvent 库拦截返回手势，实现预测性返回动画。
- [testing-setup](https://github.com/android/skills/tree/main/testing/testing-setup) —— 分析项目并为原生 Android 应用制定测试策略。
- [camerax](https://github.com/android/skills/tree/main/camera/camerax) —— CameraX 相机开发技术指导。
- [media3-cast-integration](https://github.com/android/skills/tree/main/media/media3-cast-integration) —— 基于 Jetpack Media3 接入 Google Cast 投屏。
- [verified-email](https://github.com/android/skills/tree/main/identity/verified-email) —— 实现验证邮箱获取的完整工作流。
- [restore-credentials](https://github.com/android/skills/tree/main/identity/restore-credentials) —— 实现 Restore Credentials，让用户换新设备后无感登录。
- [phone-number-verification](https://github.com/android/skills/tree/main/identity/digital-credentials/phone-number-verification) —— 通过 Credential Manager 验证手机号，不依赖短信验证码。
- [credential-holder](https://github.com/android/skills/tree/main/identity/digital-credentials/credential-holder) —— 实现数字凭证持有方（钱包）的注册与出示流程。
- [credential-issuer](https://github.com/android/skills/tree/main/identity/digital-credentials/credential-issuer) —— 在 Android 发证应用中向持有方钱包签发数字凭证。
- [credential-verifier](https://github.com/android/skills/tree/main/identity/digital-credentials/credential-verifier) —— 请求并核验数字凭证，例如 ISO mdoc 移动驾照。

### 安全

- [android-intent-security](https://github.com/android/skills/tree/main/security/android-intent-security) —— 审计与加固 Android Intent 使用的最佳实践。
- [android-permissions-security](https://github.com/android/skills/tree/main/security/android-permissions-security) —— 审计并修复权限和 IPC 组件问题，包括调用方校验。
- [android-jni-security](https://github.com/android/skills/tree/main/security/android-jni-security) —— 审计并修复 JNI 与 native C/C++ 边界上的安全问题。

### 迁移

- [ios-to-android](https://github.com/android/skills/tree/main/migration/ios-to-android) —— 统筹把 iOS/Swift 功能移植到 Android。

### Play 商店

- [play-billing-library-version-upgrade](https://github.com/android/skills/tree/main/play/play-billing-library-version-upgrade) —— 将项目升级/迁移到更新的 Play Billing Library 版本。
- [play-policy-insights](https://github.com/android/skills/tree/main/play/play-policy-insights) —— 按 Google Play 政策域审计应用；交叉比对静态代码分析与 Play Console 声明，生成合规报告。
- [engage-sdk-integration](https://github.com/android/skills/tree/main/play/engage-sdk-integration) —— 集成、调试并解决 Play Engage SDK 的实现问题。

### TV、车载与小部件

- [leanback-to-compose-tv-migration](https://github.com/android/skills/tree/main/tv/leanback-to-compose-tv-migration) —— 把 Android TV 应用从 Leanback/View 迁移到 Compose for TV。
- [android-for-cars-parked-apps](https://github.com/android/skills/tree/main/cars/android-for-cars-parked-apps) —— 让视频、游戏和浏览器类应用适配 Android Auto / Android Automotive OS 的驻车场景。
- [glance-canonical-layouts](https://github.com/android/skills/tree/main/system/glance-canonical-layouts) —— 用 Jetpack Glance 的标准布局构建桌面小部件。
- [glance-appwidget-updates-and-memory](https://github.com/android/skills/tree/main/system/glance-appwidget-updates-and-memory) —— 管理 AppWidget 的状态更新、后台同步和 RemoteViews 内存占用。

### 新形态与端侧 AI

- [appfunctions](https://github.com/android/skills/tree/main/device-ai/appfunctions) —— 分析应用、识别关键用户流程并通过 AppFunctions 暴露。
- [wear-compose-m3](https://github.com/android/skills/tree/main/wear/wear-compose-m3) —— Wear OS Compose Material3 开发专家指导。
- [wear-widgets](https://github.com/android/skills/tree/main/wear/wear-widgets) —— 用 Glance Wear 创建、迁移和验证 Wear OS 小部件。
- [display-glasses-with-jetpack-compose-glimmer](https://github.com/android/skills/tree/main/xr/display-glasses-with-jetpack-compose-glimmer) —— 使用 Jetpack Compose Glimmer 为显示眼镜开发投射式 Android XR 应用的指南。
- [projected-hardware](https://github.com/android/skills/tree/main/xr/projected-hardware) —— 在投射式 Android XR 体验中访问和管理硬件。
- [litert-lm](https://github.com/android/skills/tree/main/device-ai/litert/litert-lm) —— 用 LiteRT-LM 在端侧（CPU/GPU）运行开源文本大模型。
- [litert-runtime](https://github.com/android/skills/tree/main/device-ai/litert/litert-runtime) —— 配置并实现 LiteRT（`.tflite`）端侧推理。
- [ml-kit-genai-prompt-api](https://github.com/android/skills/tree/main/device-ai/ml-kit-genai-prompt-api) —— 接入 ML Kit GenAI Prompt API。
- [ml-kit-genai-decision](https://github.com/android/skills/tree/main/device-ai/ml-kit-genai-decision) —— 用 ML Kit GenAI 在端侧做快速、经过校准的判断。
- [ml-kit-genai-embedding](https://github.com/android/skills/tree/main/device-ai/ml-kit-genai-embedding) —— 结合 AppSearch 在端侧生成文本/多模态 embedding。
- [mlkit-agent-api](https://github.com/android/skills/tree/main/device-ai/mlkit-agent-api) —— 用 ML Kit Agent API 构建端侧 agent 工作流。

### Kotlin 与 Gradle

Kotlin 团队和 Gradle 团队的官方 skill（不在 android/skills 仓库内）：

- [Kotlin/kotlin-agent-skills](https://github.com/Kotlin/kotlin-agent-skills) —— Kotlin 官方 skill 合集。Android 相关的是 [`kotlin-tooling-agp9-migration`](https://github.com/Kotlin/kotlin-agent-skills/tree/main/skills/kotlin-tooling-agp9-migration)（KMP 项目迁移到 AGP 9）和 [`kotlin-tooling-java-to-kotlin`](https://github.com/Kotlin/kotlin-agent-skills/tree/main/skills/kotlin-tooling-java-to-kotlin)。`SKILL.md + plugin + evals` · Apache-2.0
- [gradle/gradle-skills](https://github.com/gradle/gradle-skills) —— Gradle 官方的构建审查（`gradle-best-practices`）和 wrapper 升级 skill，附带按版本维护的 evals。不涉及 AGP 专属问题。`SKILL.md + evals` · Apache-2.0

## 维护者 Skills

本仓库收录的 skill（源码在 [`skills/`](skills/)），由 [zwdroid](https://github.com/zwdroid) 编写：

- [zwdroid-android-bug-analysis](skills/zwdroid-android-bug-analysis/) —— Android/AAOS bug 根因分析（RCA）工作流：状态机 + 证据链纪律，boot session/时钟跳变/日志损耗感知的索引与切片，双通道定位，ANR trace/tombstone/dropbox 制品解析。
- [zwdroid-android-jadx](skills/zwdroid-android-jadx/) —— 使用 jadx 反编译 Android APK / dex / jar / aar；将 logcat 与源码交叉引用以定位 Bug。
- [zwdroid-android-logcat-analysis](skills/zwdroid-android-logcat-analysis/) —— 解析 Android/AAOS logcat（threadtime 格式）；结构化事件索引、时间线、异常信号检测，playbook 驱动的 framework 问题诊断。

## 社区 Skills

第三方 skill，只放链接，不复制进本仓库。安装前请自行查看各项目的 license 和内容。

### Compose 与 Kotlin

- [chrisbanes/skills](https://github.com/chrisbanes/skills) —— 覆盖 Compose（动画、组件设计、焦点、性能、状态与副作用、UI 测试）、Kotlin API 设计 / 并发 / 控制流、benchmark 对比和 `gradle-run`。仓库里另有一些通用 agent 工作流 skill。`SKILL.md + plugin` · Apache-2.0
- [aldefy/compose-skill](https://github.com/aldefy/compose-skill) —— 以 androidx / compose-multiplatform API 源码为依据的 Compose 专家 skill。`SKILL.md + plugin` · MIT；`references/source-code/` 下附带的 API 摘录标注为 Apache-2.0
- [hamen/compose_skill](https://github.com/hamen/compose_skill) —— 一个 Compose 编写 agent 加一个 0–100 打分的 Compose 审查，两者都带 evals。`SKILL.md + plugin + evals` · MIT · 最近更新 2026-07
- [Meet-Miyani/compose-skill](https://github.com/Meet-Miyani/compose-skill) —— 7 个 Compose / Compose Multiplatform skill，从架构一直覆盖到平台集成；多模型 evals 为作者自报。`SKILL.md + plugin` · MIT
- [maxrave-dev/kotlin-footguns](https://github.com/maxrave-dev/kotlin-footguns) —— 从生产环境总结的 228 个 Kotlin、Compose Multiplatform 和桌面 JVM 陷阱，按需加载。`SKILL.md + plugin` · GPL-3.0 · star/fork 比例异常，热度未经核实

### 架构、数据与 KMP

- [rcosteira79/android-skills](https://github.com/rcosteira79/android-skills) —— 21 个 Android/KMP skill：数据层错误边界、协程/Flow、Gradle 构建性能、Koin、Paging、测试。`SKILL.md + Claude/Codex marketplace` · MIT
- [mmiani/kotlin-kmp-claude-agent-skills](https://github.com/mmiani/kotlin-kmp-claude-agent-skills) —— 15 个 KMP skill：Gradle 治理、数据层、导航、deep link、测试、代码审查。`SKILL.md` · Apache-2.0 notice · 最近更新 2026-08

### 性能与调试

- [skydoves/compose-performance-skills](https://github.com/skydoves/compose-performance-skills) —— 26 个按症状分流的 Compose 性能 skill（稳定性、重组、lazy 布局、R8、Baseline Profile），附 `INDEX.md` 索引。`SKILL.md` · Apache-2.0 · 最近更新 2026-06
- [Gracker/Perfetto-Skills](https://github.com/Gracker/Perfetto-Skills) —— 便携式 agent skill，将 SmartPerfetto 的分析工作流独立打包（不依赖其后端/UI）：`perfetto-performance-analysis` 路由 skill 含 14 个工作流、198 个可执行 skill、637 条精选 SQL 查询；可通过 `skills` CLI 安装到 Claude Code、Codex、OpenCode。可作为官方 android-profiler 的社区补充。`SKILL.md` · LICENSE：AGPL-3.0-or-later（README 中还提到 Apache-2.0）
- [Gracker/SmartPerfetto](https://github.com/Gracker/SmartPerfetto) —— AI 辅助的 Perfetto trace 分析平台：Web UI（Fork 的 Perfetto UI + AI 助手插件）、`smp` CLI，以及分层 YAML skill 系统（atomic/composite/deep/comparison/module），覆盖启动、滑动卡顿、ANR、内存、Binder、热节流、渲染管线等场景。`platform` · AGPL-3.0-or-later

### Compose 与 UI 设计

- [mobile-android-design (wshobson/agents)](https://github.com/wshobson/agents/tree/main/plugins/ui-design/skills/mobile-android-design) —— Material Design 3 与 Jetpack Compose 设计模式。`SKILL.md` · MIT
- [impeccable (pbakaus/impeccable)](https://github.com/pbakaus/impeccable/tree/main/skill) —— 通用设计评审 skill；原生 Android 部分（M3、系统返回、“Android slop test”）在 [`reference/android.md`](https://github.com/pbakaus/impeccable/blob/main/skill/reference/android.md)。`design skill (Android reference)` · Apache-2.0 · 安装前先检查安装器的 hook；请用项目自带的安装器（`npx impeccable …`）安装，`skill/` 是源码目录，不能直接复制使用

### 发布与 Play

- [mobile-release (alirezarezvani/claude-skills)](https://github.com/alirezarezvani/claude-skills/tree/main/engineering/skills/mobile-release) —— 上架前检查（target API、16 KB 页大小、exported 组件、Data safety），以及基于崩溃/ANR 数据的分阶段发布闸门；同时支持 iOS 和 Android。`SKILL.md + stdlib scripts` · MIT

### 逆向工程与安全

> 只能用于你自己的应用，或已获得明确授权分析的应用。

- [SimoneAvogadro/android-reverse-engineering-skill](https://github.com/SimoneAvogadro/android-reverse-engineering-skill) —— 反编译 APK/XAPK/AAR 并提取 HTTP API（Retrofit/OkHttp/Ktor/Apollo），能在 R8 混淆下还原 Kotlin 命名。`SKILL.md + plugin` · Apache-2.0 · 仅限授权使用（authorized use only）
- [firebase-apk-scanner (trailofbits/skills)](https://github.com/trailofbits/skills/tree/main/plugins/firebase-apk-scanner) —— 扫描 APK 中的 Firebase 配置错误；只能手动触发，运行时会发起网络请求。`SKILL.md` · CC-BY-SA-4.0（仅链接）· 仅限授权目标（authorized targets only）

### 社区 Skill 合集

- [new-silvermoon/awesome-android-agent-skills](https://github.com/new-silvermoon/awesome-android-agent-skills) —— 17 个 Copilot 目录结构的 skill，覆盖架构/Hilt、数据层、协程、Compose、Gradle、无障碍。`SKILL.md (.github/skills)` · Apache-2.0 · 最近更新 2026-07
- [android-native-dev (MiniMax-AI/skills)](https://github.com/MiniMax-AI/skills/tree/main/skills/android-native-dev) —— 通用的 Android 原生开发指南：Material 3、Compose、无障碍、构建排错；可能与官方 skill 有重叠。`SKILL.md` · MIT
- [Drjacky/claude-android-ninja](https://github.com/Drjacky/claude-android-ninja) —— 单个大而全的 Android skill（模块化架构、Hilt、Room、Navigation 3、Gradle），附大量参考资料和模板；个人维护，内容未完整审阅。`SKILL.md` · Apache-2.0 · 最近更新 2026-09
- [fluxxion82/android-emulator-skill](https://github.com/fluxxion82/android-emulator-skill) —— 让编码 agent 通过 `adb`、`uiautomator`、emulator 工具和 Gradle 构建、测试并驱动 Android 应用的脚本；解析器 fixture 来自真实 API 33/35 模拟器，CI 覆盖模拟器测试和 Claude Code/Codex 插件安装。`SKILL.md + scripts + plugin` · MIT

## 来自生产仓库的 Skills

这些 skill 放在真实项目里，是为该项目自己的工作流写的，拿来用时需要自行调整。

- [shark-dive (square/leakcanary)](https://github.com/square/leakcanary/tree/main/.claude/skills/shark-dive) —— 驱动 Shark Dive 桌面应用分析 Android/JVM 的 `.hprof` 堆转储。`project SKILL.md` · Apache-2.0 · 仅支持 macOS（macOS only）；需要从 leakcanary 源码自行构建 Shark Dive（`./shark-dive.sh`）；截至 2026-12 没有发布二进制包
- [btrace-perfetto (getsentry/sentry-java)](https://github.com/getsentry/sentry-java/tree/main/.claude/skills/btrace-perfetto) —— 在设备上用 btrace 3.0 抓取 Perfetto trace，并在不同分支之间对比；原本是为 Sentry SDK 仓库写的。`project SKILL.md` · MIT

## 厂商 / SDK Skills

- [google-mobile-ads-android-migrate-to-next-gen (google/skills)](https://github.com/google/skills/tree/main/skills/ads/google-mobile-ads-android-migrate-to-next-gen) —— 官方 skill，把 play-services-ads 迁移到 Google Mobile Ads Next-Gen SDK。另见跨平台的 [google-mobile-ads-get-started](https://github.com/google/skills/tree/main/skills/ads/google-mobile-ads-get-started)。`SKILL.md` · Apache-2.0
- [firebase-crashlytics (firebase/agent-skills)](https://github.com/firebase/agent-skills/tree/main/skills/firebase-crashlytics) —— 官方的 Crashlytics 接入与使用指南，附 Android 接入参考。`SKILL.md` · Apache-2.0
- [apollo-kotlin (apollographql/skills)](https://github.com/apollographql/skills/tree/main/skills/apollo-kotlin) —— Apollo Kotlin 官方 skill（Android/KMP 的 GraphQL 代码生成）。`SKILL.md` · MIT

## 规则与指令

- [android-sdk.mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc/blob/main/rules-mdc/android-sdk.mdc) · [jetpack-compose.mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc/blob/main/rules-mdc/jetpack-compose.mdc) · [gradle.mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc/blob/main/rules-mdc/gradle.mdc)（sanjeed5/awesome-cursor-rules-mdc）—— 面向 Android SDK、Jetpack Compose 和 Gradle 的 Cursor 规则。`.mdc` · CC0-1.0

## 适合与 skill 搭配的工具

这里放的是工具、CLI 和 MCP 服务，不是 skill 包，其中一些附带配套 skill。

- [kakao/prevue](https://github.com/kakao/prevue) —— 每次保存后大约一秒，agent 就能看到 Compose Preview 的渲染结果。`tool + SKILL.md` · Apache-2.0
- [PatilShreyas/debroid](https://github.com/PatilShreyas/debroid) —— 给 agent 用的无界面 JDWP 调试 CLI（断点、内存），附带 skill。`CLI + SKILL.md` · Apache-2.0
- [XueHua-s/DroidXRay](https://github.com/XueHua-s/DroidXRay) —— 应用内调试中枢和 MCP 桥：查看/mock OkHttp 流量，查询/编辑 Room/SQLite/MMKV/DataStore，读取文件/日志，并在浏览器或 agent 中检查实时 View/Compose UI；release noop 构件不会把调试面带进正式包。`Android library + MCP + SKILL.md` · Apache-2.0 · 2026-12 新项目；只用于 debug 构建
- [mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp) —— 用于模拟器/真机 UI 自动化的 MCP 服务。`MCP` · Apache-2.0
- [callstack/agent-device](https://github.com/callstack/agent-device) —— 给 agent 检查、控制并验证 Android/iOS 等应用的 CLI、MCP 服务和类型化 Node.js API；基于 accessibility 快照、refs、可重放会话和可审查证据；本地使用不需要账号，托管设备云是可选项。`CLI + MCP + API` · MIT
- [skydoves/android-skills-mcp](https://github.com/skydoves/android-skills-mcp) —— 通过 MCP 提供 android/skills，并能导出成 Cursor、Copilot 等工具的规则格式；只是重新打包，没有新增内容。`MCP / packager` · Apache-2.0
- [Gracker/perfetto-tools](https://github.com/Gracker/perfetto-tools) —— 可复现的 Android Perfetto 抓取、FPS 测量与 Simpleperf 工作流：固定版本的工具链（Platform-Tools、Perfetto v57.2）、一键抓 trace 脚本、6 个预置 trace 配置、自动滑动 FPS 报告。`scripts` · Apache-2.0

## 移动 GUI Agent 与评测

这里放手机操作 agent 和评测环境，不是开发 skill。它们能控制真实设备，并可能把屏幕内容发给模型；请使用测试设备，先审查权限、凭据、网络流量和安装脚本。

- [minitap-ai/mobile-use](https://github.com/minitap-ai/mobile-use) —— 开源自然语言 Android 设备与 iOS Simulator 操作 agent，采用多 agent planner/executor 架构，提供本地设备 quickstart、benchmark runner 和 `mobile-use-setup` agent skill；AndroidWorld 成绩为项目自报。`agent framework + SKILL.md` · Apache-2.0
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) —— GitHub Actions 模板，在 Android 模拟器和 iOS Simulator 上并行运行 persona 驱动的 Claude 测试 agent；用截图报告流程、翻译、布局和无障碍问题，制品加密，有成本/停止上限，并明确说明结果非确定。`QA template + plugin + workflows` · MIT
- [google-research/android_world](https://github.com/google-research/android_world) —— 面向自主 Android agent 的可复现真实模拟器 benchmark：20 个应用中的 116 个手工任务、动态参数实例化、稳定奖励信号和 MiniWoB++ 集成。`benchmark/environment` · Apache-2.0 · 比多数条目更早，但仍在维护，并被当前移动 agent 项目使用
- [THUDM/Android-Lab](https://github.com/THUDM/Android-Lab) —— 系统化的 Android agent benchmark 与训练框架：9 个可离线运行应用中的 138 个任务、预定义 AVD/Docker 环境、可复现评测指标，以及 Android Instruct 数据集。`benchmark/environment + dataset` · MIT · 最近更新 2025-08

## 通用工程参考（非 Android 专属）

这些是通用工程 skill，并非为 Android 编写，但在 Android 项目里同样有用。使用时把示例里的 npm/pytest 命令换成 `./gradlew test`、`./gradlew connectedAndroidTest` 等。

- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) —— TDD、调试、代码审查、安全、CI/CD、git 工作流相关 skill。偏 Web 的 `performance-optimization` 可以跳过。`SKILL.md` · MIT
- [obra/superpowers](https://github.com/obra/superpowers) —— 系统化调试、TDD、完成前验证等方法论。`SKILL.md` · MIT
- [gha-security-review (getsentry/skills)](https://github.com/getsentry/skills/tree/main/skills/gha-security-review) —— 审查 GitHub Actions workflow 的安全问题（如 keystore、secret 泄露）。`SKILL.md` · Apache-2.0

## 使用本仓库的 Skills

本仓库的 `.claude/skills/` 会在你在仓库目录内启动 Claude Code 会话时，作为**项目级技能**自动加载：

```bash
git clone https://github.com/AnswerZhao/awsome-android-skills
cd awsome-android-skills
# 在此目录打开 Claude Code —— 技能立即可用
```

如需**全局**可用（任何项目都能使用），将 skill 软链到用户级技能目录：

```bash
ln -s "$PWD/skills/zwdroid-android-jadx" ~/.claude/skills/zwdroid-android-jadx
```

## 贡献

欢迎提交 issue 提议新的社区 skill 或修正。添加条目时请遵循 awesome 列表格式：`- [名称](链接) —— 一句话描述。` 第三方条目还需在末尾补上形态、license 和必要的边界说明（例如 ``- [名称](链接) —— 用途。`SKILL.md` · MIT · 备注``）。不要写死 star 数。

## 许可证

待定 —— MIT 或 Apache-2.0。官方 skills 由 Google 按 [android/skills](https://github.com/android/skills/blob/main/LICENSE.txt) 中的条款授权。

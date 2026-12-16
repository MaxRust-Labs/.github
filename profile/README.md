<img width="100%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/banner-en.svg" alt="MaxRust Labs" />

**English** · [Русский](https://github.com/MaxRust-Labs/.github/blob/main/profile/README.ru.md) · [Rust SDK](https://github.com/MaxRust-Labs/max-rust) · [Roadmap](#roadmap)

We build open-source tools for MAX. Today you can use the Rust SDK in your own app or chat from the terminal. We’re also building MaxGram, an Android client that connects directly to MAX.

## Where to start

- **Build a Rust app:** [MaxRust quick start](https://github.com/MaxRust-Labs/max-rust/#60-second-quick-start).
- **Chat from a terminal:** [Build and run MaxCLI](https://github.com/MaxRust-Labs/max-cli#maxcli).
- **Try the Android prototype:** [Build MaxGram](https://github.com/MaxRust-Labs/max-android#build-maxgram).

MaxWeb, MaxServer, and the six HTTP SDKs are at the planning stage. Their repositories currently contain documentation only.

## Projects

<a href="https://github.com/MaxRust-Labs/max-rust"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-rust-en.svg" alt="max-rust · Mobile Rust SDK" /></a> <a href="https://github.com/MaxRust-Labs/max-web"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-web-en.svg" alt="max-web · Independent Web MAX library" /></a>

<a href="https://github.com/MaxRust-Labs/max-cli"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-cli-en.svg" alt="max-cli · Ratatui terminal client" /></a> <a href="https://github.com/MaxRust-Labs/max-android"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-android-en.svg" alt="max-android · MaxGram and UniFFI bridge" /></a>

<a href="https://github.com/MaxRust-Labs/max-server"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-server-en.svg" alt="max-server · Mobile and Web adapters, REST API" /></a> <a href="https://github.com/MaxRust-Labs/max-sdks"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-sdks-en.svg" alt="max-sdks · Tooling for six HTTP clients" /></a>

**Try MaxRust** · [Quick start](https://github.com/MaxRust-Labs/max-rust/#60-second-quick-start) · [Examples](https://github.com/MaxRust-Labs/max-rust/tree/main/crates/max-client/examples) · [Architecture](https://github.com/MaxRust-Labs/max-rust/blob/main/docs/architecture.md)

MaxRust and MaxWeb are independent Rust libraries. MaxCLI and MaxGram use Mobile directly. MaxServer will bring the two protocols together behind one HTTP API for six language SDKs.

**[Explore all seven roadmaps for 0.2.0](https://github.com/MaxRust-Labs/.github/blob/main/ROADMAP.md)** · [MaxCLI](https://github.com/MaxRust-Labs/max-cli) · [MaxRust v0.1.2](https://github.com/MaxRust-Labs/max-rust/releases/tag/v0.1.2)

<a name="roadmap"></a>

## Road to 1.0.0

**MaxRust · 0.1.2** · **Next · 0.2**. The tracks run in parallel. Each milestone describes what we need to verify before moving on.

| Version | Milestone | Ready when |
| --- | --- | --- |
| `0.1.2` | **Mobile SDK** | MaxRust contains five library crates. MaxCLI and MaxGram build in their own repositories. |
| `0.2` | **Architecture** | Separate CLI and UniFFI from the Mobile SDK. Test MaxWeb independently, build MaxGram in CI and validate MaxServer’s mock API against OpenAPI. |
| `0.3` | **Connections** | Sign in, restore a session and sign out with Mobile and Web. Run multiple isolated instances in Docker. |
| `0.4` | **Messaging** | Read history, send, reply, edit and delete through both backends. Deliver live events via WebSocket. Test TypeScript and Python clients. |
| `0.5` | **Media and sync** | Transfer files and voice messages. Recover offline history and queued sends after restart. Test signed webhook retries and Go and PHP clients. |
| `0.6` | **People and groups** | Manage contacts, groups and sessions. Search chats and messages. Add Java and C# and run a shared test across all six SDKs. |
| `0.7` | **Performance** | Benchmark latency, memory, traffic and Android battery use. Compare balanced, performance, low-memory, low-traffic, battery and custom profiles. Test Cargo feature combinations. |
| `0.8` | **Feature complete** | Publish the capability matrix, finish Android screens, align all SDKs with OpenAPI and test server backup and restore. |
| `0.9` | **Public beta** | Freeze public interfaces. Test database upgrades, isolated accounts, load and 72 hours of reconnects. Resolve release blockers. |
| `1.0.0-rc` | **Release candidate** | Verify clean installs and upgrades, the signed APK, containers, package builds, checksums and bilingual guides. |
| `1.0.0` | **Joint release** | Ship MaxRust, MaxWeb, MaxCLI, MaxGram, MaxServer and all six SDKs together with a compatibility table. |

---

MaxRust Labs is an independent community project with no affiliation to MAX or VK.

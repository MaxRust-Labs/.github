<img width="100%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/banner-en.svg" alt="MaxRust Labs" />

**English** · [Русский](https://github.com/MaxRust-Labs/.github/blob/main/profile/README.ru.md) · [Rust SDK](https://github.com/MaxRust-Labs/max-rust) · [Roadmap](#roadmap)

We build open-source tools for MAX. Today you can use the Rust SDK in your own app or chat from the terminal. We’re also building MaxGram, an Android client that connects directly to MAX.

## Projects

<a href="https://github.com/MaxRust-Labs/max-rust"><img width="100%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-rust-en.svg" alt="max-rust · v0.1.1" /></a>

<a href="https://github.com/MaxRust-Labs/max-android"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-android-en.svg" alt="MaxGram · Android" /></a> <a href="https://github.com/MaxRust-Labs/max-web"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-web-en.svg" alt="MaxWeb · Rust" /></a>

<a href="https://github.com/MaxRust-Labs/max-server"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-server-en.svg" alt="MaxServer · REST API" /></a> <a href="https://github.com/MaxRust-Labs/max-sdks"><img width="49%" src="https://raw.githubusercontent.com/MaxRust-Labs/.github/main/assets/max-sdks-en.svg" alt="MaxSDK · TypeScript, Python, Go, PHP, Java, C#" /></a>

**Try MaxRust** · [Quick start](https://github.com/MaxRust-Labs/max-rust/#60-second-quick-start) · [Examples](https://github.com/MaxRust-Labs/max-rust/tree/main/crates/max-client/examples) · [Architecture](https://github.com/MaxRust-Labs/max-rust/blob/main/docs/architecture.md)

For 1.0 we plan two ways to integrate. Rust apps will choose Mobile or Web directly. Other apps will connect to a self-hosted MaxServer through TypeScript, Python, Go, PHP, Java or C#.

<a name="roadmap"></a>

## Road to 1.0.0

**Current tag · 0.1.1** · **Next · 0.2**. The tracks run in parallel. Each milestone describes what we need to verify before moving on.

| Version | Milestone | Ready when |
| --- | --- | --- |
| `0.1.1` | **Mobile SDK** | Rust SDK, terminal chat and UniFFI bridge. The Android prototype is at 0.1.0. |
| `0.2` | **Architecture** | Define shared types, errors and capabilities. Test a mock backend, reproduce Android builds in CI and draft OpenAPI. |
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

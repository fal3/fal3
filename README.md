# Alex Fallah

I build Swift tools for coding agents and local-first meeting workflows for [Wisply](https://www.wisply.ai).

## Try a Swift migration

A cancelled search finishes late. Can it overwrite the results from a newer search? [Follow the Swift 6 example](https://github.com/fal3/swift-apple-skills/blob/main/skills/swift-concurrency-migration/examples/walkthrough.md) from the compiler error to a passing cancellation test, or install the skill in your project.

```sh
npx skills add fal3/swift-apple-skills --skill swift-concurrency-migration
```

The [Swift and Apple platform collection](https://github.com/fal3/swift-apple-skills) also covers [Apple Evaluations](https://github.com/fal3/swift-apple-skills/tree/main/skills/apple-evaluations), [Xcode build diagnostics](https://github.com/fal3/swift-apple-skills/tree/main/skills/xcode-build-diagnostics) and [StoreKit with RevenueCat](https://github.com/fal3/swift-apple-skills/tree/main/skills/storekit-revenuecat).

## Share an Xcode build

<a href="https://github.com/fal3/MacSlim"><img src="https://raw.githubusercontent.com/fal3/MacSlim/main/docs/macslim.png" width="520" alt="MacSlim connects four terminal requests to one build on macOS."></a>

I built [MacSlim](https://github.com/fal3/MacSlim) so terminals and coding agents on the same Mac can share a build in progress. On my M4 Mac mini, four identical requests for a warm Wisply iOS build finished in a median of **6.84 seconds shared** versus **26.23 seconds queued**. Xcode launched once instead of four times.

[See the benchmark and its limits](https://github.com/fal3/MacSlim/blob/main/BENCHMARKS.md#four-requests-for-one-ios-build) or try the demo without Xcode.

```sh
git clone --depth 1 https://github.com/fal3/MacSlim.git
python3 MacSlim/benchmarks/share.py
```

## Replay nine build updates

Two builds fail. One needs approval. The [Jev skills](https://github.com/fal3/grokbot-jev-skills) demo reports those three events once each and ignores the repeats. Try it offline after cloning, with Python 3.9 or newer and no API key.

```sh
git clone --depth 1 https://github.com/fal3/grokbot-jev-skills.git
python3 grokbot-jev-skills/tools/quiet_replay.py
```

[Compare the rules, Jev and a local model](https://github.com/fal3/grokbot-jev-skills/blob/main/docs/benchmark.md) on the same synthetic updates.

## Ask about a meeting

[Wisply MCP](https://github.com/fal3/wisply-mcp) connects AI apps to Wisply on your Mac. Run `node scripts/try-sample.mjs` in the checkout to search a fictional meeting and get one quote with its title and date. The sample needs no token or personal recordings.

For an editor integration, [quote the last 80 words in Claude Code](https://github.com/fal3/wisply-claude-plugin) or [insert a transcript excerpt in VS Code](https://github.com/fal3/wisply-vscode). [Choose one connector per app](https://www.wisply.ai/docs/mcp/install).

## More projects

- [BlueSkyXMirror](https://github.com/fal3/BlueSkyXMirror) mirrors Bluesky threads to X or a local outbox. Try `npm run demo` after installing dependencies to preview a thread without posting.
- [RevenueCat on Xcode 27](https://github.com/fal3/revenuecat-xcode27-repro) pairs a known compiler error with a fixed build on iOS and macOS.

## Contributions

- **OpenClaw** · [Dynamic Bedrock model discovery](https://github.com/openclaw/openclaw/pull/1543) and [the macOS directory rename](https://github.com/openclaw/openclaw/pull/2844)
- **VibeTunnel** · [Fixed the Mac app’s Test Notification button](https://github.com/amantus-ai/vibetunnel/pull/483)
- **MobileBuildMCP** · [Corrected the JSON configuration examples](https://github.com/getsentry/MobileBuildMCP/pull/49)
- **XCFolder** · [Fixed validation for paths with spaces](https://github.com/ZhgChgLi/XCFolder/pull/6)

## About me

I’m an iOS engineer in Boston. At Rocket Mortgage I work on platform tooling, CI/CD, release engineering and developer experience. I previously worked at Priceline and The RealReal.

[X / @itsfallah](https://x.com/itsfallah)

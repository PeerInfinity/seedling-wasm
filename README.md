# seedling-wasm

[Seedling](https://github.com/ConnorUllmann/Seedling) recompiled to WebAssembly with
[SWFRecomp](https://github.com/PeerInfinity/SWFRecomp-CC). Each BUILD directory is a
self-contained game page — load `<build>/game.html` and nothing else is needed.
[Archipelago-CC](https://github.com/PeerInfinity/Archipelago-CC) consumes this repository
as a git submodule at `frontend/modules/flashPanel/wasm/`.

## Play

▶ **[PLAY SEEDLING — the original game](https://peerinfinity.github.io/seedling-wasm/seedling_original/game.html)**

That build is the game as published, recompiled from the pre-fork ActionScript: no bridge,
no bot, no Archipelago. Open it, press ▶ Start, and play with the arrow keys. The others
carry the fork's bot and Archipelago code and are here to be driven, not played — they are
listed because a build nobody can open is a build nobody can check.

<!-- GENERATED:seedling-wasm-builds BEGIN — by scripts/procgen/seedling-wasm-readme.mjs; do not edit; regenerate -->

| build | what it is | play | role | AS3 source | SWFRecomp-CC |
|---|---|---|---|---|---|
| `seedling_original` | the ORIGINAL game — no bridge, no bot, no Archipelago | [▶ play](https://peerinfinity.github.io/seedling-wasm/seedling_original/game.html) | `demo` | [`main@826ba77`](https://github.com/PeerInfinity/Seedling/commit/826ba77d67a4e6cc826204faa8948ecfaa1c00fa) | [`8e6ef0c`](https://github.com/PeerInfinity/SWFRecomp-CC/commit/8e6ef0c354e96553813ed28cb56ceae85e3e1fe0) |
| `seedling_bot_ap_p4h` | the current bot build — p4g plus deterministic boss draws (L57/L112), AP chests that are Solid and open from below, tape v13 secondaries, botActivators and the checkpoint readout, on the runtime with the SharedObject host hook (`sosave`) | [▶ play](https://peerinfinity.github.io/seedling-wasm/seedling_bot_ap_p4h/game.html) | `default` | [`p4h-as3@169247c`](https://github.com/PeerInfinity/Seedling/commit/169247c4c4ca0d1958b95c6ebe2d5f43f7ca9692) | [`746c394`](https://github.com/PeerInfinity/SWFRecomp-CC/commit/746c394898ffceb55caf9f970515677ae891c798) |
| `seedling_bot_ap_p4d` | the CONTROL — the bot build WITHOUT `hold`, `tag`, `freeze` and `sincebegin` | [▶ play](https://peerinfinity.github.io/seedling-wasm/seedling_bot_ap_p4d/game.html) | `control` | [`ap-m1@a0ec864`](https://github.com/PeerInfinity/Seedling/commit/a0ec86421faa6c2d340135124104c09c473df280) | [`344c85a`](https://github.com/PeerInfinity/SWFRecomp-CC/commit/344c85a166c327c48b0361a5ef7e68983e4f48aa) |
| `seedling_bot_ap_p4g` | the PREVIOUS default bot build (the default from the wasm rebuild R2 until the p4h default move) — p4f plus the R4 boss REPORTS (all seven bosses report locations; the Witch's dark sword and the Bob Boss's Fire are locations the host grants; the Totem of Lacste waits for all five totem parts), on the frame-leak-fixed runtime with the AudioWorklet output; now the control WITHOUT the six p4h words | [▶ play](https://peerinfinity.github.io/seedling-wasm/seedling_bot_ap_p4g/game.html) | `control` | [`r4-boss-report@ccdf189`](https://github.com/PeerInfinity/Seedling/commit/ccdf189776471fa57be8c0568c6e881a2d5acc18) | [`344c85a`](https://github.com/PeerInfinity/SWFRecomp-CC/commit/344c85a166c327c48b0361a5ef7e68983e4f48aa) |

- `demo` — here to be PLAYED, by a person, at a URL — no instrument drives it
- `default` — what the app and the instruments load — `WASM_PAGE` and the `SEEDLING_PAGE` defaults name it
- `candidate` — the NEXT default, pinned beside it — every capability the default has and more; driven by explicit selection (`SEEDLING_PAGE=<name>`, `?wasm=<name>`)
- `control` — the NEGATIVE arm, pinned beside the default — it LACKS capabilities the default declares, so a gate can show what they remove; driven by name only where `check-seedling-wasm-pins.mjs` row (j) declares it, otherwise by override

<!-- GENERATED:seedling-wasm-builds END -->

⚠ **Every page here needs WebGPU and a real user gesture.** The ▶ Start button inside the
frame has to be clicked by a person (or by a browser automation tool, whose click is a real
input event) — the renderer and the audio context consume the activation, and a host page
deliberately refuses to press it. There is no `SharedArrayBuffer` and no pthread use
(measured: 0 occurrences in the glue), so a host does **not** need COOP/COEP headers — plain
GitHub Pages serves these. Headless, they come up on `--enable-unsafe-webgpu
--ignore-gpu-blocklist --enable-unsafe-swiftshader --use-angle=swiftshader`, at
software-rendering speed.

## How Archipelago-CC uses them

That repository loads the `default` build above over a `__swfBridge` host surface from a
same-origin iframe — as [a committed tape replaying beside the JS
engine](https://peerinfinity.github.io/Archipelago-CC/modules/seedlingDemo/watch.html?tape=frontend/modules/seedlingDemo/fixtures/tapes/pit-fall-chain-85.json&side=wasm),
as [a room generated in the page and mounted as a one-room level
set](https://peerinfinity.github.io/Archipelago-CC/modules/seedlingDemo/watch.html?source=generate&seed=1&biome=pre-sword&count=4&tries=8&k=3&anchortries=1&run=1),
and as [the Archipelago app's own flash
panel](https://peerinfinity.github.io/Archipelago-CC/index.html?mode=flash&game=seedling&seed=1&focusPanel=flashPanel)
— press ▶ Start inside the frame in each. The [procgen demo
catalogue](https://peerinfinity.github.io/Archipelago-CC/modules/procgenDocs/demos.html) links
more of them; those run the JS engine instead, so they cost no 33 MB download.

## Adding a build

1. Copy in the four files `builds.json` lists — `game.html`, `swf_bridge_avm2.js`, and the
   `.js` / `.wasm` that `game.html` itself names. ⛔ Not `test.swf`, `test_info.json`,
   `.demo_type` or `index.html`: nothing loads them.
2. Add `!/<name>/` to `.gitignore`, which is a whitelist.
3. Add the `builds.json` entry — `js`, `wasm`, the md5s, `bytes`, `capabilities`, `builtFrom`,
   `namedBy`, and the three fields the table above renders (`summary`, `role`, `source`).
4. Commit and push here; then, in Archipelago-CC, regenerate this README's table with
   `node scripts/procgen/seedling-wasm-readme.mjs --write` and bump the submodule pointer in
   its own commit.

**[`docs/pin-policy.md`](docs/pin-policy.md)** is the law — which builds may live here, the
four ways it is enforced, the four spellings a reference can take, and how to retire a build.
**[`docs/history.md`](docs/history.md)** is why this is a repository at all, what was retired
and on what measurement, and the history-size policy.

## Licence

**The Unlicense** — public domain. Upstream
[ConnorUllmann/Seedling](https://github.com/ConnorUllmann/Seedling) and the
[PeerInfinity/Seedling](https://github.com/PeerInfinity/Seedling) fork are both Unlicense,
which grants the right to distribute the work "either in source code form or **as a compiled
binary** … for any purpose". These builds are compiled binaries of that source, so
redistributing them here is clean. See `LICENSE`.

The Unlicense covers the game. Each `.wasm` here also contains the runtime it was recompiled
onto: SWFModernRuntime, **MIT**, including code ported from
[Ruffle](https://github.com/ruffle-rs/ruffle) (used under MIT), and third-party pieces under
their own licences (zlib, libtess2, o1heap, stb, QuickJS libregexp, LZMA SDK, and others).
Their terms and licence texts are in SWFRecomp-CC on `master`:
[`LICENSE`](https://github.com/PeerInfinity/SWFRecomp-CC/blob/master/LICENSE),
[`THIRD_PARTY_NOTICES.md`](https://github.com/PeerInfinity/SWFRecomp-CC/blob/master/THIRD_PARTY_NOTICES.md)
and
[`SWFModernRuntime/third_party/ruffle/`](https://github.com/PeerInfinity/SWFRecomp-CC/tree/master/SWFModernRuntime/third_party/ruffle).

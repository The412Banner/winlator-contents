# winlator-contents — Progress Log

**Repo:** https://github.com/The412Banner/winlator-contents
**Local path:** `/data/data/com.termux/files/home/winlator-contents`
**Rules:** No pull requests ever. `contents.json` is **isolated** — only manual edits, no automation. Log every change. Push commits as needed.

---

## Session — 2027-01-01

### [steamlite] — SteamLite v17 (agent p15)
- Why: user (7:11 AM EST): "1 yes" to publishing the new helper. Counter-Strike: Global Offensive (app 4465480) broke down with v15 at every start; controllers never got a layout; a DirectX installer stopped starts with an error box.
- Only steam.exe (Bannerlator `34f72318`, branch fix/steamlite-directx, CI 53099547804, MD5 b0b779cd), SOURCE.txt and steamlite.version differ from v15; Valve files compared in the workflow run 53136776969. Version 16 = the variant with Steam's browser (steamlite-browser.json).
- Tested on the Odin 3 Portal in DirectGames: protected start, VAC servers, sticks + buttons, match by the user. NOT tested in Bannerlator.
- Backup: `refs/backup/20270101/main-before-steamlite-v17`; package v15 = Odin Download/steamlite-v15-published-backup.tzst (MD5 4823B7F9).

## Session — 2026-12-31

### [catalog] — Box64EC 0.4.6 (first Box64EC row, 247 -> 248)
- Why: user (2026-12-31 6:21 AM EST): "yes" to a stable Box64EC after a quick game test.
- File: Nightlies release `box64-0.4.6` Box64EC-0.4.6.wcp (sha256 f7d62be1…), publish run 52957369709. App versions that do not know the type skip the row.
- Tested on the Odin 3 Portal (Bannerlator 3.5.0-pre2, DroidDeck-Proton 11.0-19.1 arm64ec): AIO vk/dx11/dx12/dx9 64-bit, Balatro to its menu, Mewgenics starts; WOWBox64-0.4.6 with the 32-bit AIO dx11. Installed by hand, not through the app's list.
- Backup: `refs/backup/20261231/main-before-box64ec-0.4.6`.

### [catalog] — Box64 0.4.6 stable (6 rows, 241 -> 247)
- Why: user (Odin 3 Portal, 2026-12-31 6:04 AM EST): publish 0.4.6 "same way as all stable releases".
- Rows: Box64-0.4.6, -Bionic, -Hybrid-Native, -Hybrid-Bionic, WOWBox64-0.4.6, WOWBox64-0.4.6-Hybrid; same shape as the 0.4.4 rows. Files: Nightlies releases Box64 / Box64-Bionic / Box64-Hybrid / Wowbox64 (also all six in `box64-0.4.6`), publish run 52953896303.
- All 6 URLs downloaded, contents == the nightly-20261231-032305 binaries. NOT device-tested.
- Backup: `refs/backup/20261231/main-before-box64-0.4.6`.

## Session — 2026-12-26 (SteamLite v15)

### [steamlite] — SteamLite v15 published (asset replaced, catalog 15, agent-src p13)
- Why: user (Odin 3 Portal, 2026-12-26 1:11 AM EST): "1 yes" to publishing it, "update the release for steamlite itself and asset file as usual". For DirectGames' "Start offline".
- What: `steamlite.tzst` (19,912,859 bytes, MD5 4823B7F90BBF6E0CB7A1832CBBA01D1E) = the v14 package with agent p13 (steam.exe d092b5b1, Bannerlator 638482ee on feat/steamlite-offline, CI run 51903216544) + steamlite.version 15 / SOURCE.txt; Valve files unchanged. Put together on GitHub (tmp/steamlite-v15, run 51907759083).
- No gap for users: first the package under its own name steamlite-v15.tzst with the catalog pointing at it, then the usual steamlite.tzst replaced, then the catalog back to the usual address.
- Proof level (Odin 3 Portal, DirectGames): Left 4 Dead 2 online, offline, and offline without any internet. Bannerlator with v15 not tried; without WN_STEAM_OFFLINE the agent works as p12.
- Backups: v14 asset /sdcard/Download/steamlite-v14-published-backup.tzst (MD5 BDAF37A1…) on the Odin; ref refs/backup/20261226/main-before-steamlite-v15.

## Session — 2026-12-23

### [catalog] — FEXCore-2612.1-PPA + FEXCore-2612.1-PPA-unix (7183fe70)
- Added once Launchpad published fex-emu-wine 2612.1-1~j (user request 2026-12-23: build our pair, release, then the PPA set when Launchpad has it). Two rows after FEXCore-2612.1-unix, same shape; both URLs answered.
- Backup: `refs/backup/20261223/main-before-fexcore-2612.1-ppa`. Proof level: files published and hash-checked; NOT device-tested.

### [catalog] — FEXCore-2612.1 + FEXCore-2612.1-unix (2026-12-23 9:35 AM EST)
- Why: user (Odin 3 Portal, 9:26 AM EST): build and publish FEX 2612.1 for Bannerlator like 2612.
- Two rows after FEXCore-2612-PPA-unix, same shape. Files: Nightlies releases FEXCore-2612.1 + FexCore, built from tag FEX-2612.1 (89de3589), Actions run 51356009444; hashes checked after upload.
- Backup: `refs/backup/20261223/main-before-fexcore-2612.1`. NOT device-tested.

## 2026-12-16 — DroidDeck-Proton 11.0-19.1 arm64ec replaces 11.0-14.1 arm64ec (v20)
- `contents.json` (fff23dba): the DroidDeck-Proton arm64ec row now names `DroidDeck-Proton-11.0-19.1-arm64ec (v20)`, verCode 20, versionName `11.0-19.1-arm64ec`, URL `bionic-layers-20261212-v20/DroidDeck-proton-11.0-19.1-arm64ec.wcp` (sha256 114edd6b…). x86_64 row unchanged (11.0-14.1). Backup ref `refs/backup/20261216/main-before-ddp-191` = f2637d77.
- File attached to release `bionic-layers-20261212-v20` (same bytes as proton-wine `build-bionic-layers-20261212-v20`); 11.0-14.1 files kept. Notes got an "Update 2026-12-16" line.

## Session — 2026-12-15 (SteamLite v14)

### [steamlite] — SteamLite v14 published (asset replaced, catalog 14, agent-src p12)
- Why: user (Odin 3 Portal, 2026-12-15): "publish it like we did 13" (after the in-game Friends work on Bannerlator feat/steam-native).
- What: release `steamlite-v1` asset `steamlite.tzst` replaced with the v14 package (19,915,229 bytes, MD5 BDAF37A10A0C44E9BF4B7C110660DE08, sha256 2aef052e…) = the v13 package with agent p12 (steam.exe b7ab9102, Bannerlator 834c50f3 on feat/steam-native, merged into main 51f475fc, CI run 49429112405) + steamlite.version 14 / SOURCE.txt p12; Valve files unchanged (build 11157027). Title "SteamLite (Real Steam / VAC) — v14"; description: v14 changelog, v13 moved under Previous versions.
- `steamlite.json`: version 13 -> 14, file_size + file_checksum, v14 note. `steamlite/agent-src/`: agent_channel.h + agent_friends.h = 834c50f3, README p12.
- Proof level: agent device-tested on the Odin (Brawlhalla sign-in, LaunchApp, friends relay at launch); the in-game turn-on not yet tried on a device; in-app update v13 -> v14 not observed yet.
- Backups: v13 asset /sdcard/Download/steamlite-v13-published-backup.tzst (MD5 D3164821…) on the Odin; ref refs/backup/20261215/main-before-steamlite-v14.

## Session — 2026-12-12 (v20 layers)

### [catalog] — Bionic layers v20 (10 rows v19 -> v20: 960712c)
- Why: user (Odin 3 Portal, ~20:20 EST): "just build and release them like usual, add to bannerlator catalog" (device tests skipped by the user).
- Release `bionic-layers-20261212-v20` (not Latest, tag -> 7b709804): 10 delivery copies of proton-wine `build-bionic-layers-20261212-v20`, copied by tmp/mirror-v20 run 49050932582; all 10 sha256 == the proton-wine assets (GitHub digests compared).
- `contents.json`: the 10 v19 rows now point at the v20 release, verName "(v20)", verCode 20; same shape (11.0-3 rows still without versionName). 237 rows. All 10 URLs answer (206 range). raw main shows 10 v20 rows.
- Proof level: CI-built; only the DroidDeck-Proton 11.0-14.1 arm64ec code was device-tested (Pocket FIT, 2026-12-07). In-app update v19 -> v20 not tested.
- Backup: refs/backup/20261212/main-before-bionic-v20 = 7b70980. v19 release kept.

---

## Session — 2026-12-12

### [steamlite] — SteamLite v13 published (asset replaced, catalog 13, agent-src p11: 4860d3a)
- Why: user (Odin 3 Portal): "set the new client live, for all users to get via in app update; replace the release files and update its description".
- What: release `steamlite-v1` asset `steamlite.tzst` replaced with the v13 package (19,913,142 bytes, MD5 D3164821B200DC849BC73D13CD060972, sha256 c994e6e8…): Valve client build 11157027 (steamclient64 d69442fb, linked 2026-10-21) + matching steam.signatures / steamservice / SDL3, agent p11 (steam.exe fc150ea2, Bannerlator d449fb6d on feat/steamlite-v13, CI run 49038464078). Title "SteamLite (Real Steam / VAC) — v13"; description: v13 changelog, v12 moved under Previous versions, status adds Jedi Survivor, stale v8 asset line fixed.
- `steamlite.json`: version 12 -> 13, file_size + file_checksum, v13 note. `steamlite/agent-src/`: main.cpp + steam_input.h = d449fb6d, README p11.
- Device-proven before publishing (Odin, Bannerlator e637c8f0): Jedi Survivor via EA Desktop, CS 1.6 online, CS:Source secure launch. Steam Input + achievements not re-tested.
- Verified after: live asset re-download MD5 == package; raw + contents API steamlite.json version 13.
- Backups: v12 asset /sdcard/Download/steamlite-v12-published-backup.tzst (MD5 24FC341F…) on the Odin; ref refs/backup/20261212/main-before-steamlite-v13 = 6ca5dda.

---

## Session — 2026-12-08

### [catalog] — DXVK 3.2.1 stable + 3.2.1-a6xx GPLAsync (6 rows: 861b324, 7e9bd92)
- Why: upstream DXVK v3.2.1 released 2026-12-08 (tag commit 83247ae0); user: make new stables like 3.2, plus the a6xx set, all in ONE Nightlies release `dxvk-3.2.1`.
- Rows: dxvk-3.2.1 (Dxvk), dxvk-arm64ec-3.2.1 (Dxvk-arm64ec), dxvk-gplasync-3.2.1-1 (Dxvk-gplasync), dxvk-gplasync-arm64ec-3.2.1-1 (Dxvk-gplasync-arm64ec), each after its 3.2 / 3.2-a6xx row; dxvk-gplasync-3.2.1-a6xx-1 + dxvk-gplasync-arm64ec-3.2.1-a6xx-1 point at release `dxvk-3.2.1`. All 6 URLs answer 200. 231 -> 237 rows. No BinSem (patch does not apply to 3.2.x).
- Backup: `refs/backup/20261208/main-before-dxvk-3.2.1`. Proof level: files published and hash-checked (plain DLLs byte-identical to upstream); NOT device-tested.

## Session — 2026-12-04

### [catalog] — FEXCore-2612-PPA + FEXCore-2612-PPA-unix (c37a20d7)
- Added once Launchpad published fex-emu-wine 2612-1~j (user request 2026-12-04: build our pair, release, then the PPA set when Launchpad has it). Two rows after FEXCore-2612-unix, same shape; both URLs answered.
- Backup: `refs/backup/20261205/main-before-fexcore-2612-ppa`. Proof level: files published and hash-checked; NOT device-tested.

### [catalog] — FEXCore-2612 + FEXCore-2612-unix (8b8718b9)
- Why: upstream FEX-2612 released 2026-12-04 (tag commit 76adaa0f); user (2026-12-04): build our pair, make a release, then the PPA set when Launchpad has it.
- Files: Nightlies release `FEXCore-2612` + archive `FexCore` (built by Nightlies run 47450483574 from the FEX-2612 tag, repacked in the 2611.1 format). Two rows after FEXCore-2611.1-gn8-unix, same shape; both URLs answer 200. 227 -> 229 rows.
- PPA rows (FEXCore-2612-PPA, -PPA-unix) follow when Launchpad publishes fex-emu-wine 2612-1.
- Backup: `refs/backup/20261205/main-before-fexcore-2612`. Proof level: files published and hash-checked; NOT device-tested.

## Session — 2026-11-29

### [catalog + release] — bionic layers v19 replace v18 (10 rows)
- Why: user (2026-11-29, Elite session): "make a v19 release like v18 style and layout", as Latest.
- Release `bionic-layers-20261129-v19` (delivery copy, not Latest): the 10 files of proton-wine `build-bionic-layers-20261129-v19` (Latest, tag -> 15543bb7), copied by tmp/mirror-v19 run 46295009028; sha256 == the proton-wine release (table there).
- Rows 178-182 and 190-194: v18 -> v19 (verName `... (v19)`, verCode 19, URLs -> bionic-layers-20261129-v19); versionName unchanged (11.0-3 rows still without one). 225 rows (unchanged count). URLs return 200.
- Source: proton-wine parents at the versionCode 19 commits (14.1 d3710d85, GE 11-14 fa630b7a, 11.0-3 381d38d2, 11.0-2 15543bb7, 10.0 d2a58d78, 10.34-GE bbdf3060), CI green. v19 code device-tested on a Pocket FIT Elite before the version bump (all 10 files); the in-app update v18 -> v19 not tested. Backup `refs/backup/20261129/main-before-bionic-v19`.

## Session — 2026-11-27

### [catalog] — DXVK 3.2-a6xx GPLAsync rows (branch catalog/dxvk-3.2-a6xx-gplasync)
- Why: user (2026-11-27) asked for the 3.1-a6xx GPLAsync build again on DXVK 3.2, and for it in the app list.
- Rows added (type DXVK, verCode 0), each after its 3.2 GPLAsync neighbour: `dxvk-gplasync-3.2-a6xx-1`, `dxvk-gplasync-arm64ec-3.2-a6xx-1`. 223 -> 225 rows. Both URLs return 200. No BinSem rows (the patch does not apply to 3.2).
- Source: Nightlies release `dxvk-3.2-a6xx-gplasync` (tag -> abed937a), build run 46024966369 (DXVK 1011dd97 = v3.2 + StevenMX a6xx change + Ph42oN GPLAsync). sha256 854a724e…a5dc (std), cc187912…cdd3 (arm64ec). Backup `refs/backup/20261127/main-before-dxvk-3.2-a6xx`. Not device-tested.

## Session — 2026-11-26

### [catalog + release] — DroidDeck-Proton 11.0-14.1 v18 replaces 11.0-12.8 v18 (main 44ada4d)
- Why: user (2026-11-26): "merge it and build it, v18 and add it to the v18 release to replace the previous droiddeck proton layer".
- Release `bionic-layers-20261124-v18`: added `DroidDeck-proton-11.0-14.1-arm64ec.wcp` (117999687 B, sha256 bf941761…4ff6) and `DroidDeck-proton-11.0-14.1-x86_64.wcp` (64819221 B, 910bde77…e65e), removed the two 11.0-12.8 files (copies on both SD cards). Same change on proton-wine `build-bionic-layers-20261124-v18`. Notes updated on both; tags unchanged.
- Rows 190/191: verName `DroidDeck-Proton-11.0-14.1-{arch} (v18)`, verCode 18, versionName `11.0-14.1-{arch}`; 223 rows (unchanged count). URLs return 200, sha OK.
- Source: proton-wine `proton_11.14.1-DroidDeck` 1a5735e7 (CI 45926928349 = the device-tested bytes; parent run 45933448325 green). Backup `refs/backup/20261126/main-before-dd1141-v18`. arm64ec device-tested on a Pocket FIT Elite (DiRT Showdown, Counter-Strike, FlatOut; in-app update/revert with the first 14.1 build); x86_64 not device-tested.

### [catalog] — DXVK-Sarek 1.14.1 row (branch catalog/sarek-1.14.1)
- Why: user (2026-11-26) asked for Sarek 1.14.1 too. Upstream 1.14.1 = 1.14.0 + our D3D10 fix (pythonlover02/DXVK-Sarek#83), so one stock file, no d3d10fix variant.
- Row added before `dxvk-sarek-v1.14.0-d3d10fix` (newest first): `dxvk-sarek-v1.14.1` (type DXVK, verCode 0, DXVK-SAREK release). 222 -> 223 rows. URL returns 200.
- Source: Nightlies build/sarek-1.14.1 run 45899315630 (sha256 37dd45fb…2965, 11 DLLs identical to upstream's tarball). Backup `refs/backup/20261126/main-before-sarek-1.14.1`. Not device-tested.

### [catalog] — DXVK 3.2 stable rows (branch catalog/dxvk-3.2)
- Why: user (2026-11-26) asked for DXVK 3.2 stable builds like the previous stables; 3.1.1 had 6 rows here. 3.2 has 4 (no BinSem: the patch does not apply to 3.2, user decision).
- Rows added (type DXVK, verCode 0), each after its 3.1.1 / 3.1-a6xx neighbour: `dxvk-3.2` (Dxvk), `dxvk-arm64ec-3.2` (Dxvk-arm64ec), `dxvk-gplasync-3.2-1` (Dxvk-gplasync), `dxvk-gplasync-arm64ec-3.2-1` (Dxvk-gplasync-arm64ec). 218 -> 222 rows. All 4 URLs return 200.
- Source: Nightlies dxvk-stable-publish.yml run 45871131762 (combined release dxvk-3.2). Backup `refs/backup/20261126/main-before-dxvk-3.2`. Not device-tested.

## Session — 2026-11-23

### [input-controls] — Community control profiles release (`input-controls`) + builder (branch feat/input-controls-catalog)
- Why: user (2026-11-23): Bannerlator's Community profiles list should show Bruno's original Winlator layouts AND the layouts shared in
  the Discord channel #bannerlator-osc-sharing (credited by Discord display name), in one list with Original / Discord shared sections,
  with preview + download like the current list; host them on winlator-contents as a release with a JSON the app reads.
- Release `input-controls` ("Community control profiles", target main a8ce4d61, not Latest, not prerelease; Latest stays
  rutabaga-drivers-v1): 73 assets = index.json + LICENSE-LGPL-2.1.txt + 53 `original__*.icp` (brunodev85/winlator input_controls,
  LGPL-2.1, order from its index.txt) + 18 `discord__*.icpx` (channel pulled read-only via BannerBot 2026-11-23: devaspe 1,
  Babizi Games/HG99 2, Sr.Ed_137 12, UNHolyBlunts 3; all bannerlator.icpx v1, on-screen, custom icons embedded). Checked: 73/73 names,
  sizes and GitHub sha256 digests == local; public download of discord__Skyrim.icpx and index.json OK.
- index.json schemaVersion 1: sections original (49 on-screen + 4 both) and discord (18 on-screen); items title, author, file, type,
  size, sha256 (+ date, note, link for Discord).
- Builder `tools/input_controls_index.py --src --out`; how to update in `input-controls/README.md`. Source folder kept outside the repo.
- Next: Bannerlator reads index.json (Original / Discord shared tabs, author, preview, download). Merge this branch on the user's go.

## Session — 2026-11-15

### [catalog] — DXVK 3.1-a6xx GPLAsync (4 rows)
- Why: user asked (2026-11-15) to rebuild StevenMXZ's `dxvk-3.1-a6xx.wcp` as GPLAsync on Nightlies and then "add it to bannerlator contents". Built from DXVK master d30be2ba + StevenMX's a6xx change (8/16-bit storage buffer access optional) + Ph42oN GPLAsync; Nightlies run 43755609983, release `dxvk-3.1-a6xx-gplasync`.
- Added `dxvk-gplasync-3.1-a6xx-1`, `dxvk-gplasync-arm64ec-3.1-a6xx-1`, `dxvk-binsem-gplasync-3.1-a6xx-1`, `dxvk-binsem-gplasync-arm64ec-3.1-a6xx-1`, each after its group's 3.1.1 row (212 → 216 rows; existing rows unchanged, script-checked). All four URLs answer 200; downloaded sha256 == release digests (e04ac3b7…, 24abc960…, 4a923131…, c3b36308…).
- Backup: `refs/backup/20261115/main-before-dxvk-3.1-a6xx-gplasync` = f9ffed27. Proof level: files published and hash-checked; NOT device-tested.

## Session — 2026-11-12

### [catalog] — FEXCore-2611.1-PPA + FEXCore-2611.1-PPA-unix (87438d81)
- Added once Launchpad published fex-emu-wine 2611.1~3-2~j (user request 2026-11-11: stable copies and PPA like 2611). Two rows after FEXCore-2611.1-unix, same shape; both URLs answered.
- Backup: `refs/backup/20261112/main-before-fexcore-2611.1-ppa`. Proof level: files published and hash-checked; NOT device-tested.

## Session — 2026-11-11

### [catalog] — FEXCore 2611.1 (stable, own build)
- Why: upstream FEX-2611.1 released 2026-11-11 (bug-fix update to 2611); the user asked for the same stable set as 2611.
- Added rows `FEXCore-2611.1` and `FEXCore-2611.1-unix` after the `FEXCore-2611-PPA-unix` row (206 → 208 rows). URLs point at the Nightlies `FexCore` archive release; both answer.
- Files: `FEXCore-2611.1.wcp` sha256 60ef9fef…a8b4, `FEXCore-2611.1-unix.wcp` sha256 caca997e…770c (Nightlies build run 43088769775, FEX tag commit 4f9c1f1e).
- Backup: `refs/backup/20261111/main-before-fexcore-2611.1` = b92ab77c.
- Open: `FEXCore-2611.1-PPA` + `-PPA-unix` rows once Launchpad publishes fex-emu-wine 2611.1.
- Proof level: files published and hash-checked; NOT device-tested.

## Session — 2026-11-09

### [snapshots] — VC++ 2005 + 2008 recordings (fix/vcredist-snapshots, in progress)
- Why: Discord report (Savaşzencisi01, MK9 on Bannerlator 3.1.9-pre): "Microsoft Visual C++ Runtime Library — R6034". The apps install the hidden `vcredist2005_dll` / `vcredist2008_dll` twins (Bannerlator `DeckComponentsPage.targetOf`, ComponentsSheet, RecommendedComponentsSection, GogRedistInstaller; DroidDeck `WinComponents.installable`), which copy bare msvcr80/msvcr90 into system32/syswow64 with a native override. Those runtimes refuse to load outside WinSxS without a manifest = R6034. Likely cause, not confirmed on his container.
- User request 2026-11-09: "make snapshots for vcredist 2005 and 2008 then replace the current vcredist 2008 and 2005 with the new snapshots"; test by laying the recording into any container and checking files + registry (no game needed).
- dcf1e28 recipes: `vcredist2005` + `vcredist2008` = x86 + x64 installers in one win64 prefix, `host_files` (redistributable); old x86-only recipe kept as `vcredist2008_x86` for dirac's `after`.
- Plan: record into test release `component-snapshots-test` (not the live one) → check summaries (files under windows/winsxs + manifests, registry) → lay into a spare container on the device and check → on the user's go: publish to `component-snapshots-v1`, point `vcredist2005`/`2008` AND their `_dll` twins at the snapshots (the apps pick the twin; no APK change needed, Bannerlator 3.1.6+), fix the 2008 entry's overrides (lists *80, should be *90). Containers that already got the loose copies: Remove + reinstall (offline installer ignores `delete_dlls`). DroidDeck-Components has the same twins: separate decision.
- Run 42620197302 (headSha 644d41a6, success): test release `component-snapshots-test` (new, not latest). All 4 installers exit 0 (2005 x86/x64 9 s each, 2008 4 s each), wine-9.0 win64 prefix, files carried in `<name>.files.tar.xz` (innoextract "1 error" notes expected: not Inno). vcredist2005 = 53 files / 137 registry values: x86 + amd64 Microsoft.VC80.{CRT,MFC,MFCLOC,ATL,OpenMP} 8.0.50727.6195 in windows/winsxs (+ 10 manifests, 5 policies) + msdia80. vcredist2008 = 61 files / 132 values: same set for VC90 9.0.30729.6161 + msdia90, BUT also 4 setup logs users/runner/dd_vcredist*.txt.
- Elite Container-1 (Proton-11.0-11.9-arm64ec-16, read only): Wine's own assemblies x86_ + arm64_ vc80.{crt,atl} 8.0.50727.9672 and vc90.{crt,atl} 9.0.30729.6161 (deadbeef), no policies folder; system32/syswow64 msvcr80/90, atl90, vcomp90, vcomp = Wine stand-ins; no mfc80/mfc90 at all. → 2008 recording lands in the same folders as Wine's stand-ins (same version); 2005 (6195) sits beside Wine's 9672 → which one Wine picks must be checked on device. Catalog overrides: atl/vcomp/msvc[rpm] native,builtin (Wine has stand-ins), MFC none needed.
- a0f14b2c recorder: skip `dd_*.txt` setup logs anywhere; re-record run 42624928613 (same test release, assets replaced).
- Re-record 42624928613 green: 2005 53 files / 137 values, 2008 57 / 132, no users/ paths, archive sha256 match.
- DEVICE (Pocket FIT, Bannerlator pubg = com.tencent.ig 3.1.9-pre2, Container-2 xuser-2, Proton-11.0-11.9-arm64ec-16; user chose "any container" test): backup on SD Download/BL-backups/FIT-Container-2-wine-before-vcredist-snapshots-20261109.tar (sha256 9ba7c866…). Laid in as the app does: 110 files into drive_c (sha256 110/110 OK, uid 10193, mode 771, app_data_file c193 label), registry through Bannerlator's own WineRegistryFile/RegValue (javac harness): 279 values (269 recorded + 10 overrides atl80/msvcm80/msvcp80/msvcr80/vcomp/atl90/msvcm90/msvcp90/msvcr90/vcomp90 native,builtin), 66 new keys.
- Noise seen in every snapshot (also live dotnet35/mdac28/jet40/vcredist6sp6): Class\{4D36E968…}\0000 DriverDateData + binary SymbolicLinkValue (Wine's display adapter key on the runner) → recorder skip candidate.
- DEVICE TEST 08:47-08:56 EST (user ran it in Container-2): SkyrimLauncher.exe (VC90 x86, manifest) → started TESV.exe → Skyrim main menu (screenshot 20261109-085329), no error box; Prototype prototypef.exe (VC80) did not start = its known one-core requirement, no R6034 either; Wine Control Panel → Add/Remove Programs lists "Microsoft Visual C++ 2005 Redistributable 8.0.61001" + "Microsoft Visual C++ 2008 Redistributable 9.0.30729.6161" (screenshot 20261109-085641) = Wine read the written registry. Crash buffer: nothing since 08:47. After Wine's save on exit (reg mtime 08:56:25): 10 overrides, 30 DevDiv\VC keys, both Uninstall keys still there; display-key noise rewritten by Wine itself (own DriverDateData, SymbolicLinkValue as hex(6)) = harmless; system32/syswow64 msvcr90 still Wine stand-ins (no loose copies).
- Not proven: which msvcr80/90 file Wine maps (my /proc maps watcher caught no processes; wine_debug.log at default channels names no loads). Optional: one run with WINEDEBUG=+loaddll on Container-2.
- PROVEN 09:48 EST (user: "add the winedebug for me then ill launch Skyrim again"): Container-2 envVars += WINEDEBUG=+loaddll for one run → wine_debug.log: SkyrimLauncher.exe (pid 029c) `Loaded L"C:\\windows\\winsxs\\x86_microsoft.vc90.crt_1fc8b3b9a1e18e3b_9.0.30729.6161_none_deadbeef\\MSVCR90.dll" ...: native` (+ MSVCP90 native); TESV.exe started (game); only err = winebth driver (unrelated); no R6034; crash buffer empty since 09:46. WINEDEBUG removed again (JSON valid). VC80 (2005) load not exercised (Prototype needs one core).
- Device-tested: VC++ 2008 snapshot (files, registry, real runtime loaded via manifest). VC++ 2005: files + registry only. Live release/catalog untouched; awaiting the user's go.
- LIVE 09:54 EST (user: "go live with bannerlator"): the 6 tested files (snapshot.json, files.tar.xz, summary.md for 2005 + 2008) uploaded to `component-snapshots-v1` (GitHub digests == local sha256, public download re-checked). 8f877b6 catalog: vcredist2005/2008 AND vcredist2005_dll/2008_dll get `snapshot`; the twins lose archive_extract/copy_dll (loose system32 copies) and keep only overrides; 2008 overrides now atl90/msvcm90/msvcp90/msvcr90/vcomp90 (were the *80 names); descriptions updated. Only those 4 entries changed (spliced into the original text; other formatting untouched). Backup `refs/backup/20261109/main-before-vcredist-snapshots` = bd85f93; main fast-forwarded bd85f93 → 8f877b6 (== tested branch). raw.githubusercontent main/components.json checked 09:54: all 4 entries snapshot + right overrides.
- Users who already installed the old VC++ 2005/2008 (loose copies): Remove + install again in Components (Bannerlator reads no `revision`; the offline installer ignores delete_dlls).
- Left for the user's word: test release `component-snapshots-test`; SD backups (FIT Download/BL-backups/FIT-Container-2-*, Elite Download/BL-backups/Container-1-*); DroidDeck-Components same change; recorder skip of the display-adapter key noise (harmless, Wine rewrites it).
- Not device-tested.

## Session — 2026-11-05

### [catalog] — FEXCore-2611-PPA + FEXCore-2611-PPA-unix (122a5910)
- Added by the FEX 2611 PPA job on the Retroid Pocket Duo once Launchpad published fex-emu-wine 2611-1~j (user request 2026-11-05: the PPA pair everywhere FEX 2611 went). Two rows after FEXCore-2611-unix, same shape; both URLs answered.
- Not device-tested.

### [catalog] — FEXCore-2611 + FEXCore-2611-unix (53efc675)
- User request 2026-11-05: "add these fexcore to bannerlator contents.json". Two rows after the FEXCore-2610 group, same shape (`verCode` "0", URL in the Nightlies `FexCore` archive release); both URLs answer 200. 204 → 206 rows (FEXCore 35 → 37).
- Files: Nightlies release `FEXCore-2611` (own build of the FEX-2611 tag 8f92e80d + the `-unix` variant). `FEXCore-2611-PPA` / `-PPA-unix` rows follow once the FEX team's Launchpad build is downloadable (it was still in Launchpad's upload queue).
- Not device-tested.

## Session — 2026-10-30

### [layers] — DroidDeck-Proton 11.0-11.9 added to v16 (1bbd65a8)
- User request 2026-10-30: add the new DroidDeck-Proton 11.0-11.9 layer to v16 (no own release); user chose to also add it to the app list.
- Release `bionic-layers-20261030-v16`: 2 wcp copied on GitHub from proton-wine `build-bionic-layers-20261030-v16` by temp branch `tmp/mirror-v16-dd119` (run 41124748490; sha256 -c OK, no --clobber) → 10 assets; title/notes updated (6 layers). Tag (acc3fe6a) and Latest unchanged.
- contents.json 1bbd65a8 (manual edit): + `DroidDeck-Proton-11.0-11.9-arm64ec (v16)` and `DroidDeck-Proton-11.0-11.9-x86_64 (v16)`, verCode 16, versionName 11.0-11.9-<arch>, after the 11.0-11.1 rows (202 → 204 rows); both URLs answer. Containers on DroidDeck-Proton 11.0-11.1 are offered 11.0-11.9 (one DroidDeck line per arch in the app).
- Proof: arm64ec device-tested (DiRT Showdown, Pocket FIT); x86_64 not device-tested. Details in proton-wine PROGRESS_LOG (proton_11.0-2).
- `tmp/mirror-v16-dd119` deleted on the user's word after backup `refs/backup/20261030/tmp-mirror-v16-dd119` (200a3da1); no `tmp/` branches left.

### [layers] — v16 delivery release + catalog (93c6d0d8)
- Release `bionic-layers-20261030-v16` (target main acc3fe6a, not latest): 8 wcp copied on GitHub from proton-wine `build-bionic-layers-20261030-v16` by a temp workflow on branch `tmp/mirror-v16` (run 41087915491); sha256 == the proton-wine asset digests (all 8).
- contents.json 93c6d0d8: Proton-11.0-2 (arm64ec, x86_64), Proton-10.0-4, GE-Proton-11.0-9 (arm64ec, x86_64), DroidDeck-Proton-11.0-11.1 (arm64ec, x86_64), GE-Proton-10.0-34 → `(v16)`, verCode 16, new release URLs (all 200). Proton-11.0-1 stays v15 (not affected by the rpcrt4 bug).
- Why: v16 = sechost/advapi32 import rpcrt4 directly (service-manager crash on arm64ec; DOOM 2016 GOG, EA app). Details in proton-wine PROGRESS_LOG (proton_11.0-2).
- Open: delete branch `tmp/mirror-v16` on the user's word.

### [components] — Visual C++ DLL copies include MFC (branch `fix/vcredist-files` c982f20e, NOT merged, asset NOT uploaded)
- Why: user's Fold — DOOM (2016) closes at start: `mfc140u.dll (needed by CChromaEditorLibrary.dll) not found`. `vcredist2022_dll` / `vcredist2015_dll` / `vcredist2019_dll` share `vcredist2022_dll__libs.tar.xz` (14.50.35719), which has no mfc140*/mfcm140* DLLs.
- New archive `vcredist2022_dll__libs-14.51.36247.tar.xz` (5,700,372 bytes, sha256 d326f40a…, md5 E6119DD7…): win64 26 + win32 25 DLLs, all 14.51.36247.0, from Microsoft's VC_redist.x64.exe / x86.exe (aka.ms/vc14, sha256 843068991daaa1f7… / f0bab33a302b3cdb…, matching the hash in Microsoft's download URL); cab entry names `<dll>_amd64` / `<dll>_x86`. Same 51-file set as the full installer lays out (checked against a container installed from vcredist2022 14.44.35211: all 51 byte-identical to that installer's files).
- vcredist2022 label 14.42.34430.0 → 14.44.35211.0 (hosted VC_redist.x64.exe FileVersion read 10-30).
- 10-30 14:58Z: asset UPLOADED to `system-libraries-v1` on the user's OK (public download sha256 d326f40a… == local). Next: merge after the app test; Bannerlator `fix/vcredist-files` (checks for mfc140u.dll) must not ship before this.

## Session — 2026-10-29

### [vkd3d] — VKD3D-Proton 3.1 stable (std + arm64ec)

#### What changed
- `contents.json`: two new `VKD3D` rows, same shape as 3.0.1, each placed after its family's `3.0b` row (name order, as in `nightlies_components.json`):
    - `vkd3d-proton-3.1` → Nightlies release `Vkd3d-proton`
    - `vkd3d-proton-arm64ec-3.1` → Nightlies release `VKD3D-PROTON-ARM`
- The files come from Nightlies `vkd3d-stable-repack.yml`: upstream v3.1 (tag commit `4522cc1a`) as built by the All-in-One nightly, stripped, `profile.json` versionName `3.1` / `3.1-arm64ec`, versionCode 0, root-owned tar + zstd like 3.0.1. Total 200 → 202 rows. No existing row changed.
- Not device-tested.

---

## Session — 2026-10-12

### [drivers] — Add the three Rutabaga Turnip drivers

#### What changed
- New release `rutabaga-drivers-v1` on this repo with three AdrenoTools zips. Each zip holds `meta.json` and `libvulkan_freedreno.so`:
    - `Rutabaga-26.10.10.zip`: Mesa 26.3.0-devel git-b00479181d. Built from GameHub's `mesa-witcher3-hdr` branch: Uncharted A6xx/A7xx compat with SSBO emulation, Assassin's Creed IV work, indexed-draw hang workaround.
    - `Rutabaga-26.09.24.zip`: Mesa 26.3.0-devel git-511bc6093f. First Rutabaga build (R33): Uncharted and Onimusha profiles, Wave32 option, mesh-shader opt-out.
    - `Rutabaga-26.08.28.zip`: Mesa 26.3.0-devel git-8c652b6667. Plain upstream Turnip. GameHub's server names the file `turnip-26.2.0-GamesirB2`.
- Source: GameHub `COMPONENT:rutabaga-*` entries (ids 471/477/479). Each `.tzst` matched its catalog md5, and each driver inside the zip matches its `.tzst` byte for byte.
- `contents.json`: three new `Turnip` rows at the end, oldest first, so the newest lists on top. Total 193 → 196. No existing row changed. All URLs return **200**.
- Bannerlator's Official catalog only lists DXVK/D7VK/VKD3D/Box64/WOWBox64/FEXCore/Wine/Proton, so these rows don't show there until the app lists GPU Drivers for that source. Clients that don't know the `Turnip` type skip the rows, because `getTypeByName` returns null.
- Not device-tested.

---

## Session — 2026-09-16

### [proton] — Add GE-Proton 11.0-7 x86_64 and GE-Proton 11.0-7.1 (arm64ec + x86_64), all as (v7)

#### What changed
- `contents.json`: added three `Proton` rows directly after `GE-Proton-11.0-7-arm64ec (v7)`, in the same shape as the other v7 rows:
    - `GE-Proton-11.0-7-x86_64 (v7)`: verCode "7", versionName `11.0-7-x86_64`, → `GE-proton-11.0-7-x86_64.wcp`
    - `GE-Proton-11.0-7.1-arm64ec (v7)`: verCode "1", versionName `11.0-7.1-arm64ec`, → `GE-proton-11.0-7.1-arm64ec.wcp`
    - `GE-Proton-11.0-7.1-x86_64 (v7)`: verCode "1", versionName `11.0-7.1-x86_64`, → `GE-proton-11.0-7.1-x86_64.wcp`
    - The 11.0-7.1 builds are stamped versionCode 1 inside the wcp, so their verCode is "1" to match. They install as `11.0-7.1-<arch>-1`.
- Proton rows 12 → 15; total 178 → 181. No existing row changed.
- Delivery copies attached server-side to this repo's `bionic-layers-20260911-xp` release before the rows went in:
    - x86_64 11.0-7: `publish/v7-xp` commit `52076bb`, run 35089505954.
    - 11.0-7.1 pair: commit `bb58e17`, run 35089624478.
    - Each file was downloaded from the proton-wine Latest release `build-ge-proton-11.0-7-test-20260916` and passed `sha256sum -c`. Checksums: 11.0-7 x86_64 `2bb5c22e…`, 11.0-7.1 arm64ec `acb6dc12…`, 11.0-7.1 x86_64 `0f130ca0…`.
    - The release now has 12 assets; the originals are untouched. Its notes gained 11.0-7 x86_64 and 11.0-7.1 sections. All URLs verified **200**.
- Device-tested by the user: all four GE-Proton 11.0-7 / 11.0-7.1 builds reach the desktop, boot a game and install the Visual C++ All-In-One pack. For x86_64, box64 0.4.5 Hybrid (Bionic) is recommended; 32-bit programs crashed under 0.4.1.

### [proton] — Add GE-Proton 11.0-7 (v7) to the catalog

#### What changed
- `contents.json`: added one `Proton` row directly after `GE-Proton-11.0-6-arm64ec (v7)`, in the same shape as the other v7 rows:
    - verName `GE-Proton-11.0-7-arm64ec (v7)`, verCode "7", versionName `11.0-7-arm64ec`
    - remoteUrl → `bionic-layers-20260911-xp/GE-proton-11.0-7-arm64ec.wcp`
- Proton rows 11 → 12; total 177 → 178. No existing row changed.
- Delivery copy attached to this repo's `bionic-layers-20260911-xp` release first, server-side: branch `publish/v7-xp` commit `c6f8cb3`, run 35082633277. It downloads the file from proton-wine pre-release `build-ge-proton-11.0-7-test-20260916` and passes `sha256sum -c` (`3c4d2c1f1473570b84f186c17fc1fc8cfb47b9d285ba5b004ee981e09f1b008c`, 94,590,448 B). The 8 existing assets are untouched. A short "Added 2026-09-16: GE-Proton 11.0-7" section was added to the release notes. URL verified **200**.
- Layer = our v7 GE-Proton 11.0-6 + GE-Proton11-7 game fixes (Black Desert focus-loss fullscreen, Max Payne CPU detection; AI LIMIT / NASCAR 25 x86_64-only). Built from proton-wine `proton_11.7-GE` `07471201`. Not yet booted on a device.

### [dxvk] — Add DXVK 3.1.1 stable entries (vanilla + gplasync + binsem, std + arm64ec)

#### What changed
- `contents.json` — added 6 new `DXVK` entries, each inserted directly after the same family's `3.1` entry. `verCode` "0" like every other DXVK entry:
    - `dxvk-3.1.1`                           → `Dxvk/dxvk-3.1.1.wcp` (vanilla std)
    - `dxvk-arm64ec-3.1.1`                   → `Dxvk-arm64ec/dxvk-arm64ec-3.1.1.wcp` (vanilla arm64ec)
    - `dxvk-gplasync-3.1.1-1`                → `Dxvk-gplasync/dxvk-gplasync-3.1.1-1.wcp` (gplasync std)
    - `dxvk-gplasync-arm64ec-3.1.1-1`        → `Dxvk-gplasync-arm64ec/dxvk-gplasync-arm64ec-3.1.1-1.wcp` (gplasync arm64ec)
    - `dxvk-binsem-gplasync-3.1.1-1`         → `Dxvk-binsem-gplasync/dxvk-binsem-gplasync-3.1.1-1.wcp` (binsem std)
    - `dxvk-binsem-gplasync-arm64ec-3.1.1-1` → `Dxvk-binsem-gplasync-arm64ec/dxvk-binsem-gplasync-arm64ec-3.1.1-1.wcp` (binsem arm64ec)
- DXVK entries 60 → 66; total 171 → 177. No existing entry changed.
- Binaries were already published on the dedicated Nightlies stable releases (plus the combined `dxvk-3.1.1` release), built from the upstream `v3.1.1` tag (`b1a1c99ab52b`), not master. The vanilla pair is upstream's own release. All 6 URLs verified **200** before this commit.

---

## Session — 2026-08-29

### [dxvk] — Add DXVK 3.1 stable entries (vanilla + gplasync, std + arm64ec)

#### What changed
- `contents.json` — added 4 new `DXVK` entries, one per catalog family, each inserted directly after
  that family's `3.0.2` entry. `verCode` "0" like every other DXVK entry:
    - `dxvk-3.1`                     → `Dxvk/dxvk-3.1.wcp` (vanilla std)
    - `dxvk-arm64ec-3.1`            → `Dxvk-arm64ec/dxvk-arm64ec-3.1.wcp` (vanilla arm64ec)
    - `dxvk-gplasync-3.1-1`         → `Dxvk-gplasync/dxvk-gplasync-3.1-1.wcp` (gplasync std)
    - `dxvk-gplasync-arm64ec-3.1-1` → `Dxvk-gplasync-arm64ec/dxvk-gplasync-arm64ec-3.1-1.wcp` (gplasync arm64ec)
- DXVK entries 54 → 58; total 167 → 171.
- **binsem-gplasync 3.1 NOT added** — the Bannerlator catalog has never carried binsem entries (only vanilla + gplasync).
- ⚠️ **Binaries not yet on the dedicated Nightlies stable releases** — these 4 URLs 404 until the matching
  `.wcp` files are uploaded to the `Dxvk` / `Dxvk-arm64ec` / `Dxvk-gplasync` / `Dxvk-gplasync-arm64ec` release tags
  with the EXACT filenames above. (Source files staged in device Downloads as `DXVK-v3.1*.wcp`.)

### [dxvk] — Add DXVK 3.1 binsem-gplasync entries (std + arm64ec) — supersedes the "binsem NOT added" note above

#### What changed
- Reversed the earlier decision (user request) — the catalog now DOES carry binsem. Added 2 `DXVK` entries after the last DXVK entry:
    - `dxvk-binsem-gplasync-3.1-1`         → `Dxvk-binsem-gplasync/dxvk-binsem-gplasync-3.1-1.wcp`
    - `dxvk-binsem-gplasync-arm64ec-3.1-1` → `Dxvk-binsem-gplasync-arm64ec/dxvk-binsem-gplasync-arm64ec-3.1-1.wcp`
- DXVK entries 58 → 60; total 171 → 173.
- Binaries uploaded to the two dedicated stable releases from the device Downloads copies (sha256-verified) and renamed in place
  (`gh` `#rename` was a no-op in this build, so used `gh api -X PATCH .../releases/assets/{id} -f name=...`, same as the vanilla-std fix).
  Both URLs verified **200** (std 7,797,976 B / arm64ec 6,318,986 B). Full DXVK 3.1 stable set (vanilla + gplasync + binsem, std + arm64ec) now live.

---

## Session — 2026-08-17

### [proton] — Consolidate all arm64ec bionic Proton entries onto `build-bionic-layers-20260817-arihany` and add GE-Proton 10.0-34

#### What changed
- `contents.json` — all six existing arm64ec bionic Proton entries repointed from their per-tag DirectAudio releases
  (`build-p11-20260815`, `build-p10-20260815`, `build-ge11.3-20260816-da131`, `build-ge11.5-20260811`) to the new
  consolidated release `build-bionic-layers-20260817-arihany`, and `verCode`s bumped to match the release profile stamps
  so clients re-pull:
    - `proton-11.0-1-arm64ec-unixlibs-sdk{28,35}`  vc 3 → **4**
    - `proton-10.0-4-arm64ec-unixlibs-sdk{28,35}`  vc 4 → **5**
    - `ge-proton-11.0-3-arm64ec-sdk{28,35}`        vc 7 → **8**  (also drops the `-DA.wcp` asset-name suffix — the consolidated release uses the plain name)
    - `ge-proton-11.0-5-arm64ec-sdk{28,35}`        vc 1 → **6**
- Added two brand-new entries for the new **GE-Proton 10.0-34** Wine-10 layer (Valve Proton 10.0-4 base + GE-Proton10-34
  game-fix tier + our extras — battlenet / maplestory×2 / WM_ACTIVATEAPP), vc 1:
    - `ge-proton-10.0-34-arm64ec-sdk28`  → `GE-proton-10.0-34-arm64ec-sdk28.wcp`
    - `ge-proton-10.0-34-arm64ec-sdk35`  → `GE-proton-10.0-34-arm64ec-sdk35.wcp`
- Context: today's `build-bionic-layers-20260817-arihany` is one consolidated release carrying all five bionic
  arm64ec layers with the three arihany Android compat fixes (SD-card `noexec`/`force_anon` boot fix, File Explorer
  drive-root → drive-root copy, `C.UTF-8` locale default) + DirectAudio v1.3.1 (Wine-11 layers vendored, Wine-10 layers
  use the Wine-10 ABI port `directaudio@4241123a`). Each layer's vc = the release's profile stamp so this installs as a
  distinct new layer alongside anything users already had installed. The three legacy Nightlies rows
  (`proton-9.0-arm64ec`, `proton-9.0-x86_64`, `proton-10.0-arm64ec`) are intentionally untouched.

---

## Session — 2026-08-15

### [proton] — Repoint the two Proton 10.0-4 "unixlibs" options to the DirectAudio `build-p10-20260815` release

#### What changed
- `contents.json` — both `proton-10.0-4-arm64ec-unixlibs-sdk28` and `-sdk35` entries repointed from the old
  `build-arm64ec-refresh-20260722` assets to the DirectAudio-v1.3.1 assets on the new release
  (`proton-10.0-4-arm64ec-sdk{28,35}.wcp` under `build-p10-20260815`), and `verCode` bumped `3 → 4` so clients re-pull.
- Context: the new release is a refresh of `build-p10-20260713` with DirectAudio v1.3.1 (Wine 10 ABI port) folded in;
  built from `proton_10.0` @ `5bffd6e7`, SDK28 `31898126463` + SDK35 `31898126471` CI green. Device-verified on
  DiRT Showdown (DirectAudio live via AAudio). vc bump 3→4 matches the release profile stamp so it installs as a new layer.

---

## Session — 2026-08-15

### [proton] — Repoint the two Proton 11.0-1 "unixlibs" options to the rebuilt `build-p11-20260815` release

#### What changed
- `contents.json` — both `proton-11.0-1-arm64ec-unixlibs-sdk28` and `-sdk35` entries repointed from the old
  `build-arm64ec-refresh-20260722` assets to the rebuilt DirectAudio-v1.3.1 assets on the new release
  (`proton-11.0-1-arm64ec-sdk{28,35}.wcp` under `build-p11-20260815`), and `verCode` bumped `2 → 3` so clients re-pull.
- Context: the old refresh build was a skeleton (missing the DirectAudio PE side); rebuilt from
  `proton_11.0` @ `3e9d0c8`, 4/4 CI green. New assets carry the corrected layer (no DXVK bundled, verified).

---

## Session — 2026-08-06

### [d7vk] — Add D7VK (DirectDraw/D3D7) component + `d7vk-v1` release (2026-08-06)

#### What changed
- Created release **`d7vk-v1`** on this repo and uploaded `d7vk-v2.1-bc3b29b9e-nightly.wcp`
  (2,472,124 B — `syswow64/ddraw.dll` + `profile.json` type `D7VK`). Built by the new
  Nightlies `build-d7vk` job from `WinterSnowfall/d7vk` `devel` (2.x product line, commit
  `bc3b29b9e`), 32-bit only, GCC `std::sqrtf`→`std::sqrt` shim applied.
- Added a `contents.json` entry (last element, #158):
  `{type:"D7VK", verName:"v2.1-bc3b29b9e-nightly", verCode:"0",
   remoteUrl:.../releases/download/d7vk-v1/d7vk-v2.1-bc3b29b9e-nightly.wcp}`.
- **verName is the .wcp's internal `profile.json` versionName (`v2.1-bc3b29b9e-nightly`),
  NOT the filename stem** — required so `ContentsManager.java:160` reconciles the catalog
  entry against the installed profile (verName equality). Device-proven: installed+applied
  on device via the app's "D7VK Version" cloud dropdown (`CONTENT_TYPE_D7VK`).
- Handled a concurrent FEXCore-2608 push mid-edit: reset to latest origin and re-appended
  cleanly (no clobber).

#### Files touched
- `contents.json`
- `PROGRESS_LOG.md`

## Session — 2026-07-25

### [wrapper] — Bump `gamenative-wrapper` catalog entry to upstream GameNative #1771 (2026-07-25)

#### What changed
- Uploaded `gamenative-20260725.tzst` (748,724 B, md5 `CE7E20E37431FD808C361B8C33ED53E9`) to this repo's `wrappers-v1` release.
- Repointed the `gamenative-wrapper` entry in `wrappers.json` (the "canonical latest upstream" GameNative wrapper): `url` → the new asset, `file_size` `747484`→`748724`, `file_checksum` `D6F3A6371FD5E8ECEC1053EBFBE5638B`→`CE7E20E37431FD808C361B8C33ED53E9`, `version` `3`→`4`, description updated to `20260725 / #1771`. Previous state was `20260723 / #1762`.
- **Source:** `utkarshdalal/GameNative` `master`, file `app/src/legacy/assets/graphics_driver/wrapper-gamenative.tzst`, last updated by **PR #1771** (commit `790ce5d264a0d13e3f61cefdb219a7c82b4504d6`, 2026-07-25, "Updated wrapper-gamenative with leegao's latest changes"). Upstream `.tzst` was byte-verified against the pinned commit.
- **Repacked clean:** upstream archive was Mac-packed (carried `LIBARCHIVE.xattr.com.apple.provenance` pax headers). Re-tarred from the extracted tree (`--sort=name --owner=0 --group=0 --numeric-owner`, zstd -19) so the shipped archive has no Apple xattrs / `._` junk. **Payload byte-identical to upstream** — the only file that changes vs our prior #1762 build is `libvulkan_wrapper.so` (md5 `b3e8d9797ce8146c63bcda964d6df01a`, compiled `Jul 24 2026`); adrenotools/hook libs/ICD json are unchanged across #1762→#1771.
- **Scope:** ONLY `gamenative-wrapper` updated. `bannerlator-gamenative` / `wmali-gamenative` left as-is on purpose — those entries mirror the forks' *actual* shipped builds (`gamenative.tzst`, Jul 5), so rebranding them to upstream would falsify their "byte-identical to WinlatorMali's build" descriptions.
- Old assets (`gamenative-20260723.tzst` etc.) left attached to the release for rollback.

#### Files touched
- `wrappers.json`
- `PROGRESS_LOG.md`

## Session — 2026-07-24

### [chore] — Replace the `fexcore-v1` nightly-unix build with FEX-2607+312 (2026-07-24)

#### What changed
- Swapped the single asset on this repo's `fexcore-v1` release: deleted `FEXCore-2607-nightly-unix.wcp` (982,604 B, sha256 `6d3974dc…`) and uploaded `FEX-2607+312-Nightly-464ec9d0b-unix.wcp` (990,348 B, sha256 `de3a3ac027201f80a9c35c1718593e7dd1d578a0be68d8aa176c5b5b4d0722d1`, built 2026-07-24).
- Repointed the matching `contents.json` entry (still 151 entries, 22 FEXCore): `verName` `FEXCore-2607-nightly-unix` → `FEX-2607+312-Nightly-464ec9d0b-unix` (matches the `versionName` inside the new `profile.json`, so the installed component and the catalog row dedupe as one), `remoteUrl` → the new asset. `verCode` stays `0`.
- URL uses `%2B` for the `+` in the filename. Both `%2B` and literal `+` were curl-verified `200` with the correct sha256; the encoded form is the canonical one in the catalog.
- Same 4-file unixlib layout as the outgoing build — `system32/lib{arm64ec,wow64}fex.dll` + `aarch64-unix/lib{arm64ec,wow64}fex.so` — so it is a drop-in for the FEXCore unixlib slot.
- Old asset kept as a local backup only (not on the release anymore).

#### Files touched
- `contents.json`
- `PROGRESS_LOG.md`

## Session — 2026-07-12

### [chore] — Point Proton 11.0-1 entries at rebuilt `build-p11-20260712` (2026-07-12)

#### What changed
- Repointed all four `proton-11.0-1-{arm64ec,x86_64}-sdk{28,35}` `remoteUrl`s from the older sources to the new `The412Banner/proton-wine` release `build-p11-20260712`. Filenames + `verName`s unchanged (drop-in), so clients see the same catalog identity.
  - arm64ec pair: `build-p11-20260709` → `build-p11-20260712`.
  - x86_64 pair: moved off this repo's own `proton-11.0-1-x86_64` self-release → `proton-wine/build-p11-20260712`, consolidating all four assets under one tag.
- New builds are debug-stripped + zstd-compressed: arm64ec ~94.5 MB, x86_64 ~61.5 MB (~⅓ prior download, ~730 MB installed vs ~2 GB). Runtime unchanged (still Proton 11.0-1). All four asset URLs HEAD-verified `302`.

#### Files touched
- `contents.json`

## Session — 2026-07-03

### [feat] — Add FEXCore 2607 stables (non-PPA + PPA) to contents.json (2026-07-03)

#### What changed
- Added two `FEXCore` entries to `contents.json` (142 → 144), inserted contiguously after the last FEXCore entry:
  - `FEXCore-2607` → `Nightlies/releases/download/FexCore/FEXCore-2607.wcp`
  - `FEXCore-2607-PPA` → `Nightlies/releases/download/FexCore/FEXCore-2607-PPA.wcp`
- Both are the FEX-2607 stable builds (cut from the exact `FEX-2607` tag, commit `1cc4b93e`); `.wcp` assets already live on the Nightlies `FexCore` release (URLs verified 200). `verCode` `0`, naming matches the existing `FEXCore-2605` convention.

## Session — 2026-05-08

### [feat] — Add `.wcp.xz` Wine + Proton entries to catalog (2026-05-08)
**Commit:** `4624fd1`

#### What changed
- Added `wine-11.3-arm64ec` and `proton-10-arm64ec` to `contents.json` (158 → 160). Both reference `.wcp.xz` assets in the `Proton/wine` release on `Nightlies`, which the upstream watcher's `.wcp`-only filter currently skips. `verName` strips the full `.wcp.xz` extension (consistent with the convention for `.wcp` entries).
- Mirror entries also added to `Nightlies/nightlies_components.json` (re-applied at `d004d9d` after a watcher wipe).

#### Files touched
- `contents.json`

---

### [docs] — Rewrite README (2026-05-08)
**Commit:** `65e8d88`

#### What changed
- Tightened README to four short sections: tagline, what's here (with schema example), live raw URL, where binaries live, updates. No upstream-attribution references, no internal sync mechanics, no deferred-automation talk.

#### Files touched
- `README.md`

---

### [chore] — Strip `nightly-latest` entries (2026-05-08)
**Commit:** `5b0bfc9`

#### What changed
- Removed all 22 `nightly-latest` rolling-tag entries (160 → 138): 8 Box64 · 4 DXVK · 4 VKD3D · 4 WOWBox64 · 2 FEXCore.
- Reason: duplicated archived versions and contained type/filename mismatches (WOWBox64 builds under `type: Box64`, etc.).
- Mirrored the same removal to `Nightlies/nightlies_components.json` at `b2d392e`. Note: the Nightlies-side delete will be re-applied by the watcher on its next run unless `nightlies-components-json.yml` lines 98–115 are removed.

#### Files touched
- `contents.json`

---

## Repo state (2026-05-08)

- Entries: **138** — DXVK 45, Box64 23, FEXCore 18, Wine 20, VKD3D 14, WOWBox64 12, Proton 6.
- Workflows on this repo: **none**. No GitHub Actions, no automation, no cross-repo writes. `contents.json` only changes via direct manual edits + push.
- Source-of-truth model: `Nightlies/nightlies_components.json` is upstream; mirrored manually here, with selective edits (e.g. the `nightly-latest` strip above) preserved on the mirror side.
- Future plan (deferred): an auto-update workflow living **inside this repo** (not cross-pushed from Nightlies) that pulls + filters from the upstream JSON. Not built yet.

## 2026-09-05 — SteamLite v6 (agent p5): launcher-chain awareness for EA titles
- `steamlite.json` → version 6, new size/md5; asset `steamlite.tzst` on release `steamlite-v1` replaced in place (same URL). Agent `steam.exe` p5 md5 `e12332acd13f49446549c3762a817c22`; every Valve component byte-identical to v5.
- New env-gated behaviour: `WN_STEAM_LAUNCH_CHAIN` (exe names) + `WN_STEAM_CHAIN_WAIT_S` (900 s) — wait for the real game exe while the chain is alive, hold the session across the stub exe hand-off (one relaunch). Without the env var the game watch is identical to v5. Device-proven: Need for Speed Payback online via EA Desktop.
- GPL corresponding source now hosted in-repo: `steamlite/agent-src/` (package `SOURCE.txt` points here). Previously the agent source was not published anywhere.

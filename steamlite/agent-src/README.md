# SteamLite agent (steam.exe) — corresponding source

GPL-3.0 clean-room Steam agent shipped inside `steamlite.tzst` (release `steamlite-v1`,
package version 17, agent "p15", 2027-01-01). Derived from WinNative's
`wn-steam-launcher` (GPL-3.0) — see NOTICE.md for attribution and the change history.

Build (MinGW-w64, x86_64 PE; runs in-Wine under Proton arm64ec + FEX):

    x86_64-w64-mingw32-g++-posix -std=c++17 -O2 -s -static -static-libgcc -static-libstdc++ \
      -Wl,--subsystem,windows -I. -o steam.exe main.cpp clean_shutdown.cpp -ladvapi32 -lws2_32

Shipped binary: md5 d092b5b1a8c41a5b443b4a057781c03f (1,173,504 bytes), built by Bannerlator CI
run 51903216544 from tools/steamlite-agent at 638482ee (same code as this folder; Bannerlator branch
feat/steamlite-offline).
Only steam.exe is ours; the Valve client files in the package are not GPL (VALVE_COMPONENTS.txt).

Agent p7 (2026-10-05, package v8): `steam_input.h` — Steam Input activation for the launched app
(`WN_STEAM_INPUT=1` / `WN_STEAM_INPUT_VDF`), header-only, inert without the env. Same build line
(`steam_input.h` is included by `main.cpp`).

Agent p8 (2026-11-23, package v10): passes the shortcut's launch arguments to the game. `main.cpp`
reads `WN_STEAM_USER_ARGS` (set by Bannerlator) and hands it to `LaunchApp` as the user arguments and
after the exe on the CreateProcess start; only the length is logged; inert without the env.
Ported from Winlator Ludashi 54fa905f by StevenMXZ (GPL-3.0).

Agent p9 (2026-11-27, package v11): steam:// URL launch. In a Bannerlator container desktop, EA Desktop's
Play button on a Steam-owned game opens `steam://run/<appid>`; `main.cpp` takes the app from the URL
(`run/`, `rungameid/`, `launch/`), the game and per-game settings from Bannerlator's spec `C:\<appid>.spec`
(KEY=VALUE lines after the app id), restarts itself with `PROTON_DISABLE_LSTEAMCLIENT=1`, shows a message box
when the session has no Steam sign-in or no spec, holds the Steam session 60 s after the game (900 s for
shortcut launches, unchanged) and ends its process after the clean logoff. Inert for shortcut launches.

Agent p10 (2026-11-27, package v12): before an EA-chain launch (`WN_STEAM_LAUNCH_CHAIN` set) `main.cpp` deletes
EA's cached game licences `C:\ProgramData\Electronic Arts\EA Services\License\*.dlf` (not `*_cached`) older than
`WN_EA_LICENCE_MAX_AGE_S` (default 600 s; negative = off), so EA fetches a fresh licence through its short token
(OOA 4.2 cannot renew a stale licence with the Steam-linked EA app's long JWS token).

Agent p11 (2026-12-12, package v13): works with Valve client build 11157027 (steamclient64.dll linked 2026-10-21)
as well as the previous one. Checked against both binaries by the method ids in the client's IClient*Map proxies: the
IClientEngine, IClientUser, IClientAppManager, IClientApps, IClientUtils and IClientUserStats slots the agent uses
did not move; IClientControllerSerialized moved LoadConfigFromVDFString 38->34, ActivateConfig 40->37 and
EnumerateControllers 102->101, so `steam_input.h` picks the slots by the pinned vftable's build; and
IClientUserStats::RequestCurrentStats takes a trailing bool in 11157027, passed as false.

Agent p12 (2026-12-14, package v14): `agent_channel.h` queues the app's new `friends_on` command and `agent_friends.h`
acts on it: a run launched without `BL_AGENT_FRIENDS=1` keeps the arguments `init()` got, and on `friends_on` it starts
the friends/chat relay right away (or, before the game is up, when `init()` runs), answering `{"ev":"friends_on"}`.
Older apps never send the command, so the agent then behaves exactly like p11.

Agent p13 (2026-12-26): Steam's own offline mode. With WN_STEAM_OFFLINE=1 the agent calls IClientUtils::SetOfflineMode
(slot 16), IClientUser::CanLogonOffline (slot 214) and LogOnOffline (slot 215) of client build 11157027 and starts the
game with what the client kept from an earlier online start of that game; no server is used. Another client build is
refused by its link time. Nothing kept: event login_failed "OfflineNotReady", exit code 8. Without the variable the
agent works as p12 and turns a kept offline mode off again.

Agent p15 (2027-01-01, package v17): `LoadConfigFromVDFString` takes a block of 28 bytes of options last (read off client
11157027, steamclient64+0x60bb89). With nothing there it returns without loading the layout, with something else it breaks
down; now the values the client itself starts with are given. The packed `directx_*_redist.exe` of a game is unpacked to
C:\windows\temp\wn-directx and its DXSETUP run with /silent, unless DXSETUP lies beside it; each installer that has ended is
noted at once. (p14 is the variant with Steam's browser for DirectGames, `steamlite-browser.json`.)

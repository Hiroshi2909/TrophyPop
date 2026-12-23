# TrophyPop

PS5-inspired trophy pop-ups for your Steam achievements, on Windows.

[Português](README.md) | **English**

[![Release](https://img.shields.io/github/v/release/Hiroshi2909/TrophyPop?label=release)](https://github.com/Hiroshi2909/TrophyPop/releases/latest)
[![Release build](https://img.shields.io/github/actions/workflow/status/Hiroshi2909/TrophyPop/release.yml?label=release%20build)](https://github.com/Hiroshi2909/TrophyPop/actions/workflows/release.yml)
![Platform](https://img.shields.io/badge/platform-Windows%2010%20and%2011%20x64%20%C2%B7%20.NET%2010-512BD4)

![Gold trophy pop-up](docs/popup-Gold.png)
![Platinum pop-up with shine](docs/brilho-Platinum.png)

TrophyPop sits in the Windows notification area, notices which Steam game is running and shows a pop-up when you unlock an achievement. Each achievement becomes Bronze, Silver or Gold depending on how rare it is, and finishing 100% of a game earns the Platinum.

The app's interface is in Brazilian Portuguese. This README quotes the on-screen labels in Portuguese, with a translation next to them.

- To use it: [Requirements](#requirements) and [How to use](#how-to-use).
- To review the code: [How it works inside](#how-it-works-inside) and [Project status](#project-status).

## Requirements

- 64-bit Windows 10 or 11 (x64). The release `.exe` is published for `win-x64` only.
- No .NET install needed: the executable carries the runtime, which is why the download is about 75 MB.
- Steam installed and running on the same PC. The app finds the running game from what Steam writes to the Windows registry.
- A Steam Web API key (free) and a profile with **Game details: Public**.
- An internet connection, to query Steam.
- For the Platinum clip, the Media Foundation H.264 encoder, which ships with Windows 10 and 11. On Windows "N" editions it depends on the Media Feature Pack.

## How to use

1. Download `TrophyPop.exe` from the [Releases](https://github.com/Hiroshi2909/TrophyPop/releases/latest) page. There is nothing to install.
2. Run it. A trophy icon shows up next to the Windows clock and the settings window opens.
3. Create your API key at https://steamcommunity.com/dev/apikey (you can type `localhost` as the domain) and paste it into the app.
4. In Steam: Profile › Edit Profile › Privacy Settings › **Game details: Public**.
5. Click **Testar conexão** (Test connection), then **Salvar** (Save).

After that, just play. The app works out on its own which Steam game is open.

> The executable is not code-signed, so Windows SmartScreen may show a warning the first time you run it. See [Project status](#project-status).

### Unified profile (multiple Steam accounts)

If your achievements and platinums are spread over more than one Steam account (an old one and a new one, say), enter the SteamIDs or profile links separated by commas in **Configurações** (Settings), or click **+ Conta logada agora** (add the account currently signed in). TrophyPop merges all your games, trophies, platinums and captures into a single showcase, and detects which account is signed in while you play.

Every linked profile needs **Game details: Public**.

### Other settings

- **Idioma dos nomes dos troféus** (trophy name language): Portuguese (Brazil or Portugal), English or Spanish (Latin America or Spain). This applies to the text that comes from Steam; the app's own interface stays in Portuguese.
- **Silver and Gold thresholds**: the percentage of players that defines each grade.
- **Captures**: turn the screenshot for regular trophies and the Platinum clip on or off.
- **Iniciar junto com o Windows** (start with Windows).

## PS5-inspired captures (screenshots and Platinum clips)

Designed so your SSD does not fill up even with hundreds of platinums:

- **Bronze, Silver and Gold**: saves a single lightweight screenshot (`.jpg`) at the moment the pop-up is on screen.
- **Platinum**: records a short video clip (`.mp4`, H.264, no audio) covering the final achievement and the Platinum reveal. The recorder runs in a separate process only for those few seconds and exits as soon as the video file is closed.

You can view each achievement's screenshot and watch the Platinum clips from **Lista de troféus** (Trophy list), or open the `%APPDATA%\TrophyPop\capturas` folder from the tray menu. Each game gets its own subfolder.

Both captures can be turned off in the settings. What they record is described under [Privacy](#privacy).

## Trophy types

Steam has no trophy grades. Here the grade comes from rarity, and you can change the thresholds:

| Trophy   | When                                          |
|----------|-----------------------------------------------|
| Gold     | fewer than 7% of players have the achievement |
| Silver   | fewer than 25%                                |
| Bronze   | everything else                               |
| Platinum | when you complete 100% of the achievements    |

When the achievement has its own artwork, it appears on the card with the grade badge in the corner:

![Silver trophy pop-up with the achievement artwork](docs/popup-Silver.png)

## Tray icon menu

The first line of the menu shows what the app is doing (waiting for a game, or the running game and how many trophies you have in it). Below it:

- **Lista de troféus** (Trophy list): your games, trophies, screenshots and Platinum clips, with filters and sorting. Double-clicking the icon opens it too.
- **Pasta de capturas (prints e clipes)** (Captures folder): opens the folder where the `.jpg` and `.mp4` files are saved.
- **Personalizar (fundo, animação e som)** (Customize): opens the Studio.
- **Configurações da conta Steam** (Steam account settings)
- **Testar pop-up** (Test pop-up): opens a submenu with the four grades; each entry shows a sample pop-up of that grade.
- **Sair** (Quit)

![Trophy list](docs/lista.png)

## Customization Studio

Everything has a live preview over a dark, light or colorful "game scene", so you can judge the contrast:

- **Fundo** (Background): dark (the default, PS5-inspired), glass, light, solid color, gradient or an image of your own, with optional dimming; opacity, rounded corners, size, shadow and border color.
- **Animação** (Animation): a PS5-inspired entrance that opens out from the icon, sliding in from the edge, fading in, or dropping and bouncing; speed and time on screen; and what the cup does (jump and wobble, metal glint, sparks, backlight).
- **Som** (Sound): one sound per trophy grade. Pick one of the 7 built-in sounds (Plim, Arpejo, Sino, Cristal, Moeda, Fanfarra, Suave) or a file of your own (mp3, wav, wma, m4a, aac), each with its own volume and pitch.
- **Texto e posição** (Text and position): the pop-up texts, whether to show rarity, the text color and the screen corner.

Saving applies the changes right away, with no restart. The Studio runs as a separate program and exits completely when you close it, so it costs nothing while you play.

![Studio, Background tab](docs/estudio-fundo.png)
![Studio, Sound tab](docs/estudio-som.png)

Gradient style:

![Gradient style](docs/estilo-degrade.png)

Light style:

![Light style](docs/estilo-claro.png)

## Built to stay out of the game's way

- When idle, the app sleeps. It wakes only when Steam starts or closes a game (Windows notifies it) and, while a game is running, for one small Steam query every 5 seconds.
- It runs at below-normal priority and in Windows "efficiency mode". On CPUs with efficiency cores, Windows tends to keep it there and leave the fast cores to the game.
- The pop-up is drawn by the CPU, on a small card, at no more than 60 frames per second, so it does not compete with the game for the GPU. The window exists only while the pop-up is showing.
- The Platinum clip recorder starts only for a Platinum pop-up (on reaching 100% of a game, or in a test), in a separate process that exits on its own once the `.mp4` is finished.
- After each pop-up or closed window, the app hands unused memory back to Windows.
- Sounds and code are ready from the moment the app starts, so nothing is prepared at trophy time.

I measured it with the app idle: about 9 MB of memory and next to no CPU.

## Tips

- Play in **borderless fullscreen** (or windowed). In exclusive fullscreen, Windows lets nothing draw over the game.
- To use your own sound, pick the file in the Studio's **Som** tab.
- The pop-up appears a few seconds after you earn the achievement, which is how long Steam takes to update.
- If something goes wrong, check `%APPDATA%\TrophyPop\erros.log`.

## Privacy

TrophyPop has no server of its own, collects no telemetry and does not check for updates. It runs as your regular user and never asks for administrator rights.

**What it connects to.** Steam only:

- `api.steampowered.com`, over HTTPS: your game list, achievements, profile name and global rarity. The API key and the SteamID travel in the request itself, as the Steam Web API requires.
- Steam's image servers (`cdn.akamai.steamstatic.com`, `media.steampowered.com` and the icon addresses returned by the API): game headers and achievement icons.

**What it reads on your PC.**

- In the registry, the `HKCU\Software\Valve\Steam` key: the running game (`RunningAppID`), the Steam folder (`SteamPath`) and the signed-in account (`ActiveProcess\ActiveUser`).
- In Steam's `appcache\stats` folder, only the Windows notification that the game's stats file changed. The file's contents are never opened.
- The screen, at pop-up time: the screenshot covers the whole primary monitor, and the Platinum clip records a few seconds of it, with no audio. Whatever is visible on the primary monitor at that moment ends up in the capture. Both captures can be turned off in the settings.

**What it writes.** Everything goes to `%APPDATA%\TrophyPop` on your PC, and none of it is sent anywhere:

| Item | Contents |
|---|---|
| `config.json` | Your settings, including the Steam API key in plain text. Do not share this file. |
| `capturas\<game id>\` | The screenshots (`.jpg`) and the `Platina.mp4` for each game. Test pop-ups write to `capturas\teste\`. |
| `cache\` | Achievement icons downloaded from Steam. |
| `sons\` and `fundos\` | Copies of the sound and image files you picked in the Studio. |
| `erros.log` | App errors, for troubleshooting. |

Outside that folder, the Studio writes a sample image to `%TEMP%\trophypop-exemplo.png`, and ticking **Iniciar junto com o Windows** creates a `TrophyPop` value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.

**About the public profile.** **Game details: Public** is a requirement of the Steam Web API, and it makes your games and achievements visible to anyone, not just to TrophyPop.

**To remove it.** Untick **Iniciar junto com o Windows**, quit from the tray menu, then delete the `.exe` and the `%APPDATA%\TrophyPop` folder. The API key can be revoked on the same Steam page where you created it.

## How it works inside

A single project (`TrophyPop/TrophyPop.csproj`), C# on WPF, about 4,800 lines of C# and XAML, and not one `PackageReference`.

### One executable, several roles

`OnStartup` in `App.xaml.cs` picks the role of the process from its arguments:

| Invocation | Role |
|---|---|
| `TrophyPop.exe` | The resident app: tray icon, tracker and pop-up queue. Single instance through a named mutex. |
| `--estudio` | The Studio, in a process with its own mutex that ends when the window closes. |
| `--gravar-clipe <file> <seconds>` | The Platinum clip recorder. |
| `--teste` | The normal app, plus one sample pop-up of each grade. |
| `--demo` | The trophy list with made-up data, no API key required. |
| `--snapshot <folder>` | Renders pop-ups, the Studio and the list to PNG, then exits. The images in `docs/` were produced this way. |

The Studio and the recorder are short-lived processes on purpose: when they exit, all their memory goes back to Windows, without relying on the garbage collector of the app that stays up during the game.

The processes talk without pipes or sockets:

- The Studio writes `config.json` to a temporary file and swaps it in with one move (`AppConfig.Save`). The resident app watches the folder with a `FileSystemWatcher` and reloads after 400 ms of quiet (`App.WatchConfig`).
- The recorder is stopped through a named `EventWaitHandle`, signaled when the Platinum pop-up closes.

### A tracker driven by Windows events

`Tracker.cs` runs on a single below-normal-priority thread, blocked in `WaitHandle.WaitAny` on three signals: stop, wake and "the registry changed".

- `SteamLocal.cs` arms `RegNotifyChangeKeyValue` (advapi32) on Steam's key. With no game running there is no periodic query at all; the 60-second wait timeout is only a safety net.
- With a game running, the thread calls `GetPlayerAchievements` every 5 seconds (configurable in `config.json`) and diffs the result against its in-memory state. A `FileSystemWatcher` on Steam's `UserGameStats_*_<appid>.bin` file brings the next query forward when Steam rewrites the stats.
- When the game closes, it waits 4 seconds and runs one last query, so an achievement earned right before quitting is not lost.
- Reset achievements go back to locked, and Platinum is flagged when the whole list is unlocked.

### Steam API

`SteamApi.cs` uses only `HttpClient` and `System.Text.Json`, with a pooled connection and compressed responses. It makes six Web API calls: `GetPlayerAchievements`, `GetSchemaForGame`, `GetGlobalAchievementPercentagesForApp`, `GetOwnedGames`, `GetPlayerSummaries` and `ResolveVanityURL`.

For the unified profile, accounts are queried in parallel and merged: playtime is summed and, for each achievement, the earliest unlock date wins. During a game, the tracker queries only the signed-in account.

The `ITrophySource` interface (`Models.cs`) decouples the trophy list from where the data comes from. It has two implementations: `SteamApi` and the `DemoSource` in `Demo.cs`. The rarity rule lives in `Grades.FromPercent`; with no global percentage available, an achievement counts as Bronze.

### A software-rendered overlay

- `PopupManager.cs` keeps a queue and shows one pop-up at a time.
- `PopupWindow` is a transparent, topmost WPF window. `Native.MakeOverlay` adds `WS_EX_LAYERED`, `WS_EX_TRANSPARENT`, `WS_EX_NOACTIVATE` and `WS_EX_TOOLWINDOW`, so clicks pass through and the game keeps focus.
- The window uses `RenderMode.SoftwareOnly` and the animations set `Timeline.SetDesiredFrameRate(60)`, to stay off the GPU and avoid chasing 144 or 240 Hz monitors for nothing.
- All the artwork is vector and lives in code (`TrophyArt.cs`): four cup geometries, metal brushes, rays and sparks. The project contains no image or sound files, and the tray icon is rendered at runtime from the same geometry.
- The cup "spin" in `TrophyIcon.xaml.cs` is faked with `ScaleX` keyframes that cross zero and a shading layer that slides across, not real 3D.
- `TrophyCard` is the same control in the real pop-up and in the Studio preview, so what you see in the Studio is what shows up in the game.

### H.264 recording through Media Foundation

All of it is in `MediaCapture.cs`:

- The screenshot uses `Graphics.CopyFromScreen` and the GDI+ JPEG encoder.
- The clip uses the Media Foundation Sink Writer with no wrapper library: P/Invoke into `mfplat.dll` and `mfreadwrite.dll`, and the COM interfaces `IMFSinkWriter`, `IMFSample`, `IMFMediaBuffer` and `IMFAttributes` declared by hand with `[ComImport]`.
- Each frame is grabbed through GDI, scaled down to fit 1280×720 and copied as RGB32, bottom-up, into an `IMFMediaBuffer` with `Buffer.MemoryCopy` inside an `unsafe` block. That is why the project sets `AllowUnsafeBlocks`.
- It records 24 frames per second, capped at 30 seconds. The video is written to a temporary file and renamed at the end.
- `PopupManager` starts the recorder on the trophy that precedes the Platinum and signals it to stop when the Platinum pop-up closes.

### Sound synthesis

`SoundService.cs` loads no audio files. Each of the 7 sounds is a recipe of notes and partials with different decay rates. The synthesis adds sine waves at 44.1 kHz, 16-bit mono, and writes the WAV header in memory to play it with `System.Media.SoundPlayer`. Sounds are generated when the app starts and cached per sound, pitch and volume. User files play through WPF's `MediaPlayer`, which is released afterwards.

### Memory and priority

- `Native.SetBackgroundMode` (in `TrophyArt.cs`) sets below-normal priority and enables EcoQoS through `SetProcessInformation`. Priority returns to normal only while a pop-up is on screen.
- `Native.TrimMemory` forces a compacting collection and calls `EmptyWorkingSet` 4 seconds after the last pop-up or window closes.
- In the `csproj`: `PublishReadyToRun`, non-concurrent garbage collection, `System.GC.ConserveMemory` and `System.GC.RetainVM=false`.
- Unhandled UI errors go to `erros.log` and the app keeps running. Capture failures are swallowed silently, so the game is never interrupted.

### No third-party dependencies

The app uses only .NET 10 (WPF, plus Windows Forms for the tray icon alone) and Windows APIs through P/Invoke: `user32`, `gdi32`, `kernel32`, `psapi`, `advapi32`, `mfplat` and `mfreadwrite`.

### File map

All under `TrophyPop/`:

| File | What it does |
|---|---|
| `App.xaml.cs` | Entry point: picks the role, creates the tray icon, reloads the configuration and schedules memory trimming. |
| `Tracker.cs` | The thread that follows the running game and detects new achievements. |
| `SteamLocal.cs` | Reads Steam's registry values and waits for change notifications. |
| `SteamApi.cs` | Steam Web API client and multi-account merging. |
| `Models.cs` | Data types, `ITrophySource` and the rarity rule (`Grades`). |
| `PopupManager.cs` | Pop-up queue, sound, and starting the recording. |
| `PopupWindow.xaml(.cs)` | The overlay window and the screenshot timing. |
| `TrophyCard.xaml(.cs)` | The card: look, entrance and exit. |
| `TrophyIcon.xaml(.cs)` | The cup and the choreography for each grade. |
| `TrophyArt.cs` | Geometries, brushes, the tray icon and the `Native` class (window, priority and memory). |
| `MediaCapture.cs` | JPEG screenshot and H.264 recording. |
| `MediaViewerWindow.cs` | Viewer for screenshots and clips. |
| `SoundService.cs` | Sound synthesis and playback. |
| `AppConfig.cs` | JSON configuration and start-with-Windows. |
| `ImageCache.cs` | On-disk cache for achievement icons. |
| `SettingsWindow`, `StudioWindow`, `TrophyListWindow`, `ColorPick.cs` | Settings, Studio, trophy list and the color picker. |
| `Demo.cs` | Sample data, the `--demo` mode and the `--snapshot` image generator. |

### Release

`.github/workflows/release.yml` runs on every `v*` tag: it builds on `windows-latest` with .NET 10, publishes a single self-contained `.exe` for `win-x64` and attaches it to the release. The release-publishing action is the only third-party piece, and it lives in the pipeline, not in the app. The v3 `.exe` was produced by this workflow.

## Building

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download). The code is in the `TrophyPop/` folder (C# / WPF).

```
dotnet publish TrophyPop -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o TrophyPop-pronto
```

The `.exe` lands in `TrophyPop-pronto/`.

To look at the app without configuring anything, `TrophyPop.exe --demo` opens the trophy list with made-up data and `TrophyPop.exe --teste` shows one pop-up of each grade.

## Project status

- **No automated tests yet.** Verification is manual, through the `--teste`, `--demo` and `--snapshot` modes. The rarity rule, the account merge and the tracker's achievement diff are the first candidates for unit tests.
- **Unsigned executable.** The `.exe` is not code-signed, so Windows SmartScreen may show a warning on first run. If you would rather not run an unsigned binary, build it from source as described under [Building](#building).
- **No license chosen.** There is no `LICENSE` file yet. Until there is one, the code can be read here but default copyright applies.
- **Release-only pipeline.** The workflow builds and publishes when a tag is created; there is no build on every push.
- **Portuguese-only interface.** The trophy name language can be changed; the app's own text cannot.
- **Primary monitor only.** The pop-up and the captures use the primary monitor.
- **Exclusive fullscreen.** The pop-up does not show over games in that mode; use borderless fullscreen.
- **Screenshots in this README.** They are from v2. In v3 each trophy grade got its own cup shape.

---

A fan project, not affiliated with Sony or Valve. The cup artwork and the sounds are original to this project. PlayStation and PS5 are trademarks of Sony Interactive Entertainment; Steam is a trademark of Valve Corporation.

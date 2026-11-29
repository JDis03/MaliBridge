# WoW Classic Forever on DroidDeck Mali

**English** · [Español](FOREVER.es.md) · [World of Warcraft Retail](WOW.md) · [Back to the README](../README.md)

Play on the **Classic Forever** server (`auth.gpon.com.co`) from an Android phone or tablet with a
Mali / Immortalis GPU. You need no PC and you do not copy the 55 GB game: the launcher downloads a
minimal client (about 430 MB) and the game fetches the rest while you play.

> **Status: tested on one device.** The minimal install was tested from scratch on the device below.
> Other Mali devices are untested: please report what happens in [#android-support](https://discord.gg/N5TTs6NfBZ) (see [Getting help](#getting-help)).
> This is an unofficial community build. It is not affiliated with Blizzard, the Classic Forever team,
> DroidDeck or MaliBridge.

## What you download

[`ClassicForever-DroidDeck-Mali-v3.1.1.zip`](https://github.com/JDis03/MaliBridge/releases/tag/classicforever-mali-v3.1.1)
(14 MB) contains:

| File | What it is |
|---|---|
| `ClassicForever.exe` | an ARM64 Windows launcher for Classic Forever. It shows the realm status, news and patch notes, installs and updates the client, keeps the server's addons up to date, and starts the game |
| `arm64x/*.dll` | DXVK for Mali, [`v3.1.1-mali-arm64x`](https://github.com/JDis03/dxvk/releases/tag/v3.1.1-mali-arm64x) |
| `LEEME.txt`, `README.txt` | short instructions in Spanish and English |

Check the download against the `.sha256` file in the release.

## Requirements

- A phone or tablet with an **Arm Mali / Immortalis** GPU (MediaTek Dimensity, Google Tensor, Xiaomi
  XRing, older Exynos). Adreno (Snapdragon) devices are not covered by this guide.
- Android 8 or newer, 64-bit. 8 GB of RAM is the minimum. 12 GB is comfortable for WoW.
- **DroidDeck Mali v0.5.6**, the version tested. Download it only from the
  [MaliBridge releases](https://github.com/ASEbrahim/MaliBridge/releases/latest).
- Free storage: about 4 GB for the app and its runtime, plus 430 MB for the client. The game data
  grows as you play, up to about 55 GB.
- Wi-Fi is recommended: the game downloads what it needs while you play.

## Steps

1. Install **DroidDeck Mali** and open it once (see the [install guide](../INSTALL.md)).
2. Extract the ZIP into internal storage, for example in `Download/ClassicForever/`.
3. In DroidDeck Mali, open **Setup** (Mali bridge) and turn **Safe mode** off (Performance mode).
4. Open **Library**, tap **+** (Add Game) and pick **`ClassicForever.exe`**.
5. On that game, make sure **Start without Steam** is on, then tap **Play**.
6. In the launcher, tap **INSTALL**. The default folder is `Internal storage/wow/World of Warcraft`.
   The launcher downloads only the ARM64 client and its indexes (about 430 MB). It downloads the build
   that the server accepts (`clientBuilds` in the server's status), never a newer one.
7. When the install finishes, tap **PLAY** and log in with your Classic Forever account.

The next time, step 5 is enough: **Library → Classic Forever → Play**.

### What the launcher sets up for you

- It uses the native ARM64 client (`Wow-ARM64.exe`) when it is there.
- It copies DXVK for Mali (`arm64x/*.dll`) into the game's Wine prefix.
- It writes `WTF/BetaSuspendedTest.wtf` with the server's portal, `vsync=0`, gamepad support and no
  intro movie.
- It installs and updates the server's addons.
- It applies the server's login patch in memory when the game starts, as the official launcher does.
  Your game files are not modified.

### What to expect

- **The first start is slow.** The game fetches data while it starts, so the first login screen and
  each new zone take longer the first time. Wait, and do not close it.
- **Keep the phone awake and DroidDeck in the foreground.** DroidDeck pauses the Linux side when the
  app leaves the foreground or the screen turns off, and a paused game looks exactly like a hung one.
  Raise the screen timeout while you play.
- **Performance** on a Xiaomi 15T (Dimensity 8400, Mali-G720 MC7) at 1280×720 with the same client
  and DXVK: about **60 fps** at the login screen and about **27–31 fps** in the world. In the world the
  GPU is the limit. Lower **Render Scale** in the game's graphics options (for example to 70 %) for
  more fps, at the cost of 3D sharpness.

## Tested

| | |
|---|---|
| Device | Xiaomi 15T (Dimensity 8400, Mali-G720 MC7), 11.6 GB RAM, Android 16 |
| App | DroidDeck Mali 0.5.6 |
| Package | `ClassicForever-DroidDeck-Mali-v3.1.1.zip`, minimal install from scratch |

The launcher can also run an install copied from a PC or one made by Battle.net. Pick its folder in
the launcher. Those two ways were not tested with this package. Battle.net always updates to
Blizzard's newest build, and the server may not accept it yet.

## Getting help

Post in [**#android-support**](https://discord.gg/N5TTs6NfBZ) on the Classic Forever Discord with:

1. your phone model, its GPU and RAM, and the Android version;
2. the DroidDeck Mali version;
3. the step where it failed (install, launcher, login screen, entering the world) and what you saw,
   with a screenshot if you can.

If DroidDeck itself fails, not the game, also use **Send logs to MaliBridge** (in **Setup >
Diagnostics**, on the end screen or in the side menu) and add the short code you get to your post in
[#android-support](https://discord.gg/N5TTs6NfBZ).

## Credits

- The minimal NGDP/BLTE client download follows the design of
  [apazosg/ClassicForever-android](https://github.com/apazosg/ClassicForever-android).
- [ASEbrahim](https://github.com/ASEbrahim) for MaliBridge and DroidDeck Mali; the DroidDeck authors
  for the runtime.
- [arusiasotto](https://github.com/arusiasotto) for the `ntdll.dll` work that lets WoW run on
  DroidDeck-Proton.
- The Classic Forever team for the server, its status feed and its addons.

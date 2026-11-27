<div align="center">

# VITRE

**An Apple TV–style home screen for Android TV, Google TV and Fire TV.**<br>
Liquid glass, tvOS focus motion, and screensavers worth leaving on. Built to stay smooth on a Fire TV Stick.

[Install](#install) · [Features](#features) · [Performance](#performance) · [Releases](https://github.com/AazainKhan/vitre/releases)

<img src="docs/media/focus.webp" alt="Moving focus along VITRE's dock: each app lifts with a spring and the top shelf crossfades to its poster" width="100%">

<sub>Recorded on a Fire TV Stick 4K Max. Every clip on this page is a real screen capture, not a mock-up.</sub>

</div>

<br>

| **72 ms** | **~⅔ the memory** | **0.0% idle CPU** |
|:---:|:---:|:---:|
| from a Home press to VITRE on screen | of Fire OS's own launcher | with VITRE in front and nothing happening |

## Control Center

A glass panel that drops in over whatever you're watching: Wi-Fi, Bluetooth, sleep timer, AirPlay, light and dark, and a one-press clean-up of background apps.

<img src="docs/media/control-center.webp" alt="Control Center opening over the Home screen and focus moving between its tiles" width="100%">

## Screensavers

<table>
<tr>
<td width="50%"><img src="docs/media/aerials.webp" alt="Aerial screensaver: slow drone footage with the location in the corner" width="100%"><br><b>Aerials.</b> Apple's tvOS aerial videos in 1080p or 4K, cached for offline replay, with the place and the time.</td>
<td width="50%"><img src="docs/media/ascii.webp" alt="ASCII art screensaver: an animated pixel-art waterfall drawn in text characters" width="100%"><br><b>ASCII art.</b> Animated scenes drawn in text characters, from downloadable packs with previews.</td>
</tr>
<tr>
<td width="50%"><img src="docs/media/aerials-music-still.webp" alt="Aerials with a small Now Playing card showing the track and progress" width="100%"><br><b>Now Playing, over anything.</b> A small glass card with the cover and progress floats over the screensaver while music plays.</td>
<td width="50%"><img src="docs/media/nowplaying-full-still.webp" alt="Full-screen Now Playing: large square cover, title, artist, elapsed and remaining time" width="100%"><br><b>Full-screen Now Playing.</b> A sharp, lifted cover, the time left in the track, and the clock.</td>
</tr>
</table>

### Music visualizers

Six full-screen visualizers in the spirit of iTunes and Windows Media Player, drawn on the GPU and driven by whatever is playing. Each frame feeds the next, so the motion flows to the edges of the screen, and a bass hit lands on the frame you hear it. All six hold 30 fps on the stick, and nothing is drawn while the music is paused.

<table>
<tr>
<td width="50%"><img src="docs/media/viz-ribbons.webp" alt="Ribbons visualizer: glowing coloured ribbons sweeping across the screen" width="100%"><br><b>Ribbons</b></td>
<td width="50%"><img src="docs/media/viz-warp.webp" alt="Warp visualizer: kaleidoscope rings pulsing outward to the corners" width="100%"><br><b>Warp</b></td>
</tr>
<tr>
<td width="50%"><img src="docs/media/viz-spectrum.webp" alt="Spectrum visualizer: rainbow spectrum bars folding into a wave" width="100%"><br><b>Spectrum</b></td>
<td width="50%"><img src="docs/media/viz-tunnel.webp" alt="Tunnel visualizer: a colour tunnel streaming in from the edges" width="100%"><br><b>Tunnel</b></td>
</tr>
</table>

<sub>Plus Grid and Scope. Settings → Screen Saver → Visualizer Style.</sub>

## Features

- **Liquid glass that's fast on cheap sticks.** Frosted panels, dock and folders without Android 12's blur APIs: one pre-blurred backdrop is mapped under every glass surface in a single GPU pass. Under 1% janky frames on a Fire TV Stick 4K.
- **tvOS-style focus.** Spring lift and scale with tvOS's measured timing, a tilt in from the direction you pressed, soft shadows that lift with focus, labels under the focused app. Navigation sounds follow the system setting.
- **A top shelf from the services you use.** The focused app fills the screen with its art, or a featured shelf from Stremio (no key), Netflix, Prime Video, Apple TV+, Disney+, Max or Hulu via TMDB, YouTube trending, or Plex On Deck. Selecting an item opens it in the right app.
- **Continue Watching.** What you left halfway in your apps, with progress, on the top shelf. No root needed.
- **Clean tiles for every app.** TV banners when an app has one; phone-only apps get a generated full-bleed tile from their icon.
- **A Top Row of up to 6 apps** on a glass shelf, plus folders with a blurred backdrop. Move anything (Menu, or hold Select), hide apps, and pick custom icons from an image, the web, or any ADW/Nova icon pack.
- **Set up from your phone.** Scan a QR code to type API keys, URLs or names on your phone. The form is served only on your local network, on a one-time link, while the panel is open.
- **It really becomes Home.** On Google TV and Android TV it's a normal default home. On Fire TV, *Make VITRE the Only Home* switches the stock home off without root, with a crash safety net and one button to put it back.
- **Burn-in care.** The clock, status bar and shelf fade when idle, and the screen drifts a few pixels each minute.
- **Wallpapers and widgets.** Gradients, your own images or a web image (separate light and dark); clock, weather (Open-Meteo, no key) and Now Playing from any media app.
- **Accessibility.** Reduce Motion and Reduce Transparency (following the system by default), 10-foot type sizes, labelled controls.
- **Updates and backups.** A quiet weekly check against GitHub Releases that verifies the download before it asks to install, and backup and restore of your layout and settings.

## Performance

Measured on the same Fire TV Stick 4K Max (2nd gen, 1.67 GB RAM, Fire OS 8) against Fire OS's own launcher, release
build, `adb` over Wi-Fi. Each figure is a mean of 3-5 runs taken back to back so the two are comparable; the method is
below, because a single run on this hardware varies by more than these gaps.

| | VITRE | Fire OS launcher |
|---|---|---|
| Resident memory at rest (PSS) | **~123 MB** | ~182 MB |
| Cold start (`am start -W`, TotalTime) | **~413 ms** (388/444/406) | ~789 ms (840/787/741) |
| Idle CPU, app in the foreground | **0.0%** | 0.2% |

VITRE uses about two thirds of the memory and starts in about half the time. Idle CPU is near zero for both - the
difference there is small enough to be noise on one device.

Method: PSS read from `dumpsys meminfo <pkg> | grep 'TOTAL PSS'` once the launcher had been in the foreground and quiet
for 30+ seconds (both settle well below their first-sample values, so the settling matters); cold start after
`am force-stop`, timed with `am start -W`; CPU from `/proc/<pid>/stat` over a 15-second window in the foreground. The
stock launcher was started directly rather than made the default home, so no device state changed to measure it.
The Home-press time is the median of 10 presses with VITRE already running, from the remote's key event (kernel
timestamp) to VITRE's first frame.

## Install

```bash
curl -sL https://raw.githubusercontent.com/AazainKhan/vitre/master/install.sh | sh
```

That fetches the latest release and installs it. Add `--home` to also make it your home screen, `--permissions` for the
optional one-time permissions, `--uninstall` to undo. It works from a computer with `adb`, or on the TV itself with
Termux, and needs no root. [**Step-by-step guide →**](docs/install.md)

Prefer doing it by hand? Download the latest APK from [Releases](https://github.com/AazainKhan/vitre/releases) and sideload it (for example with the Downloader app). Requires Android 9 or newer.

### Make it your home screen

- **Google TV / Android TV:** Settings → Home Button → *Make VITRE the Default*.
- **Fire TV:** Fire OS has no default-launcher picker. Either:
  - Settings → Home Button → *Make VITRE the Only Home* (no root: VITRE switches the stock home off through the TV's own debugging connection, and *Restore the Original Home* puts it back), or
  - turn on *Home Button Takeover* in Settings (an accessibility service that only watches for the stock launcher's window), or
  - from a computer:

    ```bash
    adb shell pm disable-user --user 0 com.amazon.tv.launcher
    ```

    Undo with `adb shell pm enable com.amazon.tv.launcher`. Keep this command to hand: with the stock launcher disabled and VITRE removed, the stick has no home screen until you re-enable it over adb.

### Optional one-time permissions

Everything works without these; they only save you trips through system menus or unlock a feature. Run from a computer with `adb`:

```bash
# Set itself as the screensaver and switch on the Home-button fallback
adb shell pm grant dev.glasslauncher android.permission.WRITE_SECURE_SETTINGS
# Recent apps in the app switcher (otherwise only apps opened from VITRE are listed)
adb shell appops set dev.glasslauncher GET_USAGE_STATS allow
# Show the Wi-Fi network name in Control Center
adb shell pm grant dev.glasslauncher android.permission.ACCESS_FINE_LOCATION
# Optional: skip the screen-capture dialog when playing on a Sonos speaker (the system approves it without asking)
adb shell appops set dev.glasslauncher PROJECT_MEDIA allow
adb shell pm grant dev.glasslauncher android.permission.RECORD_AUDIO
```

Two more switches live in the system settings: *Notification access* (Now Playing) and the optional accessibility services (*Home Button Takeover*, *Remote Buttons* for Control Center over apps and remapped remote buttons).

## Known limits

- **Tested on a Fire TV Stick 4K (2nd gen) only.** Other Fire TV, Android TV and Google TV devices should work but haven't been verified. [Tell us how it runs](../../issues/new?template=device_report.yml).
- **TV only.** The UI is built for a D-pad remote at 1080p (960×540 dp) in landscape. There is no touch or mouse support, so it isn't usable on phones or tablets.
- **Some Google TV / Chromecast firmware** keeps its own launcher in front; VITRE may not be able to become the default there.
- **Fire TV only features:** the Alexa and Smart Home tiles in Control Center, and the Amazon Appstore shortcuts, do nothing on other devices.
- **Optional root features** (apps' own Continue Watching channels, Fire TV app art, memory tuning) appear only when the device is rooted and are off otherwise.
- **Aerial videos** come from an undocumented Apple feed, and streaming availability from an unofficial JustWatch endpoint. Either can change or stop working without notice.
- **English only** for now.

## Using it with a remote

| Press | Does |
|---|---|
| Select | Open |
| Menu (☰), or hold Select | App options: move, top row, folder, icon, hide, info, uninstall |
| Play/Pause | Open the focused app or featured title |
| Back | Close panels, return to the top |
| Up from the top row | Featured shelf, then Settings (⚙) |

## Building

Needs JDK 17 or 21 and the Android SDK.

```bash
./gradlew :app:assembleRelease   # builds app/build/outputs/apk/release/ (no device needed)
scripts/build release --device   # also installs on the connected TV and launches it (without --device: build only)
```

UI checks on a real TV use [agent-device](https://github.com/callstackincubator/agent-device) (`scripts/tv snapshot -i`, `scripts/tv tv-remote press down`, …). Every tile has a stable id such as `app:com.netflix.ninja`. See [CONTRIBUTING.md](CONTRIBUTING.md) for the test setup and the performance rules this project holds itself to.

Releases are built by GitHub Actions when a `v*` tag is pushed. Set the `RELEASE_KEYSTORE_BASE64`, `RELEASE_KEYSTORE_PASSWORD`, `RELEASE_KEY_ALIAS` and `RELEASE_KEY_PASSWORD` secrets to sign with your own key.

## Credits and licences

- Third-party components and trademark notices: [THIRD_PARTY.md](THIRD_PARTY.md). VITRE is not affiliated with Apple, Amazon or Google.
- VITRE is licensed under [Apache-2.0](LICENSE).
- [Inter](https://rsms.me/inter/) by Rasmus Andersson, SIL Open Font License ([licenses/Inter-OFL.txt](licenses/Inter-OFL.txt)).
- Icons from [Material Symbols](https://fonts.google.com/icons) by Google, Apache-2.0 (`app/src/main/res/drawable/ic_*.xml`).
- Aerial videos are streamed from Apple's servers and are © Apple.
- This product uses the TMDB API but is not endorsed or certified by TMDB. Streaming availability data provided by JustWatch.
- Weather data by [Open-Meteo](https://open-meteo.com). Featured content from Stremio Cinemeta, YouTube and Plex is shown using your own accounts and keys.

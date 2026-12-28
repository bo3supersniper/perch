# Perch

**A small project that attempts to solve the everyday problems of working and playing on a single monitor.**

With one screen, everything competes for the same space. Checking a song, a message or a video means leaving your game or your canvas, finding the right window, and finding your way back. Splitting the screen doesn't help much when the thing you're doing needs all of it.

Perch puts those small things on top instead. It is a set of lightweight widgets for Windows that sit over whatever you have open, whether that is a game, Photoshop or a spreadsheet. The ones that are on from the start stay hidden until they have something to show, and you choose which others to add.

![A game-like evening scene with a one-line message at the top left, a song playing at the top right with a red microphone dot beside it, and a frame rate counter at the bottom left](images/playing.png)

**[Download the latest version](https://github.com/bo3supersniper/perch/releases/latest)** · Windows 10 or 11, 64-bit · Free

> Perch is early and made by one person. It has mostly been used on a single Windows 11 PC, so expect a few rough edges, and please [report what you find](https://github.com/bo3supersniper/perch/issues).

## What it does

### Stay where you are

- **Video:** start picture-in-picture in your browser and the player snaps into a spot you choose. It is your browser's own player, so your logins and extensions keep working.
- **Music:** see what's playing, with play, skip and seek controls. It hides a minute after you pause, and ignores browsers unless you tell it not to.
- **Message Line:** a Discord message becomes one thin line that fades after a few seconds. Press a shortcut to see the ones you missed. Notifications from other apps appear as small cards. Windows' own pop-ups stay out of the way while Perch shows them.
- **Volume:** change the volume of each app without opening Windows' mixer.
- **Mixer:** move and mute your [multicat](https://github.com/bo3supersniper/multicat) channels, for yourself or for your stream. It hides when multicat is closed.

![Two views of the Mixer widget over a dusk scene: your own levels with the microphone muted, and the levels your stream hears](images/mixer.png)

### For games

- **FPS:** frame rate, 1% low and a frame-time graph.
- **SimHub dash:** open any dash in [SimHub](https://www.simhubdash.com/) and it snaps into a rounded card that matches your theme. Resize the widget and SimHub redraws the dash to fit. It hides with your other widgets and keeps SimHub's own design and live data. Dashes made for it turn their page when you click them.
- **Recap:** when you close a game, a short card shows how long you played, your average FPS if the FPS widget is on, how many messages arrived and how often you switched away. It recognizes games installed through Steam, Epic, Riot, Xbox, GOG and EA, plus Roblox and Minecraft, and you can add others.

![The list of missed messages next to a recap card showing 1 hour 24 minutes played, 143 FPS on average and 3 messages](images/after.png)

### For design and desk work

- **Color picker:** magnify any pixel on screen and click to copy it as HEX, RGB or HSL. Your last 12 colors are kept.
- **Note, Timer and Clock:** a sticky note, a countdown and the time.

![A poster design with the color picker magnifying the edge of a teal circle, a palette of recent colors and a sticky note](images/design.png)

### Good to know at a glance

- **Mic and camera dots:** a red dot while an app is using your microphone, and a blue one for your camera. The red dot gets a line through it while your mic is muted in multicat.
- **System:** CPU, GPU and memory use.

In overlay mode, widgets are grouped into Media, Gaming, Alerts and Tools, each with simple on and off switches. Every widget can be moved and resized. Perch's own widgets can also be made see-through, and let clicks pass through to the app below.

**Show over** in the same bar decides where widgets appear: over every app, or only the ones you pick from the apps you have open. Perch remembers your picks after an app closes, and marks the ones that aren't open right now.

There are five plain color themes and **Liquid Glass**, which bends whatever is behind each widget. Glass redraws live, so it uses more power, and its widgets don't appear in screenshots or recordings.

![Alerts, a song, a clock, a timer and a frame rate counter as clear glass over a dusk scene and a page of text](images/glass.png)

![Overlay mode, with outlines and small toolbars around each widget and the Show over list, where one chosen app is marked as not open right now](images/arrange.png)

<sub>Pictures are drawn by Perch itself, using sample content on made-up backgrounds.</sub>

## Install

1. Download **`Perch-portable.zip`** from the [latest release](https://github.com/bo3supersniper/perch/releases/latest). The other files there are used by Perch to update itself.
2. Extract the whole folder somewhere you can write to, such as your Desktop.
3. Run **`Perch.exe`**. There is no installer and no account.

**Windows may say "Windows protected your PC".** Perch doesn't have a paid code-signing certificate, so Windows doesn't recognize it. If you downloaded it from this page and are happy to continue, choose **More info**, then **Run anyway**.

The first time it starts, Perch opens overlay mode so you can choose and place your widgets. After that it stays near the clock: click its icon to arrange widgets, or right-click it for settings.

## Shortcuts

| Keys | Action |
|---|---|
| `Ctrl` `Alt` `O` | Arrange widgets |
| `Ctrl` `Alt` `H` | Hide or show everything |
| `Ctrl` `Alt` `K` | Play or pause the video |
| `Ctrl` `Alt` `M` | Show the messages you missed |
| `Ctrl` `Alt` `X` | Pick a color |

You can change all of them in **Settings > Shortcuts**.

## Setting up messages, FPS and the Mixer

**Messages** come from Windows, so notifications need to be on in Windows and in the app that sends them. Perch shows what the notification says. It can't open the conversation or send a reply, but everything is still in Windows' notification center. To see Windows' own pop-ups as well, turn off **Hide Windows' own pop-ups** in Settings. Hiding them works when Windows is in English.

**FPS** needs permission, because Windows only shares frame timing with administrators. Add the widget, or choose **Start FPS** in the tray menu, and Windows asks you to approve it. It then runs until you close Perch, so Windows asks again the next time. Nothing is installed.

**Mixer** needs [multicat](https://github.com/bo3supersniper/multicat) 0.2 or newer, a free audio mixer. Have both open and they link by themselves, with your channels in the order you chose there. In multicat's Settings, under Perch, you can turn the link off or let Perch look without changing anything. It stays on your PC, and Perch only changes levels and mutes. With older versions, and with OpenWave, quit the app and click the Mixer in overlay mode to open it linked.

## Limits

- Games need to run in **borderless** or **windowed** mode. Exclusive fullscreen covers overlays like this one.
- Widgets appear on your main display only.
- Perch doesn't inject code into games or modify them. Anti-cheat systems set their own rules though, so check your game's policy if you're unsure.
- "Hide everything" can't hide your browser's own picture-in-picture window.

## Updates

Perch checks this page about once a day, downloads new versions in the background and installs them the next time it starts. A **!** on the settings gear means one is ready. After updating, a small card shows the key features, and the full list is in the [update log](CHANGELOG.md). Each update has to carry the maker's digital signature, or Perch refuses it. You can turn automatic updates off in **Settings**.

## Privacy

Perch has no accounts, ads or tracking. Your settings, notes, colors and play history stay in the `PerchData` folder next to the app. Messages are never written to disk. Perch goes online only to check for updates here.

## Remove it

1. If you used FPS in version 0.5.0 or earlier, right-click the tray icon and choose **Remove old FPS helper**, if it is there.
2. If you turned on **Start with Windows**, turn it off in **Settings**.
3. Quit Perch from the tray icon and delete its folder.

## About

Made by RJD. Written in Rust, using Windows' own graphics and media features to stay light. The open-source components it includes are listed in **Settings > About > Licenses**. The source code isn't published here at the moment.

Found a bug or have an idea? [Open an issue](https://github.com/bo3supersniper/perch/issues) and mention your Windows version and what you were doing.

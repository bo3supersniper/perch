# What changed in Perch

Bold lines are the key features. Perch shows them once, after it updates.

## 0.6.2 (2026-12-28)

- **Click a SimHub dash to turn its page.** Works on dashes made for it, such as one that swaps its map for car health.

### Good to know

- Perch gives SimHub the page number as `External.Perch.Page`. Any dash can use it: it starts at 0 and goes up by one with each click.
- On other dashes, clicks still do nothing. SimHub's own buttons for changing screens work as before.

## 0.6.1 (2026-12-28)

- **The SimHub dash looks like part of Perch.** It sits in a rounded card in your theme, Liquid Glass included.
- **SimHub's toolbar stays out of the way.** The card takes the mouse, so the toolbar has no reason to appear.
- **Drag the dash from anywhere.** In overlay mode you can grab the middle, like any other widget.

### Good to know

- Clicks no longer reach the dash. To use its buttons, switch the widget off for a moment.

## 0.6.0 (2026-12-28)

- **Your SimHub dash is a Perch widget.** Open any dash in SimHub and it snaps into place. Turn on SimHub in the Gaming list.
- **It scales as you resize it.** Drag the corner and SimHub redraws the dash at that size, always in its own shape.
- **It hides with your other widgets.** The hide shortcut and Show over work on it too.

### Good to know

- It is SimHub's own window, so the design and live data stay SimHub's. Opacity and click-through can't be changed from Perch.
- With several dashes open, Perch places the biggest one.
- If SimHub runs as administrator, Windows won't let Perch move its dashes. Perch says so in the widget.

## 0.5.1 (2026-12-27)

- **FPS no longer installs anything.** Windows Defender took the old helper for malware and removed Perch, so the helper is gone.
- **FPS starts when you ask.** Windows asks for permission each time, then FPS runs until you close Perch. Nothing stays behind.

### Good to know

- Start FPS from the tray menu, or click the FPS widget in overlay mode.
- Earlier versions put a helper in Program Files and a task in Windows' Task Scheduler. Perch removes both the first time you start FPS, or choose Remove old FPS helper in the tray menu.

## 0.5.0 (2026-12-27)

- **Choose which apps Perch shows over.** Open Show over and pick from the apps you have open. Choose as many as you like.
- **Your picks are remembered.** A chosen app stays in the list after it closes, marked "Not open right now".

### Good to know

- Desktop is in the list too, for widgets that show while no app is in front.
- If none of your chosen apps are open, Perch says which ones it is waiting for instead of just disappearing.
- An app you had chosen before 0.5.0 is still chosen. The mic and camera dots still show over everything.

## 0.4.2 (2026-12-27)

- **Links with multicat by itself.** With multicat 0.2 the Mixer connects as soon as both are open, in the order and with the channels you chose there.
- **Muted mic mark without the Mixer.** The red mic dot gets its line even if you never turn the Mixer on.
- **A mic dot that means something.** multicat holding your mic no longer lights it. It shows when another app is listening.

### Good to know

- multicat can let Perch look but not touch: in multicat's Settings, under Perch. The Mixer then says "view only".
- Clicking the Mixer opens multicat, or shows where to get it.

## 0.4.1 (2026-12-27)

- **No more double notifications.** Windows' own pop-up stays away while Perch shows the same one. Turn this off in Settings.

### Good to know

- Your Windows notification settings aren't changed. Everything still lands in the notification center, and Windows' pop-ups return whenever Perch is closed, hidden or not showing alerts.
- Buttons in a pop-up, such as a quick reply, are in the notification center instead.
- This works when Windows is in English. In other languages you may still see both.

## 0.4.0 (2026-12-27)

- **Mixer widget.** Move and mute your multicat channels without leaving your game. Find it under Media.
- **You and your stream.** Switch between what you hear and what your stream hears.
- **Muted mic mark.** The red mic dot gets a line through it while your mic is muted in multicat.

### Good to know

- The Mixer needs multicat, or OpenWave which it is based on. If it's already running, quit it once, then click the Mixer in overlay mode to open it linked to Perch.
- The link is a part of multicat that is normally hidden. It only works when multicat is started that way, so open multicat from Perch each time you want the Mixer.
- The muted mic mark works while the Mixer widget is on. It follows the microphone multicat manages.
- Without multicat, the Volume widget still changes the volume of each app.

## 0.3.0 (2026-12-27)

- **Tidier overlay mode.** Widgets are grouped into Media, Gaming, Alerts and Tools, and themes share one list.
- **Liquid Glass.** A new theme that bends what's behind each widget. It uses more power than the others.
- **Sorted alerts.** Discord messages use the thin line. Other apps get their own cards.
- **Quiet interface sounds.** Soft ticks for clicks and dragging. Turn them off in Settings.

### Also changed

- The built-in video player is gone. The Video widget works with your browser's own pop-out player, and Perch no longer needs WebView2. Files left by the old player are cleared.
- Perch shows what's new after an update. You can open it again from Settings > About.
- `message_apps` in the settings file decides which apps count as messages.

### Good to know

- While Liquid Glass is on, Perch's widgets don't appear in screenshots, recordings or streams.

## 0.2.0 (2026-12-23)

- **First public version.** Widgets for video, music, messages, volume, FPS, colors, notes and more, with a settings panel and automatic updates.

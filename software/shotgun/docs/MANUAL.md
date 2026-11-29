# shotGun user manual

shotGun takes numbered screenshots of a whole monitor or a fixed region with one key press, records the screen with its sound to MP4, and lets you mark up a capture before saving it. It sits in the system tray and works from global hotkeys, so you can keep working in another app while you capture.

This manual is for shotGun **0.5.0** on Windows 10 and 11.

## Contents

1. [Install and first start](#install-and-first-start)
2. [The window at a glance](#the-window-at-a-glance)
3. [Taking screenshots](#taking-screenshots)
4. [Choosing what to capture: the Screen tab](#choosing-what-to-capture-the-screen-tab)
5. [Quick Region Capture and the annotation editor](#quick-region-capture-and-the-annotation-editor)
6. [Where files go: the Output tab](#where-files-go-the-output-tab)
7. [Sessions](#sessions)
8. [Profiles](#profiles)
9. [Recording video](#recording-video)
10. [History and PDF export](#history-and-pdf-export)
11. [Hotkeys](#hotkeys)
12. [Settings](#settings)
13. [The tray icon and hiding the window](#the-tray-icon-and-hiding-the-window)
14. [Where shotGun keeps things](#where-shotgun-keeps-things)
15. [Troubleshooting](#troubleshooting)
16. [Uninstalling](#uninstalling)

## Install and first start

shotGun is a single program file, `shotgun.exe`. There is no installer.

1. Put `shotgun.exe` in a folder of your own, for example `C:\Tools\shotGun\`.
2. Double-click it.
3. The first time, Windows may show **"Windows protected your PC"** (SmartScreen), because the program is new and not signed. Click **More info**, then **Run anyway**.

shotGun opens its window and adds an icon to the system tray, next to the clock. If the icon isn't there, click the small **^** arrow by the clock: Windows hides new tray icons until you drag them out.

Only one shotGun runs at a time. Starting it again brings the running window to the front.

**For video recording you also need ffmpeg**, a free tool that turns the recorded frames and sound into an MP4. shotGun doesn't include it. The easiest way to get it is to open a terminal and run `winget install ffmpeg`. See [Recording video](#recording-video). Screenshots don't need ffmpeg.

## The window at a glance

![The Screen tab](images/screen.png)

- **Top left:** whether the global hotkeys are working (**✔ Hotkeys active**). If one of them can't be used, the problem is shown in red here instead. See [Hotkeys](#hotkeys).
- **Top right:** **Record Video**, **Capture** and **New Session**.
- **Tabs:** Screen, Hotkeys, Output, History, Settings and About.
- **Bottom line:** the last thing that happened (for example the file just saved) on the left, and the active profile, monitor and capture area on the right.

## Taking screenshots

Press **F9**, or click **Capture**. shotGun saves the monitor or region chosen on the Screen tab as the next numbered file, for example `shot_001.png`, then `shot_002.png`. You don't have to switch to shotGun first: the hotkey works from any app.

Each capture is listed on the History tab. A sound plays when a capture is taken (you can turn it off in Settings).

## Choosing what to capture: the Screen tab

**Profile** (top): the capture setups you've saved. Click one to switch to it. See [Profiles](#profiles).

**Target Monitor**: the monitor to capture. The list shows each monitor's resolution and scaling. Click **Refresh** after plugging in or removing a monitor.

**Capture Area**:

- **Full Screen** captures the whole monitor.
- **Custom Region Box** captures the same rectangle every time. Set it with:
  - **Drag-Select ROI on Screen**: the monitor freezes and dims, and you drag a box over the part you want. A magnifier next to the pointer helps you place the edges exactly. Release to keep the box; press **Esc** to cancel.
  - **Presets**: top, bottom, left, right or centre half of the monitor.
  - Typing the position and size in pixels.

The region is remembered, so after setting it once, every **F9** captures exactly that area. That's useful for capturing page after page of a document or slides into a numbered series.

## Quick Region Capture and the annotation editor

**Ctrl+Alt+Home** (Quick Region Capture) freezes the monitor the pointer is on. Drag a box, and when you let go, the capture opens in the **annotation editor**. This doesn't change the region saved on the Screen tab.

The editor has a toolbar with these tools (the number keys switch tools):

| Key | Tool | What it does |
|---|---|---|
| 1 | Arrow | Drag to draw an arrow |
| 2 | Rect | Drag to draw a rectangle outline |
| 3 | Highlight | Drag to cover an area with see-through colour, like a highlighter pen |
| 4 | Text | Click where the text should go, type, then press **Enter** (**Esc** drops it) |
| 5 | Blur | Drag over an area to pixelate it, for example to hide a name; the strength is set on the toolbar |
| 6 | Step | Click to place numbered circles 1, 2, 3… for step-by-step instructions |
| 7 | Redact | Drag to cover an area with a solid block |

The toolbar also has a colour picker, and:

- **Undo** (**Ctrl+Z**) and **Clear**.
- **Save** (**Ctrl+S**): saves the marked-up image as the next numbered file.
- **Copy** (**Ctrl+Shift+S**): saves it the same way and also copies it to the clipboard, ready to paste into a chat or email.
- **Cancel** (**Esc**): discards the capture.

To get the editor after **Drag-Select ROI** on the Screen tab as well, turn on **Annotate after "Drag-Select ROI" too** in Settings.

## Where files go: the Output tab

![The Output tab](images/output.png)

- **Destination Folder**: where captures are saved. **Browse…** picks another folder, and **Open Explorer** opens it.
- **Image Format**: PNG (best quality, the default), JPG, BMP or WEBP.
- **Prefix** and **Digits**: the file name is the prefix plus a number with that many digits, for example `shot_` and 3 give `shot_001.png`.
- **Default Start Index**: start numbering at **0** (handy when the first image is a cover page) or **1**.
- **Current Counter**: the next number. **Next Output** shows the next file name.
- **Prompt for Path and Name when starting New Session**: see [Sessions](#sessions).
- **Auto-increment number on each capture**: normally on. Turned off, the counter stays put: with **Overwrite** on, each capture replaces the same file.
- **Overwrite if file already exists**: normally off. Then an existing file is never replaced: if the name is taken, shotGun uses the next free number.

## Sessions

A session is one numbered series of captures. Press **F10**, or click **New Session**, to start the next one: the counter goes back to the start number.

With **Prompt for Path and Name** on (Output tab), you can change the folder, file prefix and start number first:

![Configure New Session](images/new-session.png)

**Create dedicated subfolder for session** puts the new session's files in their own folder, for example `session_02`.

Settings can also bundle each finished session's screenshots into one PDF automatically. See [History and PDF export](#history-and-pdf-export).

## Profiles

A profile is a saved capture setup: monitor, region, output folder, file prefix and numbering, image format (or frame rate, for video), and whether to copy to the clipboard or make a PDF. Each profile keeps its own counter. Use them when you capture different things, for example document pages to one folder and bug reports to another.

Switch profiles on the Screen tab, from the tray menu (**Switch Profile**), or with the profile hotkeys (below). Changes you make on the Screen and Output tabs are saved into the active profile.

Click **Manage** on the Screen tab to add, rename, duplicate or delete profiles:

![Manage Profiles](images/profiles.png)

Click a profile in the list to edit everything it stores:

![Editing a profile](images/profile-edit.png)

A **screenshot profile** captures images; a **video profile** records video. The kind is set when you create it. To change it, make a new profile.

**Profile hotkeys: Ctrl+Alt+1 … Ctrl+Alt+9** (off by default): **Ctrl+Alt+1** switches to the first profile in the list and captures straight away (for a video profile it starts or stops recording), **Ctrl+Alt+2** the second, and so on. They're off by default because on many keyboard layouts Ctrl+Alt is the same as AltGr and those keys type characters.

## Recording video

Press **Ctrl+F12**, or click **Record Video**, to record the monitor or region chosen on the Screen tab. While recording:

- A pulsing red border marks the area being recorded. Only you see it: it is left out of the video.
- The header shows **Stop Video** and a running **REC** timer.
- Sound playing on the computer is recorded with it.

Press **Ctrl+Shift+F12**, or click **Stop Video**, to stop. shotGun then makes the MP4 in the background (the window stays usable) and lists it on the History tab under **Recordings**.

Each recording gets its own folder in the output folder, named after the date and time, for example `video_20261109_143000\output.mp4`.

**ffmpeg** is needed to make the MP4. shotGun looks for it in this order:

1. The path set under **Settings → Video Recording → ffmpeg Path**.
2. `ffmpeg.exe` in the same folder as `shotgun.exe`.
3. Anywhere on the system `PATH` (where `winget install ffmpeg` puts it).

Settings shows which ffmpeg is used, or a warning if none is found. Without ffmpeg you still get the recording as numbered PNG images, plus `audio.wav` if there was sound, in the recording's folder.

Settings also has the frame rate (**Target FPS**, 30 by default) and an option to delete the PNG frames and sound file once the MP4 is made.

Sound is only added if something was actually playing. Recordings of silence are video-only. If the screen doesn't change at all, the video still shows it for the whole time.

## History and PDF export

![The History tab](images/history.png)

The History tab lists this run's screenshots, newest first, and the recordings below them. For each one:

- **Open** opens the file.
- **Locate** shows it in Explorer.
- **Copy** copies a screenshot as an image, or a recording as a file you can paste into a chat or email.
- **Remove** takes it off the list. The file itself is kept.

**Export to PDF** puts all the listed screenshots into one PDF, oldest first, one page per image, each page the size of its image. You choose where to save it.

To make a PDF automatically, turn on **Automatically bundle a session's screenshots into a PDF when starting a New Session** in Settings. When you start a new session, the previous session's screenshots are saved as `session_01_screenshots.pdf` next to them. The images are always kept as well.

History is cleared when shotGun closes. The files stay where they were saved.

## Hotkeys

![The Hotkeys tab](images/hotkeys.png)

| Action | Default |
|---|---|
| Capture | **F9** |
| New Session | **F10** |
| Start video recording | **Ctrl+F12** |
| Stop video recording | **Ctrl+Shift+F12** |
| Show / hide the window | **Ctrl+Alt+Insert** |
| Quick Region Capture | **Ctrl+Alt+Home** |
| Switch profile and capture (if turned on) | **Ctrl+Alt+1** … **Ctrl+Alt+9** |

To change a hotkey, tick the modifier keys (Ctrl, Alt, Shift, Win), choose the key, then click **Save & Apply Hotkey Changes**.

These hotkeys work everywhere, so shotGun takes them away from other apps while it runs. If another program already uses a combination, or Windows reserves it (Windows doesn't let any app use **F12** or **Shift+F12**), the header shows "Failed to bind …" in red. Pick a different combination.

## Settings

![The Settings tab](images/settings.png)

**Windows Integration**

- **Launch shotGun automatically on Windows startup.**
- **Keep running in System Tray when minimized**: minimizing hides the taskbar button; use the tray icon to bring the window back.
- **Closing the window (×) also goes to tray, instead of exiting**: then use the tray menu's **Exit shotGun** to quit.
- **Play audio chime on capture.**
- **Automatically copy each screenshot to clipboard on capture.**
- **Annotate after "Drag-Select ROI" too**: see [the annotation editor](#quick-region-capture-and-the-annotation-editor).
- **Show a pulsing red border around the area being recorded.**

**Session Settings**: the current session number, a subfolder per session, and the automatic PDF per session.

**Video Recording**: frame rate, ffmpeg path, and cleaning up the intermediate files. See [Recording video](#recording-video).

## The tray icon and hiding the window

- **Left-click** the tray icon to show or hide the window.
- **Right-click** it for the menu: **Show / Hide shotGun**, **Quick Capture** (the same as **F9**), **Capture Region** (drag a box, the same as **Ctrl+Alt+Home**), **Start New Session**, **Switch Profile** and **Exit shotGun**.

If the window ever seems lost, press **Ctrl+Alt+Insert**, or start shotGun again: either brings the window back.

To quit, use **Exit shotGun** in the tray menu (or close the window, unless "Closing the window also goes to tray" is on). If a video is still being turned into an MP4, or a PDF is being made, shotGun finishes that first and then closes.

## Where shotGun keeps things

| What | Where |
|---|---|
| Screenshots | The output folder (Output tab), by default `Pictures\shotGun` |
| Recordings | A `video_<date>_<time>` folder in the output folder |
| Settings and profiles | `%APPDATA%\ninelivessoftware\shotgun\config\` (`config.json`, `profiles.json`) |
| Diagnostic log | `%TEMP%\shotgun_video_debug.log` |

Settings from versions before 0.5.0 (in `%APPDATA%\noerotech\shotgun\config\`) are copied over the first time 0.5.0 starts.

## Troubleshooting

| Problem | What to do |
|---|---|
| A hotkey does nothing, or the header shows "Failed to bind …" | Another program uses that combination, or Windows reserves it. Choose another one on the Hotkeys tab. |
| The window disappeared | Left-click the tray icon (it may be under the **^** arrow by the clock), press **Ctrl+Alt+Insert**, or start shotGun again. |
| Recording gives PNG images but no MP4 | ffmpeg wasn't found. Install it (`winget install ffmpeg`), put `ffmpeg.exe` next to `shotgun.exe`, or set its path in Settings. |
| The video has no sound | Sound is only recorded from the default playback device, and only if something played. Check where Windows sends the sound. |
| Windows says "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| Something else went wrong | The diagnostic log (`%TEMP%\shotgun_video_debug.log`) records what shotGun did. Include it when reporting a problem. |

## Uninstalling

1. If **Launch shotGun automatically on Windows startup** is on, turn it off in Settings.
2. Quit shotGun (tray menu, **Exit shotGun**).
3. Delete `shotgun.exe`.
4. To remove your settings too, delete the folder `%APPDATA%\ninelivessoftware\shotgun`.

Your screenshots and recordings are not touched.

---

shotGun © 2026 Nine Lives Software. All rights reserved.
Idea, design and development by Pieter De Villiers, with the assistance of Claude and other tools.
shotGun is built with open-source components: see **About → Third-party notices**.

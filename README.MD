# QWOP

A modified build of [Quoo](https://github.com/ovibobi/quoo), the Android home screen media widget, with **big buttons and a full album cover** so it's easy to use in a car.

It was made for a tablet running [LiteDash](https://github.com/IrvingGuerra/litedash) as a car dashboard, but it's a normal Android widget and should work on any home screen that supports them.

<p align="center">
  <img src="quoo-button-preview-v6.png" alt="QWOP with different button sizes and styles" width="700">
</p>

> This is an unofficial personal build. It isn't made or supported by the Quoo or LiteDash developers.

## Why

- **LiteDash's built-in player looks great, but its buttons can't be resized** without scaling the whole interface.
- **Quoo shows album art from a phone over Bluetooth**, which another widget I tried didn't. But it was a single 4x1 row with small, fixed buttons.
- **Small buttons are hard to hit in a car.**

QWOP keeps Quoo's media handling and adds a layout in the style of LiteDash's player, with buttons you can make as big as the widget allows.

## What changed

Based on Quoo **v1.4.1** (commit `321e048`).

### Layout

| Change | Why |
|---|---|
| The widget can be resized vertically | The original only stretched sideways |
| New **Full cover** layout: the album cover fills the widget, with text and buttons on top | The 4x1 row left a tall widget mostly empty and kept the buttons small |
| On wide widgets, the sharp cover sits on the right and fades into a blurred copy | Keeps the text readable without hiding the art |
| **Layout** setting: Auto, Full cover or Strip | Auto uses the full cover from about 140 dp tall, and Quoo's original row below that |
| Covers load at up to 640 px instead of 192 px | They looked blurry at the larger size |

### Buttons

| Change | Why |
|---|---|
| **Previous / next size** and **Play / pause size**, 50% to 300% each | Play/pause can be the biggest target |
| **Full width** or **Compact** buttons | Full width stretches all three across the widget, so they're much easier to hit |
| Larger previous and next arrows | They looked tiny next to play, even though the touch areas were the same size |
| Five styles: Circle, Rounded, Square, Outline, Plain | Personal taste |
| **White** or **Accent color** buttons on the full cover | White matches LiteDash's player |
| **Tapping outside the buttons**: Opens the player or Does nothing | A missed tap while driving no longer has to open the music app |

### Everything else

- **Text size** slider, 50% to 200%.
- When large buttons need more height, the app name hides first, then the times.
- If your settings don't fit, everything shrinks to fit and the settings screen says so.
- The settings preview shows the widget's real shape and size.
- **Randomise appearance** changes colors only and leaves your layout, buttons and text size alone.
- Separate app ID (`com.quoo.app.custom`), so it installs next to the official Quoo.

## Install

Use **Android 12 or newer**. It installs on Android 7 to 11 too, but only with the one-row layout: no full cover and no size settings.

```
adb install -r quoo-custom-v6.apk
adb shell cmd notification allow_listener com.quoo.app.custom/com.quoo.app.media.MediaNotificationListener
```

The second command gives it notification access, which is how it sees what's playing. You only need it the first time.

Then add the **QWOP** widget, make it taller, and open its widget settings.

### Settings

Layout, button style, and separate sizes for the buttons and text:

<p align="center">
  <img src="config-01.png" alt="QWOP settings: layout, button style, button sizes and text size" width="800">
</p>

Scroll down for the theme, background, text and accent colors:

<p align="center">
  <img src="config-02.png" alt="QWOP settings: theme, background, text color and accent color" width="800">
</p>

### Suggested settings for a car

| Setting | Value |
|---|---|
| Layout | Auto |
| Style | Rounded |
| Width | Full width |
| Previous / next size | 150% |
| Play / pause size | 190% |
| Tapping outside the buttons | Does nothing |

These fit a widget of about 420 x 230 dp.

## Album art

QWOP shows the cover provided by whichever app is playing:

- **Music on the device:** from the music app.
- **Music from a phone over Bluetooth:** from the phone, if both devices support sending covers.

It never looks covers up online and has no internet permission. If the player doesn't provide a cover, you get a plain color background.

## Build it yourself

You need JDK 17 or newer and the Android SDK.

```
git clone https://github.com/ovibobi/quoo
cd quoo
git checkout -b qwop 321e048
git am /path/to/quoo-button-size-v6.patch
./gradlew testDebugUnitTest assembleDebug
```

On Windows, use `.\gradlew.bat` for the last line. The APK ends up in `app/build/outputs/apk/debug/`.

Android only installs an update if it's signed with the **same key** as the installed version. If you build with a different key, uninstall the old version first. Never upload your signing key to a public repo.

## Known limits

- On the full cover, text is always white. The theme, background and text colors only apply to the Strip layout.
- Large buttons cover the lower part of the album art.
- Covers sent over Bluetooth can be low resolution, so they may look soft on a big widget.
- The new settings are in English only.

## Credits and license

- **[Quoo](https://github.com/ovibobi/quoo)** by ovibobi and contributors: the original widget, GPL-3.0-or-later.
- **[LiteDash](https://github.com/IrvingGuerra/litedash)** by Irving Guerra: the design the full cover layout follows, GPL-3.0.

Modified in December 2026. QWOP is released under the same license as Quoo, **GPL-3.0-or-later**. If you share the APK, you also have to make this modified source available.

[![Hits](https://hits.sh/github.com/honeybugserial/QWOP-Android-Car-Media-Widget-Big-Buttons.svg)](https://hits.sh/github.com/honeybugserial/QWOP-Android-Car-Media-Widget-Big-Buttons/)

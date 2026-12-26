# Keeping Up

**Your week, your pace, one shared city.** Start on a couch, get the diploma, get the job, and beat your friends to the penthouse. 1-4 players on one screen, 2-16 online.

This is an early test version (0.9.1).

[![Download the Keeping Up trailer](media/trailer.jpg)](https://github.com/squirion/keeping-up-downloads/raw/main/media/trailer.mp4)

**[Download the trailer](https://github.com/squirion/keeping-up-downloads/raw/main/media/trailer.mp4)** (59 seconds, 9 MB) or get the [1080p version](https://github.com/squirion/keeping-up-downloads/releases/download/v0.9.1/keeping-up-trailer-1080p.mp4) (47 MB).

## Download

| | File | Size |
|---|---|---|
| **Windows** | [KeepingUp-0.9.1-windows.zip](https://github.com/squirion/keeping-up-downloads/releases/download/v0.9.1/KeepingUp-0.9.1-windows.zip) | about 430 MB |
| **Mac** (macOS 11 or later, Intel or Apple silicon) | [KeepingUp-0.9.1-mac.zip](https://github.com/squirion/keeping-up-downloads/releases/download/v0.9.1/KeepingUp-0.9.1-mac.zip) | about 440 MB |
| **Android** (6.0 or later, 64-bit) | [KeepingUp-0.9.1-android.apk](https://github.com/squirion/keeping-up-downloads/releases/download/v0.9.1/KeepingUp-0.9.1-android.apk) | about 430 MB |

Everyone in an online game needs the same version. Windows, Mac and Android players can play together.

## Install

### Windows

1. Right-click the zip and choose **Extract All**. Don't run the game from inside the zip.
2. Open the `KeepingUp` folder and run `KeepingUp.exe`.
3. If Windows says it protected your PC, click **More info**, then **Run anyway**. The game isn't signed, so Windows doesn't recognise it.

### Mac

The game isn't signed by Apple, so there's a one-time setup:

1. Unzip the file and drag `KeepingUp.app` into **Applications**.
2. Open **Terminal** and run these two lines, one at a time:

   ```sh
   xattr -cr /Applications/KeepingUp.app
   codesign --force --deep --sign - /Applications/KeepingUp.app
   ```

   The first removes the download quarantine. The second signs the app locally, which Apple silicon Macs require.
3. Open the game. If macOS still blocks it, go to **System Settings > Privacy & Security** and click **Open Anyway**.

### Android

1. Open the APK on your phone.
2. If asked, allow your browser or file app to install unknown apps, then tap **Install**.

## Play together

- **Online:** one person picks **HOST ONLINE** and shares the 6-character code. Everyone else picks **JOIN ONLINE** and types it. No account needed.
- **On the couch:** pick **COUCH PLAY**. Each player presses confirm to take a seat.

| | Move | Menus | Confirm | Close | Phone | End week |
|---|---|---|---|---|---|---|
| **Keyboard, player 1** | A / D | W / S | E | Esc | P | Q |
| **Keyboard, player 2** | ← / → | ↑ / ↓ | Enter | Backspace | Right Ctrl | Right Shift |

Gamepads work too, and phones use touch controls.

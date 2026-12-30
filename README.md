# PACE Bajejer

![PACE Bajejer: all your Mac windows, in one horizontal strip](docs/gambar/social-preview.png)

[Bahasa Indonesia](README.id.md)

PACE Bajejer lines up all your Mac windows in one horizontal strip. Press a shortcut to move to the next window, and the strip slides along with you. It is free.

## What it does

- **Strip:** set the width of each column, stack up to three windows, or turn them into tabs.
- **Three modes:** free, focus (the active window stays centered, at a width you choose), and by screen.
- **Window search:** type an app name or window title. It can replace ⌘Tab.
- **Arrangements:** save a layout and reopen it with one click.
- **Displays and desktops:** each display and each desktop has its own strip.
- **Appearance:** a frame around the active window, dimmed or blurred background windows, and a plain background for screen sharing.
- **Automation:** `bajejer://` links, a Terminal command, and Raycast scripts.

## Requirements

macOS 26 or later, Apple Silicon or Intel.

## Install

1. Download the DMG from [Releases](https://github.com/ahmadrio/pace-bajejer-release/releases/latest), open it, and drag PACE Bajejer to the Applications folder.
2. Open PACE Bajejer. macOS will block it because Apple has not notarized this app. Close the message.
3. Open System Settings, Privacy & Security. Scroll to Security, then click **Open Anyway** next to PACE Bajejer.
4. Click **Open Anyway** again, and enter your Mac password if asked.
5. Follow PACE Bajejer's instructions to allow it to control windows. Without this permission, PACE Bajejer cannot move windows.

You only do steps 2 to 4 once. A guide with screenshots, in Indonesian: [www.ahmadrio.my.id/install-mac](https://www.ahmadrio.my.id/install-mac).

## Main shortcuts

| Shortcut | Action |
|---|---|
| ⌃⌥← and ⌃⌥→ | Move to the window on the left or right |
| ⌃⌥1 to ⌃⌥9 | Jump to a window |
| ⌃⌥⇧← and ⌃⌥⇧→ | Move the column |
| ⌃⌥R | Cycle width |
| ⌃⌥F | Full width |
| ⌃⌥] and ⌃⌥[ | Stack onto the left or right column |
| ⌃⌥T | Float, or return to the strip |
| ⌃⌥M | Switch mode: free, focus, by screen |
| ⌃⌥P | Pause, and return every window to its original position |

You can change every shortcut in Settings.

**Trackpad:** swipe the strip with five fingers, or hold ⌃⌥ and swipe with two. While the strip is active, five-finger gestures are not passed on to macOS. You can turn this off in Settings, Navigation.

**The menu bar icon** can be hidden in Settings, General. The strip and shortcuts keep working. To get back to Settings, open PACE Bajejer again from Spotlight or Finder.

**If a window seems lost,** press ⌃⌥P. If PACE Bajejer was force quit, open it again. It restores the original window positions before arranging the strip.

## Links, Terminal, and Raycast

`bajejer://` links can only arrange windows. They cannot close windows or quit apps, and opening an arrangement always asks you first.

```text
bajejer://next
bajejer://width/50
bajejer://mode/focus
```

For Terminal, open Settings, General, and copy the install command. Then:

```sh
bajejer help
bajejer width 50
bajejer arrangement "Work"
bajejer raycast ~/raycast-bajejer
```

The last command creates scripts for Raycast. Add the folder in Raycast under Settings, Extensions, Script Commands.

## Privacy

- PACE Bajejer does not send usage data, app names, or window titles.
- Its only internet connection is an update check to GitHub, once a day. You can turn it off in Settings, General.
- Statistics are weekly counts kept on your Mac. You can turn them off and delete them.
- Window previews and the pictures used by Smooth motion stay in memory, and only work after you allow Screen Recording.

## Uninstall

1. Click the PACE Bajejer icon in the menu bar and choose Quit, so windows return to their original positions. If the icon is hidden, open PACE Bajejer again and choose Quit PACE Bajejer on the General page.
2. Delete PACE Bajejer from the Applications folder.
3. If you installed the Terminal command, remove it with `sudo rm /usr/local/bin/bajejer`.
4. To remove its settings, delete the folder `~/Library/Application Support/Deretan`.

## Support

PACE Bajejer is free. If it helps you, you can support its development through [Saweria](https://saweria.co/pacedev) (Indonesia) or [Ko-fi](https://ko-fi.com/pacedev) (international). Donations are optional and do not unlock extra features.

## License

PACE Bajejer is free to use and share, for personal and commercial work. See [LICENSE](LICENSE).

PACE Bajejer uses [Sparkle](https://sparkle-project.org) for updates.

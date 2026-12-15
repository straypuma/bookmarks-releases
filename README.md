# Bookmarks

A native app for looking through your X bookmarks, for Mac and Windows. It keeps a copy of every bookmark on your
computer and shows them in a gallery: columns of images with the author and the post's text under each one. It sorts
them into categories and searches their text.

## Download for Mac

Get **Bookmarks-x.y.dmg** from the [latest release](https://github.com/straypuma/bookmarks-releases/releases/latest).

1. Open the DMG and drag **Bookmarks** into **Applications**.
2. Open it. The first time, macOS blocks it because it isn't notarized by Apple: go to
   **System Settings ▸ Privacy & Security**, scroll down and click **Open Anyway**. After that it opens normally.
3. Click **Import from X** and sign in on x.com. The app reads your bookmarks page and continues by itself. X allows
   about 10,000 bookmarks every 15 minutes.

**Requires** an Apple silicon Mac on macOS 15 (Sequoia) or later. The download is about 3 MB.

## Download for Windows

Get **Bookmarks-x.y-windows-setup.exe** from the
[latest release](https://github.com/straypuma/bookmarks-releases/releases/latest).

1. Open the installer. It isn't signed, so Windows may show "Windows protected your PC": click **More info ▸ Run
   anyway**. It installs for your user account and doesn't ask for an administrator.
2. Open **Bookmarks** from the Start menu, import your bookmarks and sign in on x.com.

**Requires** 64-bit Windows 10 or 11. Importing and playing videos use Microsoft's WebView2, which is part of Windows 11
and of Edge. The download is under 1 MB.

## Differences between the two

| | Mac | Windows |
|---|---|---|
| Gallery, search, categories and groups | Yes | Yes |
| New bookmarks are sorted by | their text and images | their text |
| Show Similar, which finds similar images and posts | Yes | No |
| Updates | installed by the app | the app opens the download page |

## Privacy

Your password goes to x.com only. Your bookmarks and images are stored on your computer, and sorting them happens there
too.

## Updates

Bookmarks checks for updates once a day. On the Mac it offers to install them (or **Bookmarks ▸ Check for Updates…**),
and accepts only updates signed with the release key. On Windows it shows an **Update** button that opens the download
page; running the new installer updates the app.

This repository only hosts releases; the source is private.

# SpotViewer

SpotViewer shows the spots and comments of the Dutch Usenet community Spotnet. You can search them, browse by category and save the NZB files. It works on Mac, Windows and Linux, and looks the same on all three.

**[Download the newest version](../../releases/latest)**

## What you need

- An account with a Usenet provider. Fill in its server, your user name and your password under *Settings*.
- Optional: [SABnzbd](https://sabnzbd.org), for downloading. SpotViewer shows its queue and history and finds it by itself on the same computer.
- Optional: [tinyMediaManager](https://www.tinymediamanager.org), to see which movies and episodes you already have. SpotViewer reads its lists when it is on the same computer; they stay there.

The first time, SpotViewer fetches the whole history of spots, newest first. You can use it meanwhile.

## New versions

SpotViewer looks for a new version on this page at the start and once a day. A green button appears when there is one; nothing is installed without asking. You can switch this off under *Settings*.

## Privacy

Your password is kept in the password store of your computer (on Linux without one: in a file only you can read). SpotViewer connects to your Usenet server, to SABnzbd if you use it, to this page for new versions, and to the websites that a spot takes its picture from. It sends nothing about you anywhere else.

## Made with

[OpenJDK](https://openjdk.org) and [JavaFX](https://openjfx.io) (GPL 2 with Classpath Exception), [SQLite JDBC](https://github.com/xerial/sqlite-jdbc) (Apache 2.0), [H2 MVStore](https://h2database.com) (MPL 2.0 or EPL 1.0) and emoticons from [Noto Emoji](https://github.com/googlefonts/noto-emoji). The layout and categories follow [Spotweb](https://github.com/spotweb/spotweb).

This page only has the installers.

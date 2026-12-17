<p align="center">
  <img src="docs/icon.png" width="128" alt="">
</p>

<h1 align="center">True Full Screen</h1>

<p align="center">
  Full screen on a notched MacBook, all the way to the top.<br><br>
  <a href="https://github.com/Mason363/True-Full-Screen/releases/latest/download/True-Full-Screen.zip"><b>Download</b></a>
</p>

| Before | &nbsp;After&nbsp; |
| :---: | :---: |
| ![Maps in normal full screen](docs/maps-before.webp) | ![Maps in true full screen](docs/maps-after.webp) |
| ![Wikipedia in normal full screen](docs/wikipedia-before.webp) | ![Wikipedia in true full screen](docs/wikipedia-after.webp) |
| ![GameMaker in normal full screen](docs/gamemaker-before.webp) | ![GameMaker in true full screen](docs/gamemaker-after.webp) |

Press the green button as usual, or ⌃⌘F. The menu bar and traffic lights still slide in at the top, and Mission Control, swipes and ⌘Tab work as with any full screen app.

Apps with no full screen of their own, like Photoshop, fill the screen too. ⌃⌘F, or the green button in the title bar that slides in, brings them back. Windows that can't be resized, like System Settings, keep their usual zoom.

<p align="center"><img src="docs/menu.png" width="200" alt="Menu"></p>

- **True Full Screen** turns it on or off.
- **Apps** lists open apps. Uncheck one to give it normal full screen.
- **Always in True Full Screen** lists open apps. Check one to have its windows go into true full screen as they open.
- **In Games** lets games go into true full screen too. Otherwise they keep their own.
- **Keep Ready** keeps the virtual display around, so windows go in about twice as fast.

## How

The window moves to a notch-free virtual display the size of your screen and goes full screen there. On your screen, a full screen window of the app's own takes its place, in a Space of its own, and shows that display edge to edge. Nothing runs until a window goes full screen. Inspired by [MacNotchKiller](https://github.com/DTW7607/MacNotchKiller).

## Notes

- Needs Accessibility and Screen Recording.
- macOS shows its screen-recording dot while an app is in true full screen.
- Mission Control labels the Space True Full Screen.
- A video's own full screen, from its button or its key, stays as it is: normal full screen, the video filling it.
- A game is an app that says it's one, by its category.
- Idle: 0% CPU, under 30 MB.
- Uses private macOS APIs. Tested on macOS 27.

## Build

```sh
./build.sh
```

---
title: macOS
---

### Declutter `Menu Bar`

- Siri OFF
- Spotlight OFF

### resize your Safari window to an exact 1.91:1 aspect ratio

```sh
osascript -e 'tell application "Safari" to set bounds of front window to {100, 100, 1300, 730}'
```

==PRO:== perfect `og:image` with 112px (224px) shadow:

```sh
osascript -e 'tell application "Safari" to set bounds of front window to {112, 112, 1200, 630}'
```

### Rectangle

<kbd>Opt + F</kbd>
: maximize window

---

Pressing **⌘ + Shift + .** toggles hidden files and folders on or off instantly.

---
## More

- https://gif.ski/ = https://github.com/ImageOptim/gifski/

### svg => png

```sh
brew install librsvg
rsvg-convert -h 512 logo.svg > logo.png
```

### png => ico

```sh
brew install imagemagick
magick logo.png -background none -define icon:auto-resize=48,64,256 favicon.ico
# 256 is max!
```

### Ever stuck with Google login window in Internet Accounts on #macOS?

Go to Preferences > General, set Default browser back to Safari and try again

![[Pasted image 20261210181026.png]]


<!-- GAMERS -->


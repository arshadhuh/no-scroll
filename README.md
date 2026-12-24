# No Scroll for Shorts

Keep YouTube Shorts to **one Short at a time**. The feed stops scrolling —
wheel, swipe, arrow keys, and YouTube's own up/down arrows do nothing — while
playback, seeking, comments, captions, and fullscreen keep working. Works on
desktop and mobile web (`m.youtube.com`).

| Desktop Shorts | Mobile web |
| --- | --- |
| <img src="docs/screenshots/shorts-locked.png" width="640" alt="No Scroll for Shorts active on desktop YouTube Shorts"> | <img src="docs/screenshots/shorts-mobile.png" width="200" alt="No Scroll for Shorts active on mobile web YouTube Shorts"> |

## What it does

- **Locks the feed:** blocks wheel/trackpad scroll, touch swipes, scrollbar
  drags, scroll keys, middle-click autoscroll, and the on-screen up/down
  arrows.
- **Keeps the player usable:** play/pause (`Space`), mute, volume, captions,
  fullscreen, the seek bar, comments, and the description panel.
- **Hides the Shorts menu entry:** removed from the desktop guide, the
  collapsed mini guide, and the mobile bottom bar while the extension is on.
- **Applies instantly:** toggle it from the toolbar popup; the setting syncs
  through Chrome and updates open tabs without a refresh.
- **Still lets you leave on purpose:** links, the address bar, and
  back/forward work — the lock re-engages on the new Short.

## Popup

| Lock on | Dark mode | Lock off |
| --- | --- | --- |
| <img src="docs/screenshots/popup-on.png" width="260" alt="Popup with lock on"> | <img src="docs/screenshots/popup-dark.png" width="260" alt="Popup in dark mode"> | <img src="docs/screenshots/popup-off.png" width="260" alt="Popup with lock off"> |

## Install (load unpacked)

1. Open `chrome://extensions` and turn on **Developer mode**.
2. Click **Load unpacked** and select this folder (the one with
   `manifest.json`).
3. Pin **No Scroll for Shorts** from the extensions menu.
4. Open a Short at `youtube.com/shorts/...` and refresh the tab once (tabs
   opened before installing need the content script loaded).

No build step, no dependencies, no background worker.

**On a phone:** use a Chromium browser that supports extensions (for example
Kiwi Browser or Edge Canary). Chrome for Android itself does not allow
extensions.

## Use

- Click the toolbar icon to switch **Lock Shorts scrolling** on or off. It is
  enabled by default.
- To move past the current Short, turn the lock off and scroll — or open a
  different Short from a link or the address bar.
- Turn the switch off to bring the Shorts menu entry back.

## How it works

- **CSS (`src/shorts.css`)** freezes the Shorts feed under `html.nss-active`
  and hides the nav arrows. While enabled, `html.nss-no-shorts-nav` hides the
  Shorts entries in YouTube's menus. No DOM nodes are removed, so switching
  off restores everything instantly.
- **Input guards (`src/content.js`)** cancel wheel, touch, navigation-key, and
  middle-click events in the capture phase. Editable fields, comments, player
  controls, pinch-zoom, and horizontal seek gestures are left alone.
- **Scroll guard** restores the locked Short if anything still moves the feed,
  with a short settle window after intentional navigation.
- **Player fixes:** `Space` calls the player's play/pause API, and a slim,
  seekable fallback bar appears at the bottom when the native progress bar is
  off-screen (short window or high zoom).

YouTube's DOM can change at any time; the code keeps fallbacks for each
selector (see `src/content.js`).

## Project layout

```
manifest.json     Manifest V3, storage permission, content script
src/content.js    lock engine, input guards, SPA lifecycle
src/shorts.css    scoped freeze and menu-hiding rules
src/popup.html    toolbar popup
src/popup.css     popup styling (light/dark)
src/popup.js      setting read/write
icons/            16/32/48/128 px PNG icons
docs/screenshots/ README screenshots
```

## Limitations

- A self-control aid, not a security boundary — the switch and DevTools are
  always available.
- Locks only the Shorts player; Shorts shelves on the home page and in search
  results are not hidden.
- Chromium-based browsers that allow extensions: Chrome, Edge, Brave, Opera,
  Vivaldi; Kiwi Browser or Edge Canary on mobile. Chrome for Android does not
  allow extensions.
- A YouTube redesign may require a selector update.

## Troubleshooting

- **Nothing happens on a Shorts tab:** refresh the tab after installing or
  reloading the extension, and make sure the popup switch is on.
- **Changed the code?** Reload the extension at `chrome://extensions`, then
  refresh the YouTube tab.
- **Progress bar missing?** In a short window or at high zoom, use the fallback
  bar at the bottom of the screen — click or drag it to seek.

## Privacy

Only the `storage` permission is requested. No data is collected or sent, no
network requests are made, and the content script is limited to `youtube.com`
pages; the lock itself activates only on `/shorts`.

## License

MIT — see [LICENSE](LICENSE).

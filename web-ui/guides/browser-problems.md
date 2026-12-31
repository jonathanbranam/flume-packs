---
name: browser-problems
description: Known browser and phone problems by symptom, cause and fix - zooming fields and pages, the keyboard, page height, dark mode, dead taps, drags that stop, trackpad pan, pinch and swipe, canvas, plain HTTP.
---

# Browser and phone problems

Find the symptom, then read the cause and the fix. Checked in December 2026 against the sources
linked; versions are named where they matter. **Reported** marks what rests on users' reports, not
on a specification, documentation or browser source code.

## Start with these

They prevent the most common problems:

```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
```

```css
input, textarea, select { font-size: max(16px, 1rem); }
.full-height { height: 100vh; height: 100dvh; }
.bottom-bar { padding-bottom: max(1rem, env(safe-area-inset-bottom)); }
```

With `viewport-fit=cover` the page runs under the notch and the home bar, so anything at an edge
needs its safe-area padding. If you will not add that, leave `viewport-fit=cover` out.

## Page and layout

### The page zooms in when a field gets the focus (iPhone)

- **Cause:** the field's text is smaller than 16px.
- **Fix:** 16px or more on every `input`, `textarea` and `select`.
- **Not this:** `maximum-scale=1` or `user-scalable=no`. They stop this zoom, but they can also
  stop people on Android from zooming, and fail WCAG 1.4.4. `touch-action: manipulation` does not
  help: it only turns off double-tap zoom.
- [WebKit source](https://github.com/WebKit/WebKit/blob/main/Source/WebKit/UIProcess/API/ios/WKWebViewIOS.mm),
  [W3C rule](https://www.w3.org/WAI/standards-guidelines/act/rules/b4f0c3/)

### A button in a corner is off screen on an iPhone, even after reopening

- **Cause:** Safari zoomed the page itself, not your canvas: a pinch outside the canvas, or a
  field with text under 16px getting the focus. The page is then larger than the screen and
  shifted, so a corner control ends up outside it. Safari can bring that zoom back when the page
  is opened again.
- **Fix:** in a full-screen app whose canvas has its own zoom, set `touch-action: none` on the
  app's outer element and `touch-action: pan-y` on panels that scroll, so only the canvas takes a
  pinch. Use 16px text in fields on touch screens. Pin corner controls with `position: fixed`
  and safe-area insets. Set `history.scrollRestoration = "manual"` and scroll to 0,0 on load if
  the page never scrolls.
- **To find out:** show `visualViewport.scale`, `offsetLeft` and `offsetTop` somewhere on the
  page. A scale other than 1 means the page itself is zoomed.
- Fixed and checked on a real iPhone in Safari, December 2026; the cause was not proven.
  Blocking page zoom outside the canvas is a trade against people who need to zoom; give the
  canvas its own zoom controls.
- [MDN](https://developer.mozilla.org/en-US/docs/Web/API/VisualViewport)

### The main area disappears when a side panel is hidden

- **Cause:** a CSS grid with columns like `0 1fr` (or `250px 1fr`) places its children in order.
  When the panel is `display: none` or `position: absolute`, it leaves the grid, and the main
  area moves into the first column, which is 0 wide.
- **Fix:** give the main area its column: `grid-column: 2`.
- Seen in Chromium, December 2026. A screenshot at phone size shows it at once.

### Dark mode is half done: the canvas follows the system, your own parts do not

- **Cause:** a library's stylesheet follows the system theme while yours is fixed. React Flow
  13.1, for one, sets `color-scheme: light dark` on `.react-flow` and colours with
  `light-dark()`; it has no `colorMode` prop. It obeys `data-theme="light"` or `"dark"` (or a
  `light` or `dark` class) on an ancestor.
- **Fix:** define your colours as variables for both themes, and set `data-theme` on `html`
  yourself. Give the page a System, Light and Dark switch, so testers can see both without
  changing their computer's settings.
- Read in React Flow 13.1.0's `dist/style.css`, December 2026.

### A full-height page is too tall on a phone

- **Cause:** `100vh` is the height with the browser's bars hidden, so the bottom is cut off while
  they show. `lvh` is the same.
- **Fix:** `100svh` always fits. `100dvh` follows the bars, but can resize the page as they move.
- [MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/length)

### The keyboard covers a fixed bar or the field

- **Cause:** the keyboard shrinks only the visible part of the page (the visual viewport). `dvh`
  and `position: fixed` do not notice.
- **Fix:** place the bar from `window.visualViewport` (its `height`, `offsetTop`, and `resize` and
  `scroll` events). In Chrome and Firefox on Android, `interactive-widget=resizes-content` in the
  viewport tag does it for you. Safari gets that in 27.3, in beta when this was written.
- [Chrome](https://developer.chrome.com/blog/viewport-resize-behavior)

### `env(safe-area-inset-*)` is always 0 (iPhone)

- **Cause:** `viewport-fit=cover` is missing from the viewport tag.
- **Fix:** add it, then pad everything at the edges.
- [WebKit](https://webkit.org/blog/7929/designing-websites-for-iphone-x/)

### A button stays highlighted after a tap

- **Cause:** iOS keeps `:hover` on the last thing tapped.
- **Fix:** put hover styles inside `@media (hover: hover)`. Never make hover the only way to
  reach something.
- [WebKit bug](https://bugs.webkit.org/show_bug.cgi?id=158517)

### The phone changes what is typed in a username, code or ID

- **Cause:** automatic capitals and spelling correction.
- **Fix:** `autocapitalize="none" autocorrect="off" spellcheck="false"` (in React
  `autoCapitalize`, `autoCorrect`, `spellCheck={false}`). Fields of type `email`, `url` and
  `password` already have the first two off.
- [MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/autocorrect)

## Taps and drags

### A button works with a mouse but not with a finger

- **Cause:** something calls `preventDefault()` on `touchstart`, `touchmove` or `touchend`, which
  cancels the `click` that should follow. Canvas and game libraries often do this, some of them on
  the whole window.
- **Fix:** turn off the library's window-wide touch handling, or listen to pointer events on the
  canvas and leave the buttons outside it. Cancel only the touches you handle.
- [Touch Events](https://w3c.github.io/touch-events/)

### A drag stops after a few pixels on a touch screen

- **Cause:** the browser took the touch as a scroll or zoom. You get `pointercancel` and then no
  more events. `preventDefault()` on pointer events does not stop this, and neither does pointer
  capture.
- **Fix:** set `touch-action` in CSS on the thing being dragged, before the touch starts: `none`,
  or `pan-y` to keep vertical scrolling. It does nothing on an inline element such as a `<span>`.
  Treat `pointercancel` as "undo the drag", not as a drop.
- [Pointer Events](https://w3c.github.io/pointerevents/)

### A drop target never sees the finger arrive

- **Cause:** a touch is captured by the element it started on, so other elements get no
  `pointerenter` or `pointerover`.
- **Fix:** use `document.elementFromPoint(e.clientX, e.clientY)` while dragging, or call
  `releasePointerCapture` in `pointerdown`.
- [Pointer Events](https://w3c.github.io/pointerevents/#implicit-pointer-capture)

### HTML drag and drop (`draggable`) is unreliable on touch

- **Cause:** it needs a long press where it works at all, and Firefox on Android does not support
  it. **Reported:** how it starts differs between devices.
- **Fix:** build the drag with pointer events, and offer a way without dragging.
- [Can I use](https://caniuse.com/dragndrop)

### A long press selects text or opens a menu in the middle of a drag

- **Fix:** on the dragged thing only:
  `-webkit-user-select: none; user-select: none; -webkit-touch-callout: none;`. Safari up to 27.2
  needs the prefix. Never put this on an input: on iOS it then cannot be typed in.
- [Can I use](https://caniuse.com/user-select-none)

### A right-click menu never opens on an iPhone

- **Cause:** a long press on iOS does not send `contextmenu` (**reported**, in an open WebKit bug).
- **Fix:** start a timer on `pointerdown`, and cancel it on move, `pointerup` and `pointercancel`.
  Better still, show a visible button too.
- [WebKit bug](https://bugs.webkit.org/show_bug.cgi?id=213953)

### `clientX` is undefined in a touch handler

- **Cause:** a touch event holds a list of touches. On `touchend` the lifted finger is only in
  `changedTouches`.
- **Fix:** use pointer events, which have `clientX` themselves. If you must use touch events,
  match fingers by `identifier`.
- [MDN](https://developer.mozilla.org/en-US/docs/Web/API/TouchEvent/changedTouches)

### A row you swipe to reveal an action goes wrong

- **The list will not scroll, or the swipe dies:** set `touch-action: pan-y` on the row. After
  about 5px decide whether the move is sideways or up and down, and ignore it if up and down.
- **The swipe also opens the row:** remember that the pointer moved, and ignore the next `click`.
- **The action shows through at rest:** the row on top needs a solid background.
- **The swipe deletes at once:** ask first or offer undo, and give a button that does the same.

## Wheel, pinch and swipe back

### `preventDefault()` does nothing in React's `onWheel` or `onTouchMove`

- **Cause:** React listens for `wheel`, `touchstart` and `touchmove` passively, and a passive
  listener cannot cancel. Still so in React 19.2.
- **Fix:** use a ref and `el.addEventListener('wheel', fn, { passive: false })` in an effect, and
  remove it in the cleanup.
- [React issue](https://github.com/facebook/react/issues/22794)

### A trackpad pinch zooms the whole page, not your canvas

- **Cause:** a trackpad pinch arrives as `wheel` with `ctrlKey` set, the same as Ctrl and a wheel.
- **Fix:** a non-passive `wheel` listener that calls `preventDefault()` and zooms when `ctrlKey`
  is set. Safari on a Mac also sends its own gesture events, so do not handle one pinch twice. A
  pinch on an iPhone or iPad screen sends no `wheel`: follow two pointers instead.
- [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Element/wheel_event)

### Two-finger scrolling on a trackpad zooms the canvas instead of moving it

- **Cause:** many canvas libraries zoom on every `wheel` event by default, and a two-finger
  scroll on a trackpad is a `wheel` event.
- **Fix:** pan on `wheel` without `ctrlKey` (both `deltaX` and `deltaY`), and zoom when `ctrlKey`
  is set, which is a pinch or Ctrl with the wheel. In React Flow 13.1 that is `panOnScroll` with
  `zoomOnPinch`. A mouse wheel then pans too; say that Ctrl and the wheel zooms.
- Checked on a trackpad by a person, December 2026.

### Zoom or scroll is far too fast or slow with some mice

- **Cause:** `deltaY` can be in pixels, lines or pages.
- **Fix:** check `deltaMode` and convert to pixels; limit how much one event can do. No reliable
  way exists to tell a mouse from a trackpad, so offer a setting, not a guess.
- [MDN](https://developer.mozilla.org/en-US/docs/Web/API/WheelEvent/deltaMode)

### Panning sideways goes back a page

- **Cause:** the browser's swipe-back gesture.
- **Fix:** `overscroll-behavior-x: none` on `html` works in Chrome but **not in Safari**, which
  still goes back. **Reported** for Safari on a Mac: cancel the `wheel` event in a non-passive
  listener. No CSS stops the swipe from the edge of an iPhone's screen, so keep drags away from
  the edges, and save work so that going back loses nothing.
- [Chrome](https://developer.chrome.com/blog/overscroll-behavior),
  [WebKit bug](https://bugs.webkit.org/show_bug.cgi?id=240183)

## Canvas

### A canvas looks blurry

- **Cause:** it has one pixel for each CSS pixel, and the screen has more.
- **Fix:** set `canvas.width` and `height` to the CSS size times `devicePixelRatio`, and scale the
  context by the same. Browser zoom changes that number, so do it again when it changes.
- [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Window/devicePixelRatio)

### A canvas goes blank

- **Too big:** past the browser's size limit, drawing fails with no error. The limit differs by
  browser and is lowest on phones. Draw only the part in view.
- **WebGL context lost:** the browser can take it away, for example when memory is short. Handle
  `webglcontextlost` and `webglcontextrestored`.
- [Canvas size](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/canvas),
  [WebGL](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices)

## Testing on a phone over the network

### It works on `localhost` but breaks at `http://192.168.x.x`

- **Cause:** plain HTTP is a secure context only on `localhost` and `127.x.x.x`. Elsewhere these
  are missing: `crypto.randomUUID`, `crypto.subtle`, `navigator.clipboard`, camera and microphone,
  location, motion sensors and service workers.
- **Fix:** serve the page over HTTPS for the test, or handle the missing API.
  `crypto.getRandomValues` still works.
- [MDN](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Secure_Contexts)

## Found a new one?

This guide comes from a pack, and an update overwrites edits made to the installed copy. Give the
human the symptom, cause, fix and source, so it can go into the pack. Say if it is only reported,
and check it on the real browser, not only in an emulated one.

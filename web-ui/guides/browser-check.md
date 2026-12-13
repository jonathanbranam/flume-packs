---
name: browser-check
description: How to check web work in a real browser before saying it is done - a throwaway server, phone and desktop sizes, and what only a real phone can show.
---

# Checking your work in a browser

Work that changes what a user sees is not done until you have used it in a browser. Passing tests
do not show overlapping text, a dead button or a page that is too wide.

## Use your own copy of the app

- Start your own server, on its own port, with its own data and its own login. Never use the
  human's running server or their database. The project's instructions may have a recipe.
- If the front end passes API calls on to a back end, check which one. A second front end often
  still points at the human's server.
- Stop what you started, by its process id. Never stop whatever happens to hold a port.

## Drive the browser

Use the project's own browser tool if it has one. Otherwise use `playwright-cli` if it is
installed. If there is no browser tool, or its browser is missing, ask the human to install it; do
not skip the check.

```sh
playwright-cli -s=phone open http://localhost:PORT --browser=chromium --mobile
playwright-cli -s=phone snapshot                  # the page as text, with a ref for each element
playwright-cli -s=phone click REF                 # also: fill, press, drag, hover
playwright-cli -s=phone screenshot --filename=/path/outside/the/repo/list-phone.png
playwright-cli -s=phone console warning           # errors and warnings since the page loaded
playwright-cli -s=phone requests                  # look for failed ones
playwright-cli -s=phone close

playwright-cli -s=desktop open http://localhost:PORT --browser=chromium
playwright-cli -s=desktop resize 1280 800
```

- Give phone and desktop a session each (`-s=NAME`). `resize` changes only the size: a `--mobile`
  session made 1280 wide still behaves as a touch device.
- `--browser=webkit` is the closest you can get to Safari here. It is not Safari itself.
- The tool writes a `.playwright-cli/` folder where you run it. Do not commit it.

## What to check

1. **Each thing the task asked for.** Click through it as the user would, from the start.
2. **Both sizes**, about 390 and 1280 px wide. Look for text that is cut off or overlaps, and
   for a page that scrolls sideways: `document.documentElement.scrollWidth` is more than
   `innerWidth`.
3. **Each state** of what you changed: empty, loading, error, very long text, many items, disabled.
4. **Keyboard**: Tab reaches each control, you can see where the focus is, Enter or Space works.
5. **Console and network**: no new errors, no failed requests.
6. **Reload** the page. What should be kept is kept.

Open each screenshot and look at it. Say what looks wrong, not only that the feature works.

## What this cannot show

A phone-sized browser on a computer is not a phone. It sets the size, the user agent and touch
events. Do not count on it for:

- the on-screen keyboard, and what it covers
- the browser's own bars appearing and hiding
- the notch and the home bar (safe areas)
- the browser's own gestures: scroll, pinch, swipe back, long press
- zooming in when a field gets the focus

Playwright's `touchscreen` only taps. A pan or pinch made by sending touch events from a script
runs your handlers but not the browser's own scrolling and zooming, so it can pass while a real
finger fails.

If your change touches any of these, read the guide `browser-problems`, then ask the human to try
it on a real phone. Give them the address and the exact steps, and say what you could not check.

## Putting it on the human's phone

- Serve the page on an address the phone can reach: the computer's address on the local network,
  or on a private network such as Tailscale. Bind to that one address, not to every address
  (`0.0.0.0`). A static page needs no more than `python3 -m http.server PORT --bind ADDRESS`.
- Plain HTTP on such an address is not a secure context; see `browser-problems`.
- Give the human the full address and what to try first. Leave the server running while they
  test, and stop it, by its process id, when they say they are done.
- Ask for a screenshot of anything that looks wrong, and ask what they did before it: a screenshot
  taken after zooming around looks like a different bug.
- On a page with a panel, add a small line that shows the window size, the page's scroll and
  `visualViewport.scale`. A person can read it out, and it turns a guess into a measurement.

## When WebKit will not start

Playwright downloads WebKit, but on Linux it needs system libraries that only
`playwright install-deps webkit` installs, and that needs root. If it fails, do not install them
yourself: tell the human what you could not check, and ask them to try the page on their phone.



- Wait for a condition, not for a time: `await expect(locator).toBeVisible()`, never
  `waitForTimeout`.
- Find elements as a user would, by role and label, not by CSS class.
- For screenshot comparison use `toHaveScreenshot`. It waits for the page to settle and turns
  animations off; `page.screenshot()` does neither. Make and compare the images on the same kind
  of machine, because text is drawn differently on each system.

## Reporting

Say what you did and what you saw, one line for each thing the task asked for, with the paths of
the screenshots. List what you did not check and why.

## Sources

Commands tried with playwright-cli 0.1.25, December 2026. Playwright's documentation:
[emulation](https://playwright.dev/docs/emulation),
[touch events](https://playwright.dev/docs/touch-events),
[best practices](https://playwright.dev/docs/best-practices),
[screenshots](https://playwright.dev/docs/test-snapshots). Playwright does not itself list what
emulation leaves out; that list is from experience with real phones.

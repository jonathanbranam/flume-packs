---
name: building-prototypes
description: How to build a throwaway UI prototype that lets the human try a design's open choices by hand - one switch per choice, a pure core with tests, one file, phone-ready, and how to get and record a verdict.
---

# Building prototypes for the human to try

Some design questions are settled only by trying them: how a drag should feel, what moves when
something grows, when a change should happen. Do not decide these alone, and do not ask them as
questions in words. Build a small prototype in which the human can switch between the answers
and feel the difference.

## When

- The design has two or more answers that look reasonable on paper, and the difference is in
  how it feels to use.
- Before the real build, so that the choice shapes it. A prototype is throwaway code, but keep it
  in version control and push it like any other work.

## One switch for each open choice

- Put every open choice on a panel beside the work: radio buttons for methods, sliders for
  numbers (gaps, tolerances, animation time), and a switch for *when* things happen (while
  dragging, or only on letting go).
- Start on your recommendation, and say on the panel in a few words what each choice does.
- Choices you did not think were open may turn out to matter most. Timing (while dragging or on
  letting go) can matter more than the method itself, so offer it even when you think the answer
  is clear.
- Anything that tests for "equal" in a layout needs some slack. "Lined up" at exactly the same
  pixel is never true after a few hand drags. Make the slack a slider, starting at a few pixels.
- Make each result visible: a line saying what the last edit did (how many things moved, how
  far), undo and redo, Start over, and Esc to cancel a drag.

## Build it so it can be trusted

- Keep the calculation in a pure module with no browser code, and test it: a few named cases,
  and long runs of random edits that check nothing ever overlaps or drifts. These run in seconds.
- Add a few tests with a real mouse in a headless browser: each gesture, with each method and
  timing, checked for overlaps and for undo putting everything back.
- Build it into one HTML file that opens without a server, and commit the built file with the
  source. The human can open it from anywhere.

## Make it work on a phone from the start

The human will try it on a phone too. From the first version:

- a button that hides the panel and a button on the canvas that brings it back, with the panel
  starting hidden and lying over the canvas on narrow screens;
- 16px text in fields, so the phone does not zoom in;
- a System, Light and Dark switch, if any part of the page (or a library in it) follows the
  system theme;
- trackpad two-finger scrolling that moves the canvas, and pinch that zooms it;
- a small line of numbers (window size, page scroll, zoom) for when something lands off screen.

The guide `browser-problems` has the causes and fixes; `browser-check` says how to serve the page
to the phone.

## Getting a verdict

- Give the human the address, what to try first (one diagram, one gesture), and the question:
  "which feels right, or does none?"
- Record their answer word for word in the task. Then say what you take it to mean: the default,
  what stays as an option, what is dropped.
- If they do not mention an option, ask about it. They may not have seen how it differs; show
  them where to look.
- Expect "each has its uses". Then the build should let the application choose: make the methods
  pluggable, with the preferred one as the default, rather than picking one.
- Small notes come with every try (a colour, a panel too big on a phone). Fix them in the
  prototype the same day; it keeps the human trying it.
- File what the try brings up for later (new needs, open problems) as tasks, with the human's
  words and your recommendations, so nothing waits only in a chat.

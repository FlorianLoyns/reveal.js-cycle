# Reveal - Cycle

[![reveal.js plugin](https://img.shields.io/badge/reveal.js-plugin-2C4A6E.svg)](https://revealjs.com) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Show a **closed cycle** instead of a straight line in [reveal.js](https://revealjs.com) — the nursing process, a control loop, a vicious circle. The stations advance **one at a time**, and the **whole loop stays visible** the entire time. The round counterpart to [reveal.js-sequence](https://github.com/florianloyns/reveal.js-sequence).

[![Screenshot](screenshot.svg)](https://florianloyns.github.io/reveal.js-cycle/demo.html)

**[Live demo](https://florianloyns.github.io/reveal.js-cycle/demo.html)**

## Why

Some processes do not end — they return. A straight line drawn from start to finish says the opposite of what the nursing process, the cardiac cycle or a PDCA loop actually mean, and bending a bar back onto itself with one long arrow always looks like an afterthought.

A bullet list has the same problem the sequence plugin was built to fix, plus one more: it hides the shape. That these six steps *form a circle* — that evaluation feeds back into assessment — is the whole point, and a list cannot show it. Cycle draws the ring properly: the stations sit evenly on the circle, the arrows follow the arc, and the closed loop is on screen while you talk through it one station at a time.

## Installation

**Requires** reveal.js 4.2 or newer. Tested with reveal.js 5.x.

Copy the `cycle` folder into your reveal.js `plugin/` folder — or install from npm.

```console
npm install reveal.js-cycle
```

## Setup

```html
<script src="dist/reveal.js"></script>
<script src="plugin/cycle/cycle.js"></script>
<script>
  Reveal.initialize({ plugins: [ RevealCycle ] });
</script>
```

**As a module**

```html
<script type="module">
  import Reveal from './dist/reveal.esm.js';
  import RevealCycle from './plugin/cycle/cycle.esm.js';
  Reveal.initialize({ plugins: [ RevealCycle ] });
</script>
```

## Usage

Write the stations. The plugin places them on the ring and draws the arrows.

```html
<div class="cycle" data-label="The nursing process"
     data-kick="the"
     data-sub="six phases · one circle"
     data-loop="a goal that is met becomes a resource">
  <div class="step"><div class="t">Assess</div><div class="d">What is going on?</div></div>
  <div class="step"><div class="t">Diagnose</div><div class="d">Problems &amp; resources</div></div>
  <div class="step"><div class="t">Set goals</div><div class="d">Where to?</div></div>
  <div class="step"><div class="t">Plan</div><div class="d">Who, what, how?</div></div>
  <div class="step"><div class="t">Implement</div><div class="d">As planned</div></div>
  <div class="step"><div class="t">Evaluate</div><div class="d">Did it work?</div></div>
</div>
```

The whole circle is on screen when the slide opens; each further station is a **native reveal fragment**. So the arrow keys, the remote, the speaker view, the URL fragment index and printing all behave exactly as they do everywhere else in your deck — the plugin adds no navigation of its own.

Same conventions as reveal.js-sequence: the title is `.t` (or an `h3`/`h4`/`h5`, or `data-title`), the lead question is `.d` (or simply everything else in the step). Three to eight stations work well.

| Part | Written as | Required |
|---|---|---|
| Station title | `.t`, or `h3`/`h4`/`h5`, or `data-title` | no |
| Lead question | `.d`, or simply everything else in the step | no |
| Hub label | `data-label` on the cycle — break long words with `&shy;` | no |
| Kicker | `data-kick` — a small line above the label | no |
| Sub-line | `data-sub` — a small line below the label | no |
| Return note | `data-loop` — shown under the circle when the bottom is free | no |
| Start angle | `data-start` — where station 1 sits (default `-90`, top) | no |

## Modes

Set `data-mode` on the cycle:

- **focus** (default) — the whole circle is there at once (that is the statement: *it is a circle*), and each click highlights the next station while the others rest. For talking through it step by step.
- **build** — the stations appear one after another and the arrows grow with them. For building tension and for control loops.
- **static** — everything at once, no stepping. For an overview or a handout.

Whichever mode, printing and the overview always show the full circle: a handout with one visible station would be worthless.

## Configuration

```js
Reveal.initialize({
  cycle: {
    accent: '#2C4A6E',   // the station dots
    active: '#203A58',   // the highlighted dot in focus mode
    deep:   '#1E3452',   // the hub label
    muted:  '#5A6A75',   // kicker, sub-line and lead questions
    line:   '#C7D2E0',   // faint guides
    flow:   '#AEBECF'    // the arrows on the arc
  },
  plugins: [ RevealCycle ]
});
```

`data-mode` on a cycle beats the global setting.

## Notes

Deliberately quiet, and sized to sit next to [reveal.js-hotspot](https://github.com/florianloyns/reveal.js-hotspot) and reveal.js-sequence as one system: the same dots, the same restrained type, no boxes and no coloured fills. Keep hub labels short (`Nursing process`, `PDCA`, `Baroreflex`); very long words are shrunk automatically until they fit, but a short label with `&shy;` at the intended break point looks nicer.

Respects `prefers-reduced-motion`. Without JavaScript the stations are plain readable blocks, so nothing is lost. Brand-free, no dependencies — its own CSS is included, no theme required.

## Changelog

**1.1.1** — Colours aligned with the plugin family: the default `muted` grey is now `#5A6A75` (was `#6B7B7B`), the same secondary-text grey as Quiz and Sequence — a touch darker and easier to read.

**1.1.0** — Print detection unified across the plugin family: every print rule now applies both in the browser print dialog and in reveal’s `?print-pdf` view, so the on-screen preview looks like the PDF; the print view is recognised the same way everywhere (`?print-pdf` or `view: 'print'`). Station texts, hub and loop note print in the shared type scale (`--print-*`; nothing below 16 px apart from numbers and the kicker).

**1.0.1** — In print the station dots keep only their white ring; the soft shadow ended up as a grey box in many PDF viewers and printers.

**1.0.0** — initial release.

## Imprint

Responsible: Florian Loyns — [imprint & privacy notice](https://florianloyns.com/Impressum/) (German)

## License

MIT — see [LICENSE](LICENSE). Built for [reveal.js](https://revealjs.com) by Hakim El Hattab.

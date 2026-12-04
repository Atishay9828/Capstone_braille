# Braillix classroom app

The teacher can type, write or photograph a lesson, review the recognition result, and
present it as virtual Braille and speech. The app can work offline after its assets are cached.

**Live app:** https://braillix.vercel.app  
**Upstream:** [SHV27/braillix](https://github.com/SHV27/braillix) ([submitted revision](https://github.com/SHV27/braillix/commit/5206eab82770f22389fa305010f2a17b7466ddac))

> The app's USB and Wi-Fi pod transports were exercised against a virtual pod, not the current
> tactile prototype. The physical cell was demonstrated separately with [Mridul's mechanism
> simulator](https://mridulnegi2005.github.io/Capstone/) over USB. See the
> [capstone status](../README.md#what-works-as-of-5-december-2026) before connecting hardware.

## The team

Braillix is a capstone project built by:

- **Shaurya Verma** — Software
- **Harshita** — Software
- **Aniket** — Software
- **Atishay** — Hardware
- **Mridul** — Hardware

## What it looks like

<p align="center">
  <img src="docs/shots/board-hero.jpeg" alt="The blackboard on a laptop: a class 11–12 lesson standing as typeset chalk — the combinations formula, the whole binomial theorem, Bayes' theorem, integration by parts — with the amber marker on the current line, the braille cell below, and the full senior symbol vocabulary visible on the rail" width="900">
</p>

<p align="center">
  <img src="docs/shots/ink-hero.jpeg" alt="Writing on the board: hand-drawn chalk strokes on the board's next line, the recognised reading landed in the tray box with its print preview, the green braille verdict underneath, and an honest warning that the line stops mid-expression" width="900">
</p>

<p align="center">
  <img src="docs/shots/coverage-proof.jpeg" alt="The Help drawer proving the software curriculum check showing 232 translated and read-back cases across 27 topics" width="900">
</p>

The same blackboard, studio-grade at every size — a tablet held in class, and a phone held
sideways:

<p align="center">
  <img src="docs/shots/tablet-hero.jpeg" alt="The same senior lesson on a tablet: every line with its correct and rub-out tools always visible, all 48 symbol keys in three rows, the cells and the chalk tray" width="440">
  &nbsp;
  <img src="docs/shots/phone-landscape-hero.jpeg" alt="A phone held sideways: the board line, the cells, a sliding symbol rail and the writing hand all on one 390-pixel-tall screen" width="440">
</p>

<p align="center">
  <img src="docs/shots/mirror-two-pods.jpeg" alt="Two virtual pods mirroring the same lesson in the emulator" width="900">
</p>

## What a lesson looks like

The whole app is one surface: the lesson standing on the board as typeset chalk, the cells
beneath it, and a chalk tray with every symbol a school line needs always on screen.

1. **Write it — like chalk.** Press the pencil and the board's next line becomes a writing
   surface. Write a step with a finger, stylus or mouse; the moment the hand pauses, the
   on-device recogniser reads it into the box below, with a print preview and a braille
   verdict to check. One press puts it on the board — and the teacher's own handwriting
   stays faintly behind the typeset line.
2. **Type it — like a message.** `2x + 3 = 11`, `sqrt(144)`, `1/2`, or a full Hindi question
   like `दो संख्याओं का योग 12 है` — Enter puts it on the board, on the cells, and in the
   room aloud. Here, the cells are virtual. The print preview and the dots track every keystroke.
3. **Photograph it.** The camera grip reads an equation photo, or a full textbook question
   part by part — words by Tesseract (English + Hindi), maths by a 76 MB on-device formula
   model. Everything is read **on the laptop**, offline; nothing leaves the room.
4. **Navigate the lesson.** Use PageUp/PageDown or the on-screen controls to page through
   a line and move to the next one. Physical-style buttons and multi-pod mirrors were tested
   with the virtual pod.

## Software verification

- Recognised input is reviewed before it enters the lesson. Low-confidence regions are flagged
  and the app shows a literal Braille fallback when it cannot translate an expression.
- The 4 December rerun passed **727/727 unit tests**, including **232 curriculum translation
  and readback cases across 27 topics**. Help → “Prove the syllabus” runs those curriculum
  cases in the browser; see [the example outputs](docs/ACCURACY.md).
- **101/101 browser journeys** were recorded in August. The archived recognition timings
  (~64 s cold and ~1.25 s after warm-up) compare two loading conditions on the test setup,
  not a controlled OCR benchmark. These checks do not establish reader-validated accuracy.

## The codes

Mathematics is **Nemeth** (the code Indian maths braille derives from); surrounding words
are **Grade-1 literary braille** in English and **Bharati Braille** for Hindi — one line can
carry all of them, with the boundary indicators emitted by the translator. Sources for both
tables are cited inline in `app/src/core/`.

## Simulator and pod interfaces

The app supports a virtual display, Web Serial and HTTP pod transports. `npm run pod`
starts a virtual pod for exercising connection discovery, buttons and multiple displays.
The app's configurable bit mapping is only part of the physical integration: the demonstrated
cell also needs a different command format. The app-to-cell link has not been verified.

## Run it

```bash
npm install          # also copies SRE + tesseract assets into app/public
npm run fetch:model  # once: the 76 MB on-device formula model
node tools/fetch-tesseract-langs.mjs   # once: eng+hin word reading (3 MB)
npm run dev          # http://localhost:5173
npm run verify       # typecheck · lint · 727 unit tests · 101 e2e journeys + screenshots
npm run pod          # a virtual brain pod on :8080 — connect from the Device screen
```

Everything is self-hosted: fonts, Nemeth tables, both recognition engines. After the first
visit the service worker keeps the whole app working with the Wi-Fi unplugged.

## The evidence trail

- `docs/REPORT.md` — the full project report source: problem statement, stack, architecture,
  models, measured results, honest limitations
- `docs/ACCURACY.md` — all 232 curriculum lines with their braille and read-back verdicts
- `docs/PROTOCOL.md` — the hardware wire protocol, matched by `tools/virtual-pod`
- `ARCHITECTURE.md` — state authority, choke points, failure modes, stack lock
- `docs/shots/` — what it actually looks like, captured from the live site

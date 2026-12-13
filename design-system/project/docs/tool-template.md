# Every tool's template: Start over, About with links, How it works

Approved by Martin on the design canvas on 2026-12-13 (https://claude.ai/artifact/1jqGGMp1XRVLqvVdkxjnWe) and built into the demonstrator hub's `@spatialtimber/ui` (commit bdd5590), the code of record. This page describes what the package implements; the design system artifact shows each part as a card.

## Start over

- One header button, "Start over", after the engine state; a hairline divider follows it.
- It returns the tool to its opening state: what a visitor sees when the tool first loads, with the start example in place, selections, panels and the undo history cleared, and the engine left running. Each tool supplies its own reset (`onStartOver`); there is no shared endpoint and the launcher resets nothing (Restart A).
- While there is work to lose, the button asks first in a small popover under it: "Start over?", one sentence on what will be lost (`startOverAsk`), and two buttons, "Keep working" (secondary) and "Start over" (primary). With nothing to lose it starts over at once.
- Afterwards a short note, "Started over", shows for 2.6 s.

## About

- One compact sheet that fits a 1440 × 900 screen without a scrollbar.
- On top: the tool's name, the project's title, and a card for the tool with its lead author, co-authors and the tool's own links.
- Below, four folds, one open at a time, the first open: Project links, Research team, Project, Funding. The project page is a line in Project links.
- At the foot: the funder logos, Zukunft Bau first, then the ministry; Close; the version.
- People are named here and nowhere else.

## Links and QR codes

- A link line: its kind (Paper, Code, Model, Website, Rules, Data), its title, and its state or a QR button. A link has the state live, in press, submitted, coming or reference.
- A link without a real address stays "coming", shows its placeholder address and has no QR. Real addresses come from Martin only. Papers are named once published.
- The QR button of a live link shows the code over the whole About sheet: the link's kind and title, the code black on white (also in the dark theme, quiet zone 4 modules), "Point your phone's camera at the code", the address. A click anywhere or Escape goes back; "Back to About" stays at the top.
- The codes are made by the package itself (byte mode, error correction level M, versions 1 to 10, up to 213 bytes).

## How it works

- A header button "How it works" (book icon) opens a page over the tool; Escape, a click outside or "Back to the app" closes it. Not on the launcher.
- Each tool fills one content format (`HowItWorks`): a headline, the kind of engine (Learned model, Rule engine, Procedure or Collection), and seven sections with a numbered side index:
- 1 What it does: one paragraph, what you do, what you get, how fast.
- 2 Inputs and outputs: a diagram, inputs left, the engine in the middle, outputs right.
- 3 How it works: three to five steps as boxes in a row, the last one the key step, each step's text under it.
- 4 Where it comes from: the facts as a plain row of value and label between vertical hairlines, then a paragraph (training, rule source, method or collection).
- 5 How to read the result: a figure on the canvas grid with its scale bar and colour legend inside, and the points to read it by.
- 6 Limits: honest, one per line.
- 7 Sources and links: the link lines, as on About.
- The page ends with "The people behind this tool are named on About."
- Type: Inter only, the headline upright; bullets are small dots.

## The diagram language E4: technical line, curved and open

- Boxes are square cornered, drawn in one line weight (1 px, ink-2, never scaled), filled with the paper colour.
- A box holds a title (14 px, 600) and a detail line (12 px, grey); a part box adds its attributes under a rule.
- One element per diagram is the key: outlined in clay (1.6 px), its title 16 px. Nothing else is coloured.
- Links are thin lines; where they change height they curve (a smooth S), never a corner.
- Arrowheads are open: two short line strokes, never a filled triangle.
- Labels on links are small grey text (11 px, 500) beside the line, without a box.
- Shapes: box (a step or a thing), pill (a start or an end), decision (a diamond), part (a box with attributes, for structures). Flowcharts and structures use the same parts.
- The engine box in an inputs and outputs diagram is sized to its content (about a quarter of the width, 72 px high), not larger than the boxes around it.
- Labels above the columns ("In", the engine kind, "Out") in 12 px grey.
- A reading figure sits on the canvas grid (10 px cells, a stronger line every 40 px), square, with the scale bar at bottom left and the ramp legend at bottom right, both inside the figure.

## In code

`AppShell` and `AppHeader` take `onStartOver`, `startOverAsk`, `links` and `how`. The parts are exported as `HowItWorksPage`, `Diagram`, `IoDiagram`, `StepDiagram`, `HowFigure`, `QrCode`, `PROJECT_LINKS` and `linkAddress`, with the types `HowItWorks`, `Link`, `DiagramNode` and `DiagramEdge`. A filled example for the Structure Check is in the hub's `ui/gallery/template.tsx`.

# What's new in Pen Ink

Newest first. Updates arrive through **Settings → Community plugins → Check for updates**.

## 1.19.0

- **Ink stays on the words you drew it on**, even where the lines wrap differently. Highlight a phrase on your iPad
  and open the note on your phone or in a narrower pane: the highlight is on the same words, split into one band per
  line if they now wrap. Underlines, circles and notes written right next to the text follow it the same way. Ink
  farther out in the margin stays where you put it, and ink you drew before this update shows as it always has.
  Your ink's saved points never change, so devices don't rewrite each other's files. Thanks to
  [@ilovingjny](https://github.com/ilovingjny) for reporting this ([#1](https://github.com/zhuff99/pen-ink/issues/1))
  and contributing it ([#3](https://github.com/zhuff99/pen-ink/pull/3)).

## 1.18.2

- While you drag the toolbar across the note, its color card and favorites now switch to the open side as it moves,
  instead of being carried off screen until you let go. Thanks to [@ilovingjny](https://github.com/ilovingjny) for
  spotting this and contributing the fix ([#2](https://github.com/zhuff99/pen-ink/pull/2)).

## 1.18.1

- The Pencil draws over links again. On an iPad, pressing on a link could start dragging the link instead of drawing,
  so a table full of links couldn't be marked up. While you mark up, links and images can't be dragged.
- Better palm rejection: a palm resting on a link, or any touch while you're writing, no longer opens the link and
  jumps to another note.
- No more red laser dot stuck in the top-left corner when you aren't using the laser.
- Ink drawn beside a table shows again. Obsidian lets table blocks scroll sideways, which hid any ink outside the
  table's edges (it was saved, just never shown). Tables that fit the page now let ink spill past their edges; for a
  table too wide for the page, ink started beside it goes to the paragraph next to it so it stays visible.
- Marking up now ends when you switch the pane to another note or to editing. Left running, coming back to the note
  could leave the Pencil scrolling and selecting text instead of drawing until you turned markup off and on.

## 1.18.0

- **Letters keep their shape when you lift the pen.** Sharp turns, like the bottom of an R's stem or the corner of an
  L, were rounded off when a stroke was finished, so a stem that doubled back came out about a third shorter. Lines
  now go all the way into their corners. This also fixes writing you've already done.
- **Ink stays editable after moving notes**, including when the move happened on another device and arrived through
  Sync: drawings that showed but couldn't be erased or selected work again, and ink that Sync moves into place shows
  up right away.
- **A clearer folder name.** New vaults keep drawings in a **Pen Ink drawings** folder, so nobody deletes it by
  mistake. Vaults that already have drawings in an `Annotations` folder keep using it (a folder by that name with
  your own notes in it is left alone). Changing the folder in settings and tapping **Move** now moves your drawings
  there for you, merging any that are already there; other devices follow along.
- When Sync delivers a moved note's drawing twice, the copies are merged instead of doubling every stroke.

## 1.17.0

- **Hide or show ink.** A command that hides every drawing so you can read the clean note, without deleting anything.
  Run it again to bring the ink back (marking up or restarting Obsidian shows it too).
- **Select all ink on screen.** A command (or Cmd/Ctrl + A while marking up) that selects every drawing on the page,
  ready to move, restyle, copy or delete. In long notes, Obsidian only keeps the part near the screen loaded, so it
  picks the ink there.
- **Tool-shaped pointer** with a mouse or trackpad: the pen is a pencil and the highlighter a chunky highlighter,
  each in its current color, with the tip right where the ink lands. The eraser is a pink eraser, still with its size
  ring. Select shows a normal arrow.

**Fixed**

- Drawing with a finger: a quick tap now presses what's under it (a link, a checkbox) instead of leaving a dot, and
  the first finger of a pinch or two-finger tap no longer draws, erases or clears your selection.
- A two-finger tap undoes even when both fingers land at the same moment.
- A system swipe (like Android's back gesture) no longer leaves half a stroke behind.
- With finger drawing on a tablet, a palm that touches first no longer leaves a mark, and the pen's first stroke
  isn't lost. An accidental second touch no longer throws away a long stroke.
- The eraser ring no longer stays on screen after erasing with a finger.
- The toolbar re-fits when the zoom or paste button appears, and opens its cards toward the open side after you
  move it.
- Cmd/Ctrl + C, X, V and A also work in popout windows, and no longer act behind a dialog or while another part of
  Obsidian has focus.
- Renaming a note right as its ink loads no longer leaves the ink invisible until a restart.
- Edits are only followed in the note you're working in, so two devices with the same note open can't move the same
  ink twice.
- "Bring back hidden ink" is now called "Bring back ink from rewritten paragraphs", so it isn't mixed up with "Hide
  or show ink".

## 1.16.1

- On phones, the toolbar no longer hides under Obsidian's floating buttons (the sidebar button at the top and the
  bar at the bottom). It now sits between them, so every button can be tapped.
- A shorter toolbar on phones: your favorites fold into a star button that pops them out, and the buttons are a
  little smaller. On any screen where the toolbar is too long, it does the same instead of wrapping into a second
  column.
- With the hand on, a favorite no longer also shows as active.

## 1.16.0

- **Draw with a finger.** No stylus needed: on phones one finger draws, and two fingers scroll and pinch to zoom. A
  two-finger tap still undoes. Tap the **hand** in the toolbar to scroll with one finger; tap a tool to draw again. Turn it on for tablets in **Settings → Pen Ink → Draw with finger**. A pen always
  draws, and once you use one, fingers go back to scrolling (so your palm can rest) until you tap Done.

## 1.15.0

- **Ink follows your edits.** Fix a typo or add a sentence to a paragraph and its ink stays on it. Before, any change
  to a paragraph's text hid its ink.
- **Bring back hidden ink.** Rewrite or delete a paragraph and Pen Ink tells you its ink is hidden, with a button to
  bring it back: it appears in the middle of the screen, selected, ready to drag into place or delete. For edits made
  outside Obsidian, run **Pen Ink: Bring back hidden ink** from the command palette. Undo puts it back into hiding.

## 1.14.1

- The eraser now reaches every part of a drawing. Ink that hung over a neighboring paragraph (like a circle around a
  word near a paragraph's edge, or ink drawn in blank space) could only be erased from the part over its own
  paragraph, so some drawings took a lot of scrubbing to remove.
- Safer saving: if a save fails (for example while a cloud drive has the file locked), Pen Ink retries, and the next
  save no longer loses the newest strokes.
- Two devices editing the same note can no longer get stuck re-saving the same ink back and forth.
- Renaming a note to a name that still had an old ink file keeps both drawings (the old file goes to the trash).
- Identical-paragraph fix from 1.14.0: the Properties block and lines inside other blocks no longer count, so ink on a
  horizontal rule or a short paragraph stays where it was drawn.
- A turned ellipse that's turned back to level no longer stays slightly tilted, and turned ellipses keep their
  outline and fill lined up on any screen width.
- With the laser pointer picked, a pen's side button now erases properly, and it no longer opens a right-click menu.
- Moving a note to a new window while marking up ends the session cleanly.
- Fixed an error at the start of drawing a sketchy shape with round edges.

## 1.14.0

**New**

- **Resize and rotate.** In Select, drag a corner to resize a drawing (it keeps its proportions and its lines thicken
  or thin with it), or turn it with the round knob under the selection. It settles on 0°, 45°, 90° and so on when
  you're close.
- **Copy, cut and paste ink**, within a note or into another one. Copy is in the selection menu; a Paste button
  appears in the toolbar while there's something to paste. On a Mac, Cmd/Ctrl + C, X and V work too.
- **Four new shapes:** diamond, pentagon, hexagon and star, with fill, sketchy lines and round corners like the rest.
- **Pen eraser end and side button.** With an S Pen, Surface or Wacom pen, the eraser end or a held side button
  erases without switching tools.
- **Export to PDF and printing keep your ink.** The toolbar and selection box stay off the page.

**Fixed**

- Saving now merges ink changed on another device instead of overwriting it, and never saves over an ink file that's
  still syncing.
- Ink that syncs in while a note is already open now shows up.
- Undo and redo only affect the note you're in.
- Two identical paragraphs (like two `---` lines) no longer share the same ink.
- Highlights no longer disappear when you export or print from the dark theme.
- Renaming a note right after drawing keeps its ink together.
- Updating or turning the plugin off and on no longer leaves open notes where new strokes don't stick.
- The selection's opacity slider can no longer change a drawing you've already deselected.

## 1.12.2

- You can start drawing anywhere on a note, including over the title and the Properties area at the top.
- Smoother sketchy rounded shapes.
- The selection's Style card moves beside the selection when there's no room above or below it.

## 1.12.1

First release in the community plugin directory.

- Fingers scroll and pinch to zoom reliably while marking up, including right after a zoom.

## Before the first release

- **Pinch to zoom** while marking up, up to 4×, with ink always saved at its real size.
- **Excalidraw-style shapes:** rectangle, ellipse, triangle, line and arrow, with fill, sloppiness, round edges and
  opacity, plus restyle, duplicate and layer order for selections.
- **Dashed and dotted lines, a laser pointer**, and support for pens beyond the Apple Pencil.
- **Select**: loop around ink to move, recolor or delete it.
- **Fountain pen, smoothing, hold to straighten, favorites** and a smarter eraser with a partial mode.
- **A movable toolbar** that docks as a column or a row.
- Long strokes stay fast, circles are truly round, and the ink folder is a setting.

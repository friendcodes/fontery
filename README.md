# Fontery

**Turn your handwriting into a real font.**

Fontery is one offline HTML file that lets you write each character with an Apple Pencil, finger or mouse, then download the result as a TrueType (`.ttf`) font that you can install and type with in any app. It also opens an existing `.ttf`, lets you edit it with the pen and eraser, and exports it again. The interface uses an elegant serif typeface throughout, with smooth liquid gradients that drift in the background.

Open [`index.html`](index.html) in a browser to start. Everything runs locally in that one file.

## How to use it

1. Open `index.html` in a browser. No server, build step or internet connection is needed. It works from a local file, so you can copy it to an iPad and open it in Safari, or host it anywhere as a static page.
2. Type a name for your font and tap **Start writing**.
3. Write each character on the paper. Faint guide lines (ascender, cap height, x height, baseline, descender) and a ghost letter show where strokes belong.
4. Watch the check pill under the paper. It tells you when a character looks good, or what is wrong: empty, too small, one tap, touching the paper edge, too wide, or past the guide lines.
5. When all 94 required characters are written, tap **Preview & export**. Check the live preview, adjust ink weight, letter spacing and slant, then tap **Download font** for the `.ttf`.
6. On iPad, install the font with a font app such as iFont or AnyFont. The export panel lists the steps. On a Mac or Windows computer, open the `.ttf` and choose Install.

## What you can write

- **Required set (94 characters):** A to Z, a to z, 0 to 9 and 32 punctuation marks. The export unlocks when all 94 are done.
- **Optional Math tab:** Greek letters, operators (`− ≠ ≈ ≤ ≥ ≡ ∝ ∞ √ ∂ ∇ ∑ ∏ ∫`), set symbols (`∈ ∉ ⊂ ⊃ ⊆ ⊇ ∪ ∩ ∅ ℝ ℕ ℤ ℚ ℂ`), logic and arrows (`∀ ∃ ∧ ∨ ⇒ ⇔ → ← ↔`), fractions and powers.
- **Optional Extras tab:** currency signs, quotes, dashes, `© ® ° ± × ÷ • … ¡ ¿`.
- Optional characters are included in the exported font only if you write them.

## Editing and tools

- **Pen:** write naturally. On an Apple Pencil, stroke width follows pressure gently and never drops to a hairline. The stroke you see while drawing is exactly the stroke that is saved.
- **Eraser:** rub over ink to cut it, or over an imported letter to cut its outline. Undo puts it back.
- **Undo and Clear:** work per character, up to 30 steps.
- **Tap a tile** in the sidebar to jump to a character. Tiles show a tick when written, or `!` when a check failed. Tap a warning chip in the export panel to jump straight to that character.
- **Shortcuts:** `←` and `→` for previous and next character, `E` for eraser, `P` for pen, `Ctrl/⌘+Z` for undo, `Esc` to close the export panel.

## Import and export

- **Import a `.ttf`:** reads the outlines in the font and puts them on the paper so you can trace over them, erase parts, add ink strokes and export a new font. Matching characters are replaced; others stay. Composite glyphs and curved outlines are supported. `.otf` (CFF) and `.ttc` files are not supported, and the app says so clearly.
- **Export the font:** a standard `.ttf` with 94 required characters, any optional characters you wrote, a space, and proper Unicode maps for Latin, punctuation, Greek, math and extras.
- **Save editable project (.json):** a `.fontery.json` file with all your strokes and imported outlines. Import it later to keep editing. Projects saved earlier with the `.inkfont.json` extension still import.
- **Backup file:** the sidebar has the same project download, so you can keep a copy off the device.

## Autosave and privacy

- Your work saves automatically to this browser's local storage a moment after every change, and again when you switch tabs or close the page.
- The previous good save is kept as a rolling backup. If the main save is missing or damaged, Fontery restores the backup and tells you. The sidebar's **Restore backup** link is there whenever a backup exists.
- Autosave can fail in private windows or when storage is full. The sidebar then says so, and you should use **Backup file**.
- **Start over** erases all letters on this device. Download a backup first if you want to keep them.
- Everything stays on your device. There are no accounts, trackers, network calls or external files.

## Tips for clean results

- Write capitals between the cap height line and the baseline, and lowercase between the x height line and the baseline. Descenders (`g j p q y`) may go to the descender line.
- Keep strokes away from the paper edge. A stroke that touches the edge is flagged because it may be cut off.
- Don't draw too small. Characters smaller than about 54 design units are flagged (small punctuation is allowed to be smaller).
- Use the **Guide** switch to hide the ghost letter and lines once you are comfortable.
- Download the font and install it to check spacing and shape in a real app. The preview in the browser is a good guide, but the installed file is the final check.

## Technical notes

- One HTML file: embedded CSS and JavaScript, no dependencies, no build step.
- The TrueType writer builds the font tables in the browser (`glyf`, `loca`, `cmap` formats 4 and 12, `head`, `hhea`, `hmtx`, `maxp`, `name`, `OS/2`, `post`) with valid checksums. The preview loads the same bytes through the browser's font engine.
- The `.ttf` importer reads the font tables, flattens quadratic curves, resolves composite glyphs, and scales outlines to Fontery's vertical space so imported letters fit the paper and guides.
- Ink strokes are turned into smooth outlines with a width that changes with pressure. Imported vector outlines are edited by rasterising, cutting with eraser circles, tracing the new borders and simplifying the result.
- Motion uses only CSS transforms, opacity and gradients, and it turns off for visitors who ask for reduced motion in their system settings.
- Drafts are stored under local storage keys `fontery.draft.v1` and `fontery.draft.v1.bak`. Drafts from before the rename (`inkfont.draft.v1`) open automatically and move to the new keys on the next save.

## Known limits

- `.otf` fonts with CFF outlines and `.ttc` collections cannot be imported. Convert them to `.ttf` first.
- Importing a font replaces its characters with the imported outlines; there is no merge choice for each character.
- The app has been tested in desktop Chromium with scripted pointer input (pen, mouse, touch, palm rejection) and with real TrueType fonts. It has not been tested on a real iPad with an Apple Pencil, so pressure feel and palm rejection on hardware are unconfirmed. The font install steps follow the usual iPadOS flow with font apps and are not verified here.

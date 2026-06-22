# Vault Dashboard — Feature Backlog

Ranked by effort-to-impact ratio. Top = lowest effort, highest return.

---

## Tier 1 — Quick wins (hours, high daily value)

### 1. Word + character count in editor footer
**Why:** Already have the textarea value — just count it. Obsidian shows this at the bottom of every file. Useful at a glance when writing or checking paper length.
**How:** Add a live counter in the `.ef2` footer bar that updates on `onInput`.

---

### 2. Recent files list
**Why:** One localStorage array, zero backend. Fastest way back to what you were just working on.
**How:** Push file ID to `recentFiles[]` in LS on every `openEditor()` call. Show as a "Recent" section in the sidebar or a dropdown.

---

### 3. Pin / Star cards
**Why:** Zero backend. Persist a `Set` of pinned file IDs in localStorage. Pinned files float to the top of the card view regardless of sort.
**How:** Add a ⭐ icon to each card. Toggle pin state. Add "Pinned" filter chip.

---

### 4. Reading mode in editor
**Why:** One toggle button. Hides the raw markdown pane, makes the preview full-width. Essential for reading long papers without the distraction of the textarea.
**How:** Toggle a CSS class on `.eb` that hides `.ep:first-child`. Button in editor header.

---

### 5. Breadcrumb in editor header
**Why:** We already have `d.folderPath` and `d.filename`. Making the path segments clickable (navigate to that section) is a few lines. Better orientation when jumping between files.
**How:** Replace the static filename `#ef` with a rendered `Folder / Subfolder / Filename` where each segment calls `go()`.

---

### 6. Keyboard shortcuts
**Why:** Most shortcuts are halfway there. Filling in the gaps (Cmd+P for quick open, Cmd+S for save, Cmd+W to close editor) is just event listener additions.
**Current:** Esc closes editor. Backspace removes selected graph node.
**Add:** Cmd+P → quick file switcher, Cmd+S → save file, Cmd+F → search within open file, `[` / `]` → back/forward nav.

---

### 7. Quick file switcher (Cmd+P)
**Why:** Type a few letters, jump to any file. The most-used power feature in every text editor. All files are already in `S.files` — this is just a fuzzy-filtered list in a modal.
**How:** Modal overlay, text input, filtered list of file titles, keyboard arrow nav, Enter opens. Exact same pattern as the graph search.

---

## Tier 2 — Medium effort, high value (days)

### 8. Auto wikilink edges in graph
**Why:** Your papers already reference each other with `[[file name]]` links. Parsing these and drawing them as graph edges automatically would make the web view far richer without any manual connection drawing.
**How:** During `loadFiles()`, scan each file's content for `[[...]]` patterns. For each match, find the matching file in `S.files` by title or filename. Push auto-edges into a separate `G.wikiEdges` array. Render them in a different style (dashed?). Manual edges override/supplement.

---

### 9. Backlinks panel
**Why:** Obsidian's signature feature. Every file shows which other files link to it. Critical for understanding how your papers are interconnected.
**How:** After loading all files, build a reverse index: `backlinks[fileId] = [fileId, ...]`. Show count in editor footer ("3 backlinks"). Click to open a panel listing the linking files.
**Depends on:** #8 (wikilink parsing).

---

### 10. Tags from frontmatter
**Why:** If your markdown files have `tags:` in YAML frontmatter, surfacing them as filter chips adds a whole extra dimension to browsing without changing the file format.
**How:** Parse the `---` frontmatter block during `extractMeta()`. Extract `tags` array. Add tag filter chips to the filter bar. Store tags on the doc object.

---

### 11. Table of contents panel
**Why:** For long papers, a clickable H1/H2/H3 outline in the editor makes navigation much faster. Obsidian's outline view is one of its most-used panels.
**How:** Parse headers from the current file's content on open. Render as a collapsible side panel in the editor. Each item scrolls the preview to that section.

---

### 12. Search within open file (Cmd+F)
**Why:** Standard editor feature. When a paper is 14,000 words, you need to find a term fast.
**How:** A floating input that highlights matches in both the textarea and the preview pane. Browser's native `find` works but doesn't highlight in the preview. A custom implementation using `mark` tags gives full control.

---

### 13. File type badges + non-MD file support
**Why:** PDFs, PNGs, and other files sitting in the vault are invisible right now. At minimum, surfacing them with type badges in the sidebar lets you know they exist.
**How:** Extend `loadFiles()` to not skip non-MD files. Render them as cards with a file-type badge. PDFs could open in a preview iframe. Images render inline.

---

### 14. Graph: export as PNG/SVG
**Why:** Sometimes you want to share the connection map as an image — for a deck, a doc, or a visual reference.
**How:** Use `html2canvas` on the graph world div, or serialize the SVG edges + node positions into a full SVG export. One button in the graph bar.

---

## Tier 3 — Larger builds (week+)

### 15. Open file tabs
**Why:** The single biggest UX gap vs Obsidian. Right now only one file can be open at a time. A tab strip would let you work across multiple files simultaneously.
**How:** Replace `S.editFile` with `S.editTabs[]` and `S.activeTab`. Tab strip renders above the editor panel. Each tab tracks its own content + dirty state. Significant state refactor.

---

### 16. Inline image rendering
**Why:** Papers that reference `![[image.png]]` or `![](./image.png)` show broken images in the preview because the browser can't resolve vault-relative paths.
**How:** After the directory handle loads, build a `blobUrl` map: scan for image files, call `entry.getFile()`, create `URL.createObjectURL()`. Intercept image src during preview rendering and substitute blob URLs.

---

### 17. Graph minimap
**Why:** When the graph is large, it's easy to lose your place. A small thumbnail in the corner showing the full graph with a viewport rectangle would help orientation.
**How:** A secondary canvas element, re-rendered at reduced scale on every `renderGraph()` call. Click on the minimap pans the main view.

---

### 18. Bulk card operations
**Why:** Moving 20 files to a new folder one at a time is painful. Multi-select + bulk move/tag/export would save real time.
**How:** Shift+click to multi-select cards (highlight state). Floating action bar appears at bottom when multiple selected. Actions: Move to folder, Export selected, Add tag.

---

### 19. Version diff viewer
**Why:** Multiple versions of the same paper (`v1`, `v2`, `v3`) already exist as separate files. A side-by-side or inline diff between two versions would make reviewing changes much easier.
**How:** Select two files from the same document family. Run a word-level or line-level diff. Render additions in green, deletions in red in a diff panel.

---

### 20. Split pane (two files side by side)
**Why:** Core Obsidian workflow — reference one doc while writing another. Major quality-of-life improvement for research-heavy writing.
**How:** Duplicate the editor panel into a left/right split. Each pane tracks its own `editFile`, dirty state, scroll position. Significant layout + state refactor. Likely a v3 milestone.

---

## Notes

- Items 1–7 could ship in a single focused session.
- Items 8–9 (wikilinks + backlinks) unlock the graph's full potential and should be prioritized together.
- Items 15–20 are architectural changes best batched into a larger v3 rebuild rather than patched into v2.

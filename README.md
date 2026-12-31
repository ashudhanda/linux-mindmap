# Linux Mastery — Interactive Mind Map

An animated, monochrome (Vercel-style black & white) interactive mind map of the **complete Linux syllabus** — 19 modules, from absolute zero to DevOps-ready.

**Live site:** https://ashudhanda.github.io/linux-mindmap/

## What's inside

- **5 phases, 19 modules**, flowing top-to-bottom
- Every module expands into **topics → subtopics → key points** (4 levels deep)
- Each module also carries its **essential commands**, a **hands-on lab** with the **expected outcome**, and the **top DevOps interview question** with a strong-answer guide
- **Search** across every topic and command
- **Touch:** drag to pan on touch screens; two-finger pinch zooms around the fingers' midpoint (the hint says so on touch devices), and lifting one finger hands back to panning with the other without a jump
- **Scroll to zoom** works the same in Firefox (line scrolling) as in Chrome (pixel scrolling), and shift-wheel / horizontal wheels (deltaX only) zoom too
- **Reduced motion:** with `prefers-reduced-motion` on, clicking the root box expands it at once instead of playing the ignite animation, animation/transition delays are zeroed too, so staggered boxes do not sit invisible behind their entrance delay, and the looping logo/root pulse animations stop instead of strobing at a near-zero duration. Clicking the root box again while the ignite animation plays skips straight to the expanded map, and collapsing and re-clicking it right after the animation works immediately
- **Box counter** — the bottom-right pill counts how many boxes are currently shown (rendered nodes; panning them off-screen does not change the count). Per-module progress tracking is not implemented.
- **Collapsed phases** get a wider layout slot than other leaves, so their wider boxes never overlap their neighbours — and so does the single module under a phase that has only one, since the phase box centred over it is wider than a normal slot
- **Panels start at the top** — opening a module or subtopic always shows its details from the beginning, even if the previous panel was scrolled down
- **Panels stay out of the way** — centring a search or deep-link target and Fit both use the area left of the open details panel, so the target is never hidden behind it. On a narrow screen, where the panel covers almost the whole viewport, Fit and centring frame the full map instead, so it is laid out sensibly once the panel closes. Fit also keeps the whole tree inside short windows instead of pushing the bottom boxes off-screen.
- **Theme** — the browser chrome colour (theme-color) follows the light/dark theme, and the toggle button names the theme it will switch to, an unrecognised saved theme value is normalised back to dark instead of leaving the page unthemed, and a saved light theme is applied before first paint so the page does not flash dark on load. With no saved choice the first visit follows the system colour scheme (loading writes no choice of its own), toggling in one tab applies to the others, returning via the back/forward cache resyncs the theme and clears any stuck pan state, and with no saved choice an OS light/dark switch applies live.
- **Theme & zoom controls** — the header toggles light/dark, zooms with +/−, and Fit frames the whole visible map
- **Deep links** (`#m7`), light-on-dark monochrome design with full motion
- **While the syllabus is still loading**, resizing the window is safe (the boot sequence fits the view when the data arrives), and pressing Fit or Enter in the search box says it is still loading instead of failing silently. If the load fails or hangs (15s timeout), the hint becomes a click-to-retry (on narrow screens too, where the hint is normally hidden), the box counter hides, and search/Fit say the syllabus could not load instead of claiming it is still loading
- **Hand-edited data is tolerated** — a malformed entry in `data/syllabus.json` (a null in a list, a module missing its id, a list written as a string) is skipped or given a generated id/name instead of taking the whole map down, a duplicated module id gets a numeric suffix so both modules stay reachable (ids differing only by case count as duplicates, since deep links match in any case), a skipped malformed entry leaves no gap in the phase numbering or the generated ids, and text fields written as numbers/objects (a name, tagline, lab or key point) are coerced or dropped instead of rendering `[object Object]` or crashing search

## Keyboard, deep links & search

- **Keyboard:** Tab to any box and press Enter/Space to expand it or open its details, just like clicking. Press I on a focused module to open its details panel (the ⓘ dot is mouse-only). Press / anywhere to jump to the search box (typing / inside the box still searches for it, e.g. `/etc/passwd`). Screen readers hear whether a box is expanded or collapsed, and each box's accessible name includes its subtitle (phase tagline, module summary, subtopic/key-point counts). Holding Enter/Space on a box does not auto-repeat the toggle, and modifier combos (Ctrl+Enter, Ctrl+I, Alt+Space) are left to the browser/OS instead of activating the box. Esc closes the details panel and returns focus to the box that opened it — even if you opened another module's details while it was already open, and if that box was collapsed away while the panel was open, focus lands on its nearest visible ancestor instead. Collapsing an ancestor of the focused box moves focus to that ancestor instead of dropping it. An Esc that cancels an IME composition candidate does not close the panel.
- **Deep links:** link straight to a module, e.g. `https://ashudhanda.github.io/linux-mindmap/#m7` opens module M7 on load — and changing the hash while the page is already open works too. An unknown id (e.g. `#m99`) says so in a toast instead of silently doing nothing. Hashes match ids case-insensitively and may be %-encoded, and opening a module/subtopic panel updates the URL hash, so the address bar always links to the box you are reading; closing the panel clears that hash again, and a phase/topic link closes a stale panel instead of leaving the previous module showing under the new hash. A phase/topic target also moves keyboard focus onto the box, so Enter/Space can expand it right away.
- **Search (Enter):** a multi-word query matches when every word appears somewhere on the box (e.g. `permissions chmod`), not only as one exact phrase, and punctuation around a word (`chmod,`, `(permissions)`) is ignored, and apostrophe/hyphen/underscore spelling variants match (`owners` and `owner’s` find `owner's`, `command line` finds `command-line`); a leading `+` stays part of the word, so `+x` finds the chmod flag instead of every box containing the letter x, and command flags keep their dashes, so `-r` and `--sort` find those flags instead of every box containing the letter r or the word sort; a query of pure punctuation matches nothing. It matches topic names, phase taglines, module summaries, essential commands, hands-on labs, expected outcomes, interview Q&A, and subtopic key points. Enter jumps to the first match: a match on a module or subtopic opens its details panel (and moves focus to the panel), a match on a phase or topic moves keyboard focus onto the box and closes any stale details panel. Pressing Enter again in the search box steps to the next match (the toast counts, e.g. Match 2 of 5; holding Enter does not race through them); a new query starts over at the first match. Esc in the search box clears the query (with an empty query, Esc closes the details panel instead), and so does clearing the box any other way (e.g. the search field's × button). Enter/Escape pressed while composing IME text confirm/cancel the candidate instead of searching or clearing. Repeating the same toast (e.g. two identical no-match searches) re-announces it to screen readers.

## Structure

```
index.html          → the site (single page, no build step)
data/syllabus.json  → all content: phases → modules → topics → subtopics → points
```

## Run locally

Just open `index.html` in a browser (the JSON loads via `fetch`, so serve over HTTP if your browser blocks `file://` fetches):

```bash
python3 -m http.server -d . 8000
# → http://localhost:8000
```

## Curriculum source

Topic order verified against RHCSA EX200 objectives, LFCS domains, KodeKloud, freeCodeCamp, Linux Journey, OverTheWire Bandit, and KillerKoda Linux scenarios.

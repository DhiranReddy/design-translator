---
name: design-translator
description: Turn vague design feedback into the exact cause, term and fix. Use when something "feels off", cramped, cheap, jumpy, hard to read or slow but the user can't say why, or asks what a design term means.
---

# Design translator

People can see that something is wrong long before they can name it. Take the plain complaint, find the cause on the real screen, fix that one thing, and teach the term in a few words so they can ask for it directly next time.

## Workflow

1. **Look first.** Open the page or the screenshot at the size the person is using. Their words point to a symptom, which often has a different cause: "too small" is often a contrast or line-spacing problem.
2. **Measure.** Read the real values: size, line height, characters per line, gap, contrast, time. Give the number, not an impression.
3. **Name one cause.** Pick the most likely from the tables. If two are possible, fix the cheaper one and look again.
4. **Fix it at the source**, in the shared token or component, so it is right everywhere.
5. **Show before and after**, and give the term in one line.

If they only ask what a word means, answer in one or two plain sentences with an example from their own product if there is one. Do not start changing things.

If nothing measurable is wrong, say so and ask which part of the screen draws their eye. Do not invent a problem.

## Text

| They say | Check | Usual fix | Term |
|---|---|---|---|
| "Cramped", "a wall of text" | Line height | 1.5 to 1.65 for body, 1.05 to 1.2 for large headings | **Leading** |
| "Tiring to read", "I lose my place" | Characters per line | 45 to 75, about 65 is comfortable | **Line length** |
| "The heading looks loose", "small capitals look squashed" | Spacing across all letters | Slightly tighter for large headings, slightly wider for small capitals, none for body | **Tracking** |
| "There's a gap in that word" | One pair of letters, such as To or AV | Make sure the font's own kerning is on. Adjust by hand only in a logo or a giant title | **Kerning** |
| "One font looks smaller at the same size" | Height of the lowercase letters | Match by eye, or use `font-size-adjust` | **x-height** |
| "That last word looks lonely" | One word on the final line | `text-wrap: balance` for headings, `pretty` for paragraphs. Never force it with line breaks | **Widow** |
| "The numbers wobble", "the columns don't line up" | Digit widths | `font-variant-numeric: tabular-nums`, right-aligned, same decimals | **Tabular numbers** |

## Layout and colour

| They say | Check | Usual fix | Term |
|---|---|---|---|
| "It isn't centred", when the maths says it is | Shape with uneven weight, such as a play icon | Move it until it looks centred | **Optical centre** |
| "It jumps while loading", "I tapped the wrong thing" | Images, ads, fonts and banners arriving late | Reserve the space before they load | **Layout shift** |
| "The button is under the bar on my phone" | Notch and home bar | Pad with the safe-area values | **Safe area** |
| "Hard to tap" | The tappable area, not the icon | About 44 px, without overlapping its neighbour | **Touch target** |
| "I didn't know I could click that" | Cues such as shape, contrast, underline, cursor | Make it look like what it is. A label beats a hint | **Affordance** |
| "Too much going on" | How many choices show at once | Keep the common ones, put the rest behind "More options". Never hide costs, errors or required steps | **Progressive disclosure** |
| "One shade looks brighter than the others" | Colours picked by HSL lightness | Rebuild the scale in OKLCH, then check contrast | **OKLCH** |
| "The list is too long to find anything" | Number of options | A text field that filters. For fewer than about ten, a plain select is simpler | **Combobox** |

## Movement and response

| They say | Check | Usual fix | Term |
|---|---|---|---|
| "It feels slow", though the server is quick | Wait between tap and any change | Show the result at once and undo it on failure. Never for payments | **Optimistic update** |
| "The menu comes from nowhere" | Where the animation starts | Grow it from the button that opened it | **Origin-aware animation** |
| "Everything lands at once" | Start times | Offset items by 30 to 50 ms, for the first few only | **Stagger** |
| "It ignores me until it finishes" | What a second tap does midway | Let the new action take over from the current position | **Interruptible animation** |
| "I lost track of what I opened" | Link between the list and the detail page | Let the tapped item grow into the new page | **Shared element transition** |

## Common fixes in code

```css
body { line-height: 1.6; }
.prose { max-width: 52ch; } /* about 65 characters: ch is the width of "0", wider than most letters */
h1, h2 { line-height: 1.1; letter-spacing: -.02em; text-wrap: balance; }
p { text-wrap: pretty; }
.caps { text-transform: uppercase; letter-spacing: .06em; }
.amount { font-variant-numeric: tabular-nums; text-align: right; }
img { max-width: 100%; height: auto; } /* and set width and height on every <img> */
.bottom-bar { padding-bottom: max(12px, env(safe-area-inset-bottom)); }
```

The safe-area values stay at zero until the page's viewport meta tag includes `viewport-fit=cover`.

These numbers are starting points. Typefaces, languages and scripts differ: Hindi, Tamil and Arabic usually need more line height, and letter spacing should not be added to scripts whose letters join.

## Reply format

Keep it short:

> **Cause:** the lines run to 118 characters, so your eye loses its place.
> **Fix:** limited them to 65 in the shared text style.
> **The word for it:** line length.

Then mention at most one other thing noticed on the same screen. Someone who asked about one problem did not ask for a full review.

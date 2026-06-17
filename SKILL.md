---
name: letterglide
description: |
  Craft a beautiful, contemplative typographic text-reveal reel — a quote, line,
  or short manifesto that types itself onto a dark (or video) field with a smooth
  letter-by-letter glide, built for social (Reels / Shorts / TikTok). Use when
  asked to make a "quote reel", "text/typography video", "animated quote",
  "kinetic type", "letter-by-letter reveal", "turn this line/writing into a
  reel", or to make a short piece of writing into a shareable vertical video. It
  layers typography craft on top of Remotion.
version: 1.0.0
user_invocable: true
---

# letterglide

Turning a line of writing into a reel is a **typography** problem, not a motion problem. The motion should disappear; the words should *breathe in*. Get the type, the pacing, and the legibility right and it feels expensive. Get them wrong and no amount of animation saves it.

This is the craft layer. For the underlying mechanics (frame-driven animation, font loading, rendering), use a Remotion best-practices reference — and remember every value must be driven off the current frame; CSS transitions/keyframes don't render.

## The craft (the pillars)

1. **The glide, not the pop.** Reveal letters with a long, **overlapping** window so several glyphs are always softly resolving at once — a continuous wave, never discrete pops. Each glyph fades up from a small vertical offset with a faint blur that resolves to crisp (~12–14 frame window per glyph at 30fps). This single choice is the whole "buttery" feel.

2. **Readable cadence.** ~15–18 characters/second for a contemplative read (not 25–30). Slower cadence needs more runtime — let the composition length grow to fit the words (a ~30-word quote ≈ 20–25s). Don't rush the viewer.

3. **Lock the layout first.** Measure and pre-wrap the text so line breaks are fixed *before* typing starts — nothing reflows as letters appear. Reflow is the #1 tell of a cheap type reel. Decide the wrap, then reveal into the fixed layout.

4. **Font is the voice.** Choose the typeface to match the message's tone: serif (editorial / manifesto / human), humanist sans (calm, technical-but-warm), old-style literary serif (bookish, reflective), monospace (machine voice / "model output" / code). Load real fonts locally (extract from `.ttc`, instance variable fonts to static weights). Give it generous line-height and considered tracking.

5. **Emphasis, sparingly.** Lift only the few load-bearing words — italic, a heavier weight, or a single accent color. One accent color, max. Emphasizing everything emphasizes nothing.

6. **Calm adornment.** Faint, oversized opening/closing quotation marks; an optional attribution that fades in *after* the line lands. A caret is optional — if used, blink it slowly (~1/sec) and fade it out on completion; often it's better dropped entirely (less distracting, nothing strobing).

7. **Legibility over a busy background (the trick).** Playing over video/photo? Stack a **dark scrim + a top/bottom gradient bed**, and give every glyph a **tight multi-direction text outline + a soft dark halo**, both scaled to font size. White ink then reads over bright *and* dark regions. Loop the footage to cover the runtime with a slow Ken-Burns push; mute its audio unless asked. Always verify on the **busiest** background frame at full resolution — not just in preview.

8. **Built for the feed.** Vertical 9:16 (1080×1920), high contrast, type sized to read at thumbnail scale, autoplay-muted-friendly (the words carry it — never rely on sound). Compose the final frame to rest cleanly, or match the first frame, so it loops without a jarring cut.

## Workflow

1. Get the exact text and its tone; pick the font/voice to match.
2. Lock the wrap. Set the two dials: **cadence** (typing speed) and **glide softness** (the fade/overlap window).
3. Build the reveal frame-driven; add scrim + outline if over video; add quotation marks and (optional) attribution.
4. Render full-res; check legibility on the worst-case background frame; tune the two dials.
5. Offer font/mood variants — the same line in serif vs mono reads as two different statements.

**Always expose two dials:** cadence and glide-softness. Ninety percent of tuning is those two.

## Anti-patterns

- Letters popping in discretely with no overlap — instantly cheap.
- Text reflowing as it types.
- Typing too fast to read along.
- Skipping the scrim/outline over video → unreadable on bright frames.
- Emphasizing every word, or a rainbow of accent colors.
- A fast, strobing caret.
- Relying on audio for impact (feeds autoplay muted).

## North star

A line of writing you'd screenshot — except it arrives one letter at a time, so calmly and legibly that the viewer reads the whole thing before they think to scroll. Build that.

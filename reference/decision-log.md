# Dracula theme — decision log

How the Dracula theme for Claude Code was derived from the built-in `dark` theme,
what open questions came up, and what was decided at each step. Written for future
reference so the reasoning behind specific hex values doesn't have to be
reconstructed from scratch.

Related files:
- `reference/dark-theme-source-of-truth.json` — untouched backup of the extracted
  built-in `dark` theme (the starting point for all of this).
- `reference/color-analysis.md` — the detailed color-math analysis (hue clustering,
  shimmer/dimmed/word transform rules, exact-duplicate groups) that this log's
  decisions are based on. Read that first for the *how the numbers work* detail;
  this doc is the *what we chose and why* narrative.
- `themes/dracula.json` — the final theme file produced by this process.

## How the source theme was obtained

The built-in `dark` theme's default color values aren't published anywhere
inspectable directly — Claude Code ships as a compiled/minified bundle. The values
in `dark-theme-source-of-truth.json` were extracted by hand: create
`~/.claude/themes/dracula.json` with `"overrides": {}`, then progressively add a
trailing space before each value's closing `)` to defeat serializer trimming,
which caused the running app to reveal each token's live default value. This is
the ground truth for every "original" value referenced below.

## Method established during the process

A few reusable techniques emerged and were applied repeatedly rather than
one-offs:

1. **Named-contract tokens get a literal Dracula swatch.** The 8
   `<color>_FOR_SUBAGENTS_ONLY` tokens and the 7 `rainbow_<color>` tokens are
   promises to the user (pick "pink" for a subagent, expect it to look pink) —
   these map directly to the literal accent hex, not a derived/adjusted value.
2. **Everything else in a hue family gets hue-anchored, keeping its own original
   saturation and lightness.** i.e. rotate the token's hue to match the chosen
   Dracula accent's hue, but leave S/L alone. This preserves whatever
   lighter/darker/more-or-less-saturated relationships already existed between
   sibling tokens (e.g. `permission` vs `permissionShimmer`), since those
   relationships are baked into the original S/L values.
3. **This breaks down when the hue shift is large and saturation is high** — see
   the yellow cluster below, where rotating `warning`/`fastMode` to Yellow's hue
   at their original ~100% saturation produced neon lime-green instead of yellow.
   In those cases we fell back to a literal swap instead.
4. **Shimmer variants**: where a base token got a literal swap, its shimmer sibling
   is derived mechanically from the *new* base (hue held, saturation +10 if it
   started under ~90%, lightness +12) rather than independently hue-anchored from
   its own original value — otherwise the shimmer/base relationship stops making
   sense once the base has moved.
5. **Diff Dimmed/Word suffixes**: derived mechanically from the new hue-anchored
   base — Dimmed = saturation -33, lightness +4.6; Word = lightness +19.9,
   saturation unchanged. (See `color-analysis.md` §7 for how these deltas were
   measured from the original theme.)
6. **General lean toward consolidation**: where the source theme already reuses
   one color across several semantically-different tokens (e.g. one purple for
   `autoAccept`/`effortUltra`/`merged`/`skill`), keep that consolidation rather
   than manufacturing distinct shades — with the explicit exception of shimmer
   pairs, which serve a real UI purpose (the animated spinner/highlight
   gradient) and must stay visually distinct from their base.

## Decisions, in the order they were made

### 1. The "blue" gap — no Dracula swatch is blue

Dracula's 7 chromatic accents are Red, Orange, Yellow, Green, Cyan, Purple, Pink —
no blue. But ~14 source tokens are blue-hued: `blue_FOR_SUBAGENTS_ONLY`/
`professionalBlue`, `briefLabelYou`, `ide`, `selectionBg`, `rainbow_blue`+shimmer,
`permission`/`remember`/`suggestion`/`rate_limit_fill`, `permissionShimmer`,
`rate_limit_empty`, `claudeBlue_FOR_SYSTEM_SPINNER`+shimmer.

Considered reusing Cyan (already claimed by `cyan_FOR_SUBAGENTS_ONLY` — would make
two named subagent colors identical) and reusing Purple (same problem, already
claimed by `purple_FOR_SUBAGENTS_ONLY`). An audit of the full Dracula palette
found **Comment (`#6272a4`)** was the only chromatic swatch not claimed by anything
else, and it was also the closest hue match in the whole palette to this cluster
(1-19° away vs 18-35°+ for Cyan/Purple). But Comment is much more muted than the
other accents (s=26.6%, l=51.4% vs. the ~96%/~72% accent average) — visually flat
next to Green/Cyan/Pink/Purple.

**Decision**: keep Comment's hue (225.5°) but lift saturation/lightness to the
7-accent average (s=96.0%, l=72.5%), producing **`#7596fc`** — "Comment, promoted
to accent-tier vividness." This became the anchor hue for the whole family.
`selectionBg` was pulled out of this cluster separately — it maps directly to
Dracula's Selection swatch (`#44475a`, same hex as Current Line), since that's
already a semantically-defined color in the palette.

`blue_FOR_SUBAGENTS_ONLY`/`professionalBlue` themselves ended up as a **literal**
swap to the new anchor (matching the pattern of the other 7 named subagent
colors), rather than the hue-anchored/own-S/L value first proposed — a
consistency call made at final-generation time, flagged to the user as reversible.

### 2. Claude brand color — Red or Orange?

`claude`/`briefLabelClaude`/`clawd_body` sit almost exactly halfway between
Dracula Red (h0) and Orange (h31) by hue (d15 either way) — a genuine coin-flip
on the numbers. Decided by eye instead: the brand color reads as more orange/
salmon than red. **Decision: Dracula Orange (`#ffb86c`)**, applied as a literal
swap.

This also resolved a second open question for free: `orange_FOR_SUBAGENTS_ONLY`
was a near-duplicate of the original `claude` value, and whether it should follow
`claude`'s decision or independently be Orange (its own name) was flagged as a
conflict — moot once `claude` itself landed on Orange, since both paths agree.

### 3. Warning/yellow cluster — Orange or Yellow?

`warning`, `fastMode`, `yellow_FOR_SUBAGENTS_ONLY`, `rainbow_yellow`, and the
undocumented `chromeYellow` sit between Orange (h31) and Yellow (h64.9).
**Decision: Yellow.**

Applying the standard hue-anchor-keep-own-S/L method broke down here: `warning`
and `fastMode` are near-100% saturated at mid lightness (~51-64%), and rotating
just their hue to 64.9° at that saturation/lightness produced neon lime-green
(`#ebff07`, `#ecff14`) rather than anything resembling Dracula Yellow — Yellow
only reads as "yellow" rather than "lime" at high lightness (Dracula's own Yellow
sits at l=76.5%). Tried capping saturation and partially blending lightness
toward Yellow's own lightness; both still leaned lime.

**Resolved with a literal swap**: `warning`, `fastMode`, `yellow_FOR_SUBAGENTS_ONLY`,
and `chromeYellow` all become exactly `#f1fa8c`. This fully collapses 4
previously-distinct colors into one — flagged specifically because `fastMode` is
a *mode indicator* (shown as a border alongside `planMode`/`autoAccept`/
`bashBorder` to signal which permission mode is active) and losing its
distinctiveness from `warning` means you can't tell "fast mode is on" from
"something needs attention" at a glance from color alone. Considered splitting
`fastMode` to Orange instead (its original hue was closer to orange anyway) to
preserve that distinction, but the user explicitly preferred the full
consolidation, noting a general preference for fewer minor color variations
overall (see item 6 below) and a willingness to revisit if it's a problem once
testing surfaces it.

`rainbow_yellow`/`rainbow_yellow_shimmer` were **not** part of this problem — at
their higher original lightness (~68-80%) the standard hue-anchor method produces
fine pastels (`#edfa5f`, `#f7ff9b`), so they kept the normal treatment.

### 4. (Resolved as a side effect of #2 — see above.)

### 5. Neutral / grayscale ramp

The source theme has ~10 distinct gray lightness stops from pure black
(`inverseText`) to pure white (`text`), but Dracula only provides 3 real neutral
anchors: Background (l=18.4), Current Line/Selection (l=31.0, already claimed by
`selectionBg`), Foreground (l=96.1) — leaving a wide unfilled gap, and Background/
Current Line aren't even truly achromatic (both sit at hue≈231.5°, a cool
blue-tinted dark gray, not pure gray).

**Decision**: build a two-segment interpolation — Background → Current Line for
tokens darker than Current Line's lightness, then Current Line → Foreground for
everything lighter — using a straight RGB lerp between the real anchor colors
(so the cool blue tint carries through naturally rather than flattening to true
gray, which the user felt would look "out of place" against a theme where that
tint is central to the palette's identity).

First pass (Current Line → Foreground only) clamped every token below Current
Line's lightness flat to Current Line's own color, erasing distinctions between
`composerSidebarBackground`, `userMessageBackground`, `bashMessageBackgroundColor`,
and `userMessageBackgroundHover`. Adding the Background→Current Line segment
fixed this, giving each its own distinct shade.

`inverseText`/`clawd_background` (pure black, used for text drawn on top of
colored badges) were kept as **literal `#000000`**, explicitly *not* pulled into
the tinted ramp — deferred as a low-priority follow-up item, since the user
doesn't believe they've ever actually seen this token rendered in the interface
and didn't want to spend more analysis on something possibly invisible in
practice. Revisit only if it surfaces in testing.

`messageActionsBackground` is documented ("background behind the selected message
when the action bar is open") but wasn't present in the extraction — the state
never triggered during the capture session. Rather than inventing an independent
value, it was set to reuse `userMessageBackgroundHover`'s value directly, since
the two concepts (message hover state vs. action-bar-open state) are close enough
in purpose that a fifth distinct shade wasn't worth adding.

### 6. Consolidation philosophy

Explicit question: where the source theme already reuses one color across
several unrelated concepts (the purple quad `autoAccept`/`effortUltra`/`merged`/
`skill`; the periwinkle-turned-blue quad `permission`/`rate_limit_fill`/
`remember`/`suggestion`; the claude-brand trio), should the Dracula theme
preserve that consolidation or differentiate them?

**Decision**: preserve consolidation as the default, revisiting only if testing
surfaces a specific spot where two concepts need to look different. Explicit
carve-out: **shimmer pairs never collapse into their base** — the shimmer variant
exists to drive an animated gradient effect (the assistant spinner, etc.), so it
must stay a distinct, lighter color from its base regardless of how much
consolidation happens elsewhere.

### 2a. Claude brand color revisited — Orange to Pink

During testing, the user asked to switch the claude brand color from Orange to
Dracula Pink (`#ff79c6`). Updated `claude`/`briefLabelClaude`/`clawd_body` to
`#ff79c6` as a literal swap (same treatment as the original Orange decision).
`claudeShimmer` was re-derived from the new base via the standard shimmer rule
(hue held, saturation +10 if under ~90% — already at 100% here so unchanged,
lightness +12) → `#ffb6e0`.

`orange_FOR_SUBAGENTS_ONLY` is **not** affected — it was only a coincidental
duplicate of the old `claude` value; as a named-contract token (see method #1)
it independently maps to the literal Dracula Orange swatch regardless of what
the claude brand color is, and keeps `#ffb86c`.

### 2b. Claude brand color revisited again — Pink to Purple

Pink read as too strong across all the branding surfaces once tested live.
Switched `claude`/`briefLabelClaude`/`clawd_body` to Dracula Purple (`#bd93f9`).
This merges the claude-brand cluster into the existing `autoAccept`/
`effortUltra`/`merged`/`skill`/`purple_FOR_SUBAGENTS_ONLY` purple group —
consistent with the consolidation-by-default philosophy (item 6), and the
`claudeShimmer` re-derivation via the standard shimmer rule (hue held,
saturation +10 capped since base is already at 89.5%, lightness +12) lands
exactly on `#e0caff` — the same value already used for `autoAcceptShimmer`,
confirming the merge is clean rather than a near-miss.

### 7. (Resolved above, folded into #5 — `messageActionsBackground`.)

### 8. `planMode` — Cyan or Green?

Original hue (172.3°) sits almost exactly between Green (h135.2) and Cyan
(h190.5) — numerically a touch closer to Cyan (Δ18° vs Δ37°). Initial lean was
Cyan on the numbers. Reconsidered based on overall palette balance: Green was
already used exclusively for occasional/contextual UI states (`success`,
`diffAdded`, the green subagent/rainbow colors) rather than anything with
constant visibility, whereas `planMode` renders as a persistent input-box border
while plan mode is active — a much more prominent everyday use of the color.

**Decision: Green**, hue-anchored keeping its own saturation/lightness →
`#48965c`.

### 9. Near-neutral tinted tokens

`bashMessageBackgroundColor` (h300, s4%, barely non-neutral) was folded directly
into the neutral ramp in #5 — its trace tint was judged negligible.

`memoryBackgroundColor` (h200, s12%, l24.5) was treated differently:
the user noted Claude's own default theme appears to *intentionally*
differentiate this token (it's the background behind `#`/CLAUDE.md memory
entries specifically, a distinct semantic concept, paralleling how `remember`
is already its own dedicated token) rather than letting it blend into generic
background chrome. **Decision**: keep it a deliberately distinct, muted Cyan —
hue-anchored to Cyan keeping its own low saturation/lightness → `#374346`
(barely different from the original `#374146`, since its original hue was
already almost exactly Cyan's).

### 10. (Resolved as a side effect of earlier items.)

Most of the originally-flagged "low confidence / undocumented" tokens
(`chromeYellow`, `clawd_background`/`clawd_body`, `professionalBlue`,
`claudeBlue_FOR_SYSTEM_SPINNER`+shimmer, `effortUltra`, `skill`) turned out to
just be aliases or family members of already-decided tokens, and were resolved
automatically by whichever decision their alias/family landed on. No independent
design effort was spent on them, by design.

### 11 & 12. Diff shade derivation and shimmer generation — mechanical vs. hand-tuned

Both items came down to the same question: apply the mechanical rules
characterized in `color-analysis.md` (§6 shimmer transform, §7 diff Dimmed/Word
transform) uniformly across the whole theme, or hand-check/tune each individual
instance against the real Dracula background.

**Decision**: apply the mechanical rules uniformly for the first version, and
iterate later if specific instances look wrong once actually rendered. Given how
much of the rest of the process had already converged on "use the derived rule
rather than adjudicate every single token," this was the natural default rather
than a close call.

### 13. `userMessageBackground` contrast bump

During testing, the user's prompt background (`userMessageBackground`, in the
neutral ramp from item #5) read as too close to the actual app background
(`composerSidebarBackground`, which is exactly Dracula's Background swatch
`#282a36`) — only 3.2 lightness points apart (L=18.4 vs L=21.6).

**Decision**: nudge `userMessageBackground` from L=21.6 to L=23.0, same hue/
saturation (H=232.5, S=14.5) — a subtle ~44% increase in separation from
Background, chosen to stop short of colliding with the next ramp step up
(`bashMessageBackgroundColor`, L=24.5) so the four distinct neutral-ramp shades
established in item #5 stay distinguishable from each other. New value:
`#323443`. Left `bashMessageBackgroundColor`/`userMessageBackgroundHover`/
`subtle` untouched — only the specific token the user flagged as low-contrast
was adjusted.

### 14. Mode-indicator borders consolidated to literal Dracula swatches

The four "mode border" tokens (`bashBorder`, `planMode`, `autoAccept`,
`fastMode` — shown as a persistent border to signal which permission mode is
active, per item #3) were a mix of literal swaps and hue-anchored-keep-own-S/L
treatments. `autoAccept` (Purple) and `fastMode` (Yellow) were already exact
literal matches. `planMode` (`#48965c`, hue-anchored to Green's hue 135.4° but
at its own much lower S=35.1/L=43.5 rather than Green's S=94.4/L=64.7 — the
original item #8 decision) and `bashBorder` (`#fd5db9`, hue-anchored to Pink's
hue 325.5° but at S=97.6/L=67.8 vs Pink's S=100/L=73.7) were not.

During testing the user noticed these two read as visibly off from true Dracula
Green/Pink and asked to consolidate the whole mode-border set onto literal
palette colors rather than mixed treatments. **Decision**: `planMode` →
`#50fa7b` (literal Green, matches `green_FOR_SUBAGENTS_ONLY`), `bashBorder` →
`#ff79c6` (literal Pink, matches `pink_FOR_SUBAGENTS_ONLY`). This supersedes
the "keep own S/L, avoid neon" reasoning in item #8 — consistency with the
literal-swap precedent already set by `autoAccept`/`fastMode` in the same
token group won out over preserving the original theme's more muted plan-mode
border.

### 15. Full audit: remaining non-literal tokens, and further consolidation

With diff/shimmer families explicitly out of scope (kept as intentionally
adjusted), an audit of every other token turned up three groups:

- **Already literal** (24 tokens) — no action.
- **Intentional, non-accent, no literal counterpart** — the blue cluster
  (item #1, no Dracula blue exists), the synthesized neutral ramp (item #5,
  Dracula only has 3 real neutral stops), and `memoryBackgroundColor`
  (item #9, deliberately a muted distinct Cyan tint). Left untouched — there's
  no literal swatch to consolidate onto.
- **Hue-anchored-but-not-literal, with a real literal option**: `success`,
  `error`, and the whole `rainbow_<color>` family (excluding `rainbow_blue`,
  which has no literal option either).

This last group directly contradicted the stated method #1 (named-contract
tokens, which explicitly includes the 7 `rainbow_<color>` tokens, get a
literal swatch) — the rainbow family had instead gotten the
hue-anchor-keep-own-S/L treatment, an inconsistency rather than a deliberate
choice.

**Decision** (user-confirmed): `rainbow_red`/`orange`/`yellow`/`green` →
literal Red/Orange/Yellow/Green; `rainbow_indigo` → literal Purple (closest
hue, 264.9° vs 264.7°); `rainbow_violet` → literal Pink (closest hue, 325.7°
vs 325.5°). `rainbow_blue` stays as-is (part of the blue cluster, no literal
option). Each changed rainbow token's shimmer was re-derived from its new
literal base via the standard shimmer rule (hue held, saturation +10 capped
at 100 if under ~90%, lightness +12) rather than left pointing at the old
muted base — e.g. `rainbow_indigo_shimmer` lands exactly on `#e0caff`
(already used by `autoAcceptShimmer`/`claudeShimmer`), `rainbow_yellow_shimmer`
lands on `#f8fdc7` (already used by `fastModeShimmer`/`warningShimmer`) —
further confirming these are clean merges, not near-misses.

`success` (`#4eba69`, muted) → literal Green `#50fa7b`, now matching
`green_FOR_SUBAGENTS_ONLY`/`planMode`/`rainbow_green`. `error` (`#ff6b6b`) was
initially left unchanged (not selected in the first pass), but the user
followed up asking for it too — now literal Red `#ff5555`, matching
`red_FOR_SUBAGENTS_ONLY`/`rainbow_red`.

### 16. Key-count analysis, branding reverted to Pink again, blue cluster thinned into Purple

Requested a per-accent key-count breakdown (shimmers excluded) to gauge
whether the blue cluster reads as overused in the transcript relative to
Purple, which only appeared in branding. Two caveats surfaced in that
analysis: (1) "Blue" isn't a real Dracula accent — it's the item #1
workaround for a gap in the 7-accent palette, so its count isn't really
comparable to counts of real accents; (2) key count doesn't track visual
frequency — Purple's tokens (effort:ultra badge, skill/merged labels,
auto-accept border) are contextual/rare, while the blue cluster's
`permission`/`suggestion`/`remember` tokens fire on nearly every tool-approval
prompt, so blue reads as more common than its count alone suggests. Re-ran
the count a second time with self-naming keys removed (e.g. `red_FOR_SUBAGENTS_ONLY`,
`rainbow_blue`) since those aren't candidates for reassignment by definition.

**Decision**: revert `claude`/`briefLabelClaude`/`clawd_body` to Pink again
(`#ff79c6`, `claudeShimmer` → `#ffb6e0` — see item #2b for the prior Purple
switch; this reopens brand color as a live/undecided question rather than
final) to free up Purple as a distinct, non-branding accent. Then move part
of the blue cluster to Purple to raise its everyday visibility: `briefLabelYou`,
`ide`, `permission`/`remember`/`suggestion`/`rate_limit_fill`, and
`rate_limit_empty` all got hue-rotated from ~225.5° to Purple's 264.7°,
**keeping each token's own saturation/lightness** (same treatment as the
original blue-gap workaround in item #1) rather than flattening to literal
Purple — preserving the `rate_limit_fill`/`rate_limit_empty` meter contrast
and the individual lightness of `briefLabelYou`/`ide`. `permissionShimmer`
was re-derived from the new `permission` base via the standard shimmer rule.

Explicitly kept blue per the user's request: `blue_FOR_SUBAGENTS_ONLY`,
`professionalBlue` (the literal anchor pair), `claudeBlue_FOR_SYSTEM_SPINNER`
(+ its shimmer), and `rainbow_blue` (+ its shimmer) — these stay part of the
blue cluster.

### 17. Blue-cluster reassignment redone as literal-color distribution, not a hue rotation

Reconsidered item #16's approach immediately after applying it: hue-rotating
the 7 tokens to Purple while keeping their own S/L (the same treatment as the
original blue-gap workaround) pushed Purple to 12 keys — even more lopsided
than blue had been, and still not a literal Dracula color for any of them.

**New decision**: prefer literal Dracula colors over hue-anchored derivatives
wherever possible, and route the 7 tokens to whichever of {Yellow, Orange,
Cyan, Purple, Pink} was *most* underused rather than defaulting to Purple —
explicitly avoiding adding to Green/Red (already carrying the diff family) and
avoiding piling onto Purple/Pink, which were already tied at 5 keys each
(post-branding-revert) before this pass. Split the 7 across the three most
underused colors instead:

- `rate_limit_fill`, `briefLabelYou`, `ide` → literal Orange `#ffb86c`
  (previously 0 non-self-named keys)
- `rate_limit_empty`, `suggestion` → literal Cyan `#8be9fd` (previously 1)
- `permission`, `remember` → literal Yellow `#f1fa8c` (previously 2)

`permissionShimmer` re-derived from the new Yellow base lands exactly on
`#f8fdc7` — already used by `fastModeShimmer`/`warningShimmer`.

This breaks up the source theme's original "one periwinkle for four concepts"
consolidation (`permission`/`remember`/`suggestion`/`rate_limit_fill` used to
share a single value) into three separate literal colors — a deliberate
reversal of that consolidation, since the goal here was differentiation and
more even color spread, not preserving the old grouping.

Flagged tradeoff, not resolved: `rate_limit_empty` (the empty/unfilled portion
of a meter) is now a fully-saturated literal Cyan rather than a dim/muted
tone — previously it was a deliberately darker value than `rate_limit_fill` to
read as "empty." Going all-literal removes that fill/empty lightness contrast.
Not reverted since the user's literal-color-first instruction was explicit;
worth a look once rendered.

### 18. Orange/cyan rate-limit meter read as jarring; branding settles on Orange

Once rendered, the item #17 Orange `rate_limit_fill` / Cyan `rate_limit_empty`
pairing looked jarring together. **Decision**: `rate_limit_fill` → literal
Pink `#ff79c6`, `rate_limit_empty` → literal Purple `#bd93f9` — same
fill/empty *pairing* concept, different color pair. The lightness-contrast
tradeoff noted in item #17 still applies (both are now full-saturation
literals, no dim "empty" look) but is unchanged by this swap.

Also: brand color (`claude`/`briefLabelClaude`/`clawd_body`) settled on
**Orange** (`#ffb86c`) again — the user's read was that Pink/Purple (items
#2, #2a, #2b, #16) were misfires and Orange is "more Claude-like," landing
back on the original item #2 decision. `claudeShimmer` re-derived → `#ffd6a9`
(this exactly matches the original extracted theme's `claudeShimmer` value,
per item #2's original numbers).

Note for next review: `briefLabelYou` and `ide` are still literal Orange from
item #17's redistribution, so they now match the brand color exactly — the
"You" speaker label and the IDE indicator will look identical to the Claude
brand color/label. Not changed since it wasn't raised, but worth a look.

### 19. Rate-limit meter empty-track → literal Selection; `/stats` yellow chrome → Purple (best guess)

The Orange/Cyan (item #17) then Pink/Purple (item #18) rate-limit fill/empty
pairs still read as jarring — two vivid accents next to each other rather
than a fill standing out against a track. **Decision**: `rate_limit_empty` →
literal Selection/Current Line (`#44475a`), Dracula's actual neutral UI
"track" color, so `rate_limit_fill` (Pink) reads as a clear fill against a
proper neutral background instead of competing with another accent. This
finally resolves the fill/empty tension flagged in items #17/#18 — a neutral
track was the right answer, not another literal accent.

Separately, the user reported `/stats` renders with a yellow top border and
a yellow highlighted button, which read as out of place, and asked for
purple instead. Without access to the compiled app's source, the exact
tokens driving that specific screen can't be confirmed directly — went with
best-guess candidates: `chromeYellow` (name suggests generic UI chrome/panel
border; already flagged as undocumented/low-confidence in the original
extraction, item #10) for the border, and `permission` (the shared
call-to-action-style token from the old periwinkle group) for the button.
Both set to literal Purple `#bd93f9`; `permissionShimmer` re-derived →
`#e0caff`. Flagged as unverified — may need correcting once the user
confirms which token actually renders that screen.

### 20. Slash-command text color — `background` guess wrong, tried `suggestion` next

The user asked to change `/command`-style slash command text from cyan to
Pink. First guess was `background` (reasoning: both the extracted original
and this theme have it as a vivid Cyan, implausible for an actual full-screen
background, suggesting a misnomer) — **confirmed wrong**, reverted to literal
Cyan `#8be9fd`.

Second guess: `suggestion` (also literal Cyan at the time) — slash-command
autocomplete is functionally a suggestion list, a stronger semantic fit than
`background`. Set to literal Pink `#ff79c6`. Still unverified.

Remaining Cyan-valued tokens if this guess is also wrong: `memoryBackgroundColor`
(muted, tied to CLAUDE.md memory display — unlikely) and `cyan_FOR_SUBAGENTS_ONLY`
(named-contract token, shouldn't be repurposed).

**Confirmed**: `suggestion` was correct.

### 21. Trying `rate_limit_fill` as Cyan, then settling on Orange

Experiment: `rate_limit_fill` changed from literal Pink (item #18) to literal
Cyan `#8be9fd` to compare against the Selection-track background (item #19)
side by side. **Settled on Orange** `#ffb86c` instead per follow-up request.

### 22. `/stats` usage-tab orange text → `ide` (best guess)

The user reported the `/stats` usage tab has orange text that reads as too
much, and asked for cyan instead. Branding (`claude`/`briefLabelClaude`/
`clawd_body`, settled Orange in item #18) and the named-contract tokens
(`orange_FOR_SUBAGENTS_ONLY`, `rainbow_orange`) were ruled out as candidates —
changing those would undo settled decisions or break a named promise. Of the
remaining Orange-valued tokens, `ide` (an IDE-connection-status indicator,
not obviously stats-related, but the only orange token left after ruling out
branding/named-contract/chat-label tokens) was the best guess. Set to literal
Cyan `#8be9fd`. **Confirmed wrong** — reverted to literal Orange `#ffb86c`.

Next guess: `briefLabelYou` (the "You" speaker label, also Orange from item
#17) → literal Cyan `#8be9fd`. Unverified.

Every one of the 71 tokens present in the extracted source theme got an explicit
decision (see `themes/dracula.json` for final values), plus one new token
(`messageActionsBackground`) that the source extraction never captured a default
for. Nothing was left ambiguous or silently guessed — anything genuinely
uncertain is called out above rather than buried in a hex code.

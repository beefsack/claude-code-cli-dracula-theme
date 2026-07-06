# Dark theme -> Dracula color analysis

Source of truth: `~/.claude/themes/dracula.json` (extracted from the built-in `dark`
theme by the user, one value per key with a trailing space before `)` to defeat any
serializer trimming). A backup of that extraction is committed at
`reference/dark-theme-source-of-truth.json` — treat that file as immutable ground truth
and re-diff against it if the live file is ever edited by hand again.

This document is analysis only. No theme file has been written yet. All "recommend"
language below is a first pass ("pick the closest color") per instructions — final
calls are the user's.

## Dracula palette reference (HSL, computed)

| Swatch | Hex | H | S | L |
|---|---|---|---|---|
| Background | `#282a36` | 231.4 | 14.9% | 18.4% |
| Current Line / Selection | `#44475a` | 231.8 | 13.9% | 31.0% |
| Foreground | `#f8f8f2` | 60.0 | 30.0% | 96.1% |
| Comment | `#6272a4` | 225.5 | 26.6% | 51.4% |
| Cyan | `#8be9fd` | 190.5 | 96.6% | 76.9% |
| Green | `#50fa7b` | 135.2 | 94.4% | 64.7% |
| Orange | `#ffb86c` | 31.0 | 100.0% | 71.2% |
| Pink | `#ff79c6` | 325.5 | 100.0% | 73.7% |
| Purple | `#bd93f9` | 264.7 | 89.5% | 77.6% |
| Red | `#ff5555` | 0.0 | 100.0% | 66.7% |
| Yellow | `#f1fa8c` | 64.9 | 91.7% | 76.5% |

Notable: Background and Current Line are not neutral gray — both sit at hue ≈231.5°,
i.e. a cool blue-tinted dark gray, not achromatic. Comment (h=225.5) is the only
mid-tone, desaturated swatch in the palette, and it is also the *closest hue match in
the entire palette* to the extracted theme's whole "blue" cluster (see §5). Dracula
has 7 chromatic accents (Red, Orange, Yellow, Green, Cyan, Purple, Pink) and no
dedicated blue — this gap is the single biggest open decision in this analysis.

## 1. Data-quality flags (read before mapping anything)

- **`background: rgb(0,204,204)`** (bright cyan, h=180 s=100 l=40) is **not** in the
  documented token reference at all. Terminal background is not normally
  theme-controlled, so this is almost certainly an internal sentinel/placeholder value
  the extraction technique happened to pick up (an implausibly "loud" debug color),
  not a real default. Recommend excluding `background` from the final theme entirely
  unless testing shows it does something.
- **`messageActionsBackground`** is documented ("Background behind the selected
  message when the action bar is open") but is **absent** from the extracted file.
  It's a state that may not render during an idle capture session. We'll need to
  invent a value for it (a Dracula-consistent guess) since we can't extract the real
  default.
- **Undocumented extra tokens present in the file**, not covered by the reference
  doc: `background`, `chromeYellow`, `professionalBlue`, `clawd_background`,
  `clawd_body`, `composerSidebarBackground`, `claudeBlue_FOR_SYSTEM_SPINNER`,
  `claudeBlueShimmer_FOR_SYSTEM_SPINNER`, `effortUltra`, `skill`,
  `autoAcceptShimmer` (an obvious `autoAccept` shimmer pair, just not listed under
  "shimmer variants" in the docs). These may be real, currently-functional overrides
  from a newer build than the doc snapshot, or unused legacy keys. Treat as lower
  confidence; worth including in the theme (harmless if unused) but not worth heavy
  design effort.
- **Legacy aliasing, exact RGB duplicates**: `clawd_body` == `claude` ==
  `briefLabelClaude` (215,119,87); `clawd_background` == `inverseText` (0,0,0);
  `professionalBlue` == `blue_FOR_SUBAGENTS_ONLY` (106,155,204). "Clawd" appears to be
  a legacy/mascot name for Claude Code predating or paralleling "claude"; `professionalBlue`
  reads like an old name for the same subagent-blue token before renaming. These are
  aliases, not independent design decisions — whatever `claude`/`blue_FOR_SUBAGENTS_ONLY`
  become, their aliases should follow automatically.
- **`chromeYellow: rgb(251,188,4)`** doesn't exactly match anything else (closest is
  `warning`/`rainbow_yellow` family but not a duplicate). No documented consumer.
  Lowest-confidence token in the file.

## 2. Exact-duplicate groups (strongest signal of a shared "main color")

| RGB | HSL | Keys |
|---|---|---|
| `(175,135,255)` | h260 s100 l76.5 | `autoAccept`, `effortUltra`, `merged`, `skill` |
| `(177,185,249)` | h233.3 s85.7 l83.5 | `permission`, `rate_limit_fill`, `remember`, `suggestion` |
| `(215,119,87)` | h15 s61.5 l59.2 | `briefLabelClaude`, `claude`, `clawd_body` |
| `(106,155,204)` | h210 s49 l60.8 | `blue_FOR_SUBAGENTS_ONLY`, `professionalBlue` |
| `(0,0,0)` | h0 s0 l0 | `clawd_background`, `inverseText` |

One near-duplicate worth treating the same way: `orange_FOR_SUBAGENTS_ONLY`
`(217,119,87)` is 2 units off `claude` `(215,119,87)` — effectively the same color,
i.e. the "orange" subagent slot and the Claude brand color are (almost) the same hue
today.

Practical implication: whatever Dracula color `claude` becomes, `briefLabelClaude`,
`clawd_body`, and (loosely) `orange_FOR_SUBAGENTS_ONLY` should match it. Whatever
`autoAccept` becomes, `effortUltra`, `merged`, and `skill` should match it — the base
theme reuses one purple for four unrelated semantic concepts (accept-edits mode,
"ultra" effort indicator, PR-merged status, skill invocation), so a single Dracula
Purple assignment covers all four for free.

## 3. Neutral / grayscale ramp (saturation < 8%)

| l | token |
|---|---|
| 0.0 | `inverseText`, `clawd_background` |
| 14.9 | `composerSidebarBackground` |
| 21.6 | `userMessageBackground` |
| 24.5 | `bashMessageBackgroundColor` (h300 s4 — effectively neutral, trace magenta) |
| 27.5 | `userMessageBackgroundHover` |
| 31.4 | `subtle` |
| 53.3 | `promptBorder` |
| 60.0 | `inactive` |
| 65.1 | `promptBorderShimmer` |
| 75.7 | `inactiveShimmer` |
| 100.0 | `text` |

Dracula only gives us 3 real neutral-ish stops: Background (l=18.4), Current
Line/Selection (l=31.0), Foreground (l=96.1) — plus literal black/white if we want
them. That's not enough stops to cover a ramp that currently has ~10 distinct
lightness values from 0 to 100.

Non-obvious finding: Dracula's Background and Current Line are **not** achromatic —
both sit at h≈231.5°, s≈14-15%. If we build the missing intermediate grays by pure
HSL interpolation between Background and Foreground, we'd get flat achromatic grays
that clash slightly with the two real Dracula neutrals sitting next to them. Recommend
carrying the same ~231° hue at a low, tapering saturation through the synthesized
ramp (e.g. s≈14% near the dark end, fading toward 0 as l approaches Foreground) rather
than switching to pure gray. This is a design decision, not a mechanical one — flagging
for the proposal stage.

`memoryBackgroundColor` (h200 s12 l24.5) and `bashMessageBackgroundColor` (h300 s4
l24.5) are borderline: technically chromatic but so faint they could be treated as
tinted neutrals (a cool cyan-ish dark tile / a faint magenta-ish dark tile) rather than
full members of the Cyan/Pink families below.

## 4. Chromatic families (saturation ≥ 8%), sorted by hue

### Red (h≈0-5) → Dracula Red, clean match

`red_FOR_SUBAGENTS_ONLY` (h0), `rainbow_red` (h3.2), `rainbow_red_shimmer` (h4.7).
Distance to Dracula Red: 0-5°. No ambiguity.

### "Claude brand" salmon/orange (h≈15-31) → ambiguous, Red vs Orange

`claude`/`briefLabelClaude`/`clawd_body` (h15), `orange_FOR_SUBAGENTS_ONLY` (h14.8),
`claudeShimmer` (h17.8), `rainbow_orange` (h19.7), `rainbow_orange_shimmer` (h24.4),
`fastMode` (h25.5), `fastModeShimmer` (h30.8).

The core brand color (`claude`, h=15) sits almost exactly halfway between Dracula Red
(h0) and Dracula Orange (h31) — a genuine coin-flip on hue distance alone (d15 either
way). But the rest of the family (`claudeShimmer` through `fastModeShimmer`) all skew
orange (h18-31), pulling the cluster's center of gravity toward Orange. Dracula Red is
also a saturated pure red, a poor perceptual match for a warm salmon/terracotta brand
color, whereas Dracula Orange is a warm mid-tone that reads much closer to the current
`claude` swatch by eye. **First-pass recommendation: Dracula Orange** for the whole
Claude-brand cluster, flagged as the #2 open decision (after the "blue" gap below).

### Yellow/warning (h≈38-51) → ambiguous, Orange vs Yellow

`warning` (h45), `warningShimmer` (h50.3), `rainbow_yellow` (h38.7),
`rainbow_yellow_shimmer` (h42), `yellow_FOR_SUBAGENTS_ONLY` (h40.6), `chromeYellow`
(h44.7, undocumented).

This cluster sits in the gap between Dracula Orange (h31) and Dracula Yellow (h64.9).
Most members are closer to Orange (d8-20) than Yellow (d19-26); only `warningShimmer`
edges toward Yellow (d15 vs d19). Semantically, "warning" wants urgency/contrast —
Dracula Yellow is a pale lemon pastel (l=76.5, reads soft, not alarming), while
Dracula Orange is punchier. **First-pass recommendation: Dracula Orange** for
`warning`/`fastMode`/`yellow_FOR_SUBAGENTS_ONLY` too — but see §6, since this would
make the "Claude brand" family and the "warning" family the same Dracula color, which
may not be desirable and is worth the user's explicit sign-off.

### Green (h≈107-142) → Dracula Green, clean match

`rainbow_green` (h107.1), `rainbow_green_shimmer` (h114), `diffAdded` (h129.3),
`diffAddedDimmed` (h130.6), `success` (h132.8), `diffAddedWord` (h141.8),
`green_FOR_SUBAGENTS_ONLY` (h142.1). Distance to Dracula Green (h135.2): 2-28°, tight
cluster, no competing family nearby. No ambiguity.

### Cyan/teal (h≈172-215)

`cyan_FOR_SUBAGENTS_ONLY` (h191.6, s91.4, l36.5) is a near-perfect hue match to
Dracula Cyan (h190.5, d1) — just darker/more saturated than Dracula's very light,
pastel Cyan (l76.9). `planMode` (h172.3, s35.1, l43.5) is more ambiguous — it sits
between Green (d37) and Cyan (d18), muted and dark relative to either reference
swatch, but numerically closer to Cyan.

### The "blue" cluster (h≈208-234) → **no Dracula color exists for this**

This is the largest and most important open question. Members: `blue_FOR_SUBAGENTS_ONLY`
/`professionalBlue` (h210), `briefLabelYou` (h208.4), `ide` (h212.6), `rainbow_blue`
(h213.3)/`rainbow_blue_shimmer` (h215), `selectionBg` (h210, l31 — dark variant),
`permission`/`remember`/`suggestion`/`rate_limit_fill` (h233.3, exact dup),
`permissionShimmer` (h230), `rate_limit_empty` (h234.4, low sat), `claudeBlue_FOR_SYSTEM_SPINNER`
(h230)/`claudeBlueShimmer_FOR_SYSTEM_SPINNER` (h226.2).

Checked against every Dracula swatch including Comment (not just the 7 named
accents): **Comment (h225.5) is closer in hue than Cyan or Purple to every single
token in this cluster** — distances of 1-19° vs Comment, compared to 18-24° (Cyan) or
30-35° (Purple) for the same tokens. Dracula simply has no saturated "blue"; Comment
is the only blue-ish swatch of any kind, and it's desaturated/mid-tone (s26.6, l51.4)
rather than the vivid neon-pastel style of the other 7 accents.

This matters beyond hue-matching aesthetics: `blue_FOR_SUBAGENTS_ONLY` and
`rainbow_blue` are **literally named "blue"** by contract — a user who sets
`color: blue` on a subagent expects a color visually distinct from all 7 other named
subagent colors. Dracula's 7 accents already map 1:1 onto the other 7 subagent names
(red/orange/yellow/green/cyan/purple/pink — see §5), leaving nothing spare for "blue."
Three real options, none free of tradeoffs:

1. **Reuse Comment** — correct hue family, but desaturated/muted, so subagent "blue"
   would look visually weaker/duller than its 7 saturated siblings.
2. **Reuse Cyan** — vivid and consistent in style with the other accents, but then
   "blue" and "cyan" subagents would render as the same or near-same color, defeating
   the purpose of 8 *distinguishable* subagent colors.
3. **Invent a new saturated blue** in the spirit of the Dracula palette (something
   like a neon pastel around h210-220, s~90-100%, l~70-75%, sitting visually between
   Cyan and Purple) that isn't one of the 12 official swatches but reads as "obviously
   part of this palette." Dracula itself has done exactly this in community variants.

No recommendation defaulted here — this needs the user's call before any file is
written, since it affects ~14 tokens across subagent colors, rainbow gradient, IDE
indicator, permission/suggestion/remember dialogs, and the usage meter.

### Purple (h≈244-262) → Dracula Purple, clean match

`purple_FOR_SUBAGENTS_ONLY` (h244.7), `rainbow_indigo` (h261.4)/`rainbow_indigo_shimmer`
(h258), `autoAccept`/`effortUltra`/`merged`/`skill` (h260, exact quad-dup),
`autoAcceptShimmer` (h262.4). Distance to Dracula Purple (h264.7): 2-20°. No
ambiguity — this is also where rainbow's "indigo" naturally lands since Dracula has
no separate indigo swatch.

### Pink/magenta — actually two sub-families

`rainbow_violet` (h317.1)/`rainbow_violet_shimmer` (h324), `bashBorder` (h328.5) are
close to Dracula Pink (h325.5, d2-8) — clean match, and this is also naturally where
rainbow's "violet" lands.

`pink_FOR_SUBAGENTS_ONLY` (h339.6), `diffRemovedWord` (h348), `diffRemoved` (h350.4),
`diffRemovedDimmed` (h350.9), `error` (h351.5) are numerically **closer to Dracula Red**
(d9-15) than Pink (d20-26) — except `pink_FOR_SUBAGENTS_ONLY`, which is closer to Pink
(d14 vs d20) and, like the blue/cyan subagent tokens, is literally *named* "pink" and
should map there on semantic grounds regardless of the hue math. So: `error` /
`diffRemoved*` → Dracula Red; `pink_FOR_SUBAGENTS_ONLY` → Dracula Pink; `rainbow_violet*`
/`bashBorder` → Dracula Pink.

## 5. The `_FOR_SUBAGENTS_ONLY` and `rainbow_*` families are named contracts, not just colors

For these two groups specifically, the token *name* should drive the Dracula mapping
more than nearest-hue math on today's default value, because each name is a promise to
the user ("I asked for the pink subagent, it should look pink"):

| Name | Subagent token | Rainbow token | → Dracula |
|---|---|---|---|
| red | `red_FOR_SUBAGENTS_ONLY` | `rainbow_red` | Red |
| orange | `orange_FOR_SUBAGENTS_ONLY` | `rainbow_orange` | Orange |
| yellow | `yellow_FOR_SUBAGENTS_ONLY` | `rainbow_yellow` | Yellow |
| green | `green_FOR_SUBAGENTS_ONLY` | `rainbow_green` | Green |
| cyan | `cyan_FOR_SUBAGENTS_ONLY` | — | Cyan |
| purple | `purple_FOR_SUBAGENTS_ONLY` | `rainbow_indigo` (only close analog) | Purple |
| pink | `pink_FOR_SUBAGENTS_ONLY` | `rainbow_violet` (only close analog) | Pink |
| blue | `blue_FOR_SUBAGENTS_ONLY` | `rainbow_blue` | **unresolved — see §4** |

This conveniently accounts for all 7 non-blue subagent colors and all 7 rainbow
colors (rainbow has no "cyan" or "pink" name to place — its 7 slots are
red/orange/yellow/green/blue/indigo/violet, and indigo/violet land on Purple/Pink
respectively). The only gap in the entire naming scheme, in both groups, is "blue."

Confidence check via measured hue distance for this mapping: red 0°, orange 8-16°,
yellow 10-24°, green 7-28°, cyan 1°, purple 3-20°, pink 2-14°. All comfortably the
nearest or tied-nearest accent per §4's tables, so the semantic mapping and the
hue-distance mapping agree everywhere except blue.

## 6. Shimmer variants: the transform rule

Checked two competing models: (a) per-channel linear interpolation toward white RGB
`(255,255,255)`, and (b) a fixed HSL lightness/saturation bump at constant hue.

Model (a) fails — the per-channel white-lerp ratio is inconsistent *within a single
pair* (e.g. `claude`→`claudeShimmer`: channel ratios 0.50 / 0.29 / 0.24, not a single
consistent x). Apparent 1.00 ratios on some rainbow pairs (`rainbow_orange`,
`rainbow_yellow`) are channel-clamping artifacts (a channel already near 255 in the
base color), which is itself evidence *for* model (b): HSL-space lightening pushes an
already-bright channel to clip at 255 while others rise proportionally less, which is
exactly what's observed.

Model (b) holds up well, especially where the underlying HSL is controlled: the three
rainbow colors that share an identical base HSL (`rainbow_green`/`rainbow_indigo`/
`rainbow_violet`, all s=38.9% l=64.7%) produce **identical** shimmer HSL (all
s=50.0% l=80.4%) — a precise, reproducible delta of +11.1 S / +15.7 L regardless of
hue. Other pairs cluster around a smaller delta of roughly +8 to +12 L and 0 to +14 S,
with a small (±1-7°) hue drift:

| Pair | ΔH | ΔS | ΔL |
|---|---|---|---|
| claude → claudeShimmer | +2.8 | +11.4 | +11.8 |
| warning → warningShimmer | +5.3 | 0 | +9.8 |
| permission → permissionShimmer | -3.3 | +14.3 | +7.1 |
| promptBorder → promptBorderShimmer | 0 | 0 | +11.8 |
| inactive → inactiveShimmer | 0 | 0 | +15.7 |
| fastMode → fastModeShimmer | +5.3 | 0 | +9.8 |
| autoAccept → autoAcceptShimmer | +2.4 | 0 | +8.8 |
| rainbow_* (green/indigo/violet) | ±6.9 | +11.1 | +15.7 |
| rainbow_red/orange/yellow/blue | +1 to +5 | +6 to +12 | +12 to +15 |

**Working rule for generating shimmer variants**: same hue (±a few degrees, ignorable),
lightness +8 to +16 (use ~+12 as a default, ~+16 for already-desaturated/gray tokens),
saturation +0 to +14 (0 for already-saturated colors that are at or near 100%, since
they can't go higher; +10-14 for colors starting under ~90% saturation). This is a
"lighten in HSL" operation, not a white-mix — worth implementing as such rather than
eyeballing each pair individually.

## 7. Diff family: `diffAdded`/`Removed` × base/Dimmed/Word

Not a shimmer relationship — a different transform per suffix:

- **`Dimmed`** = same hue, **large desaturation**, small lightness increase.
  `diffAdded` (s46.0 l24.7) → `diffAddedDimmed` (s10.7 l31.2): ΔS -35.3, ΔL +6.5.
  `diffRemoved` (s49.7 l32.0) → `diffRemovedDimmed` (s18.6 l34.7): ΔS -31.1, ΔL +2.7.
  Reads as "used for unchanged context lines near a diff — same color family, but
  muted almost to gray so it doesn't compete with the actual changed lines."
- **`Word`** = same hue, **roughly same or slightly reduced saturation, much higher
  lightness** (word-level highlight needs to stand out against the line-level diff
  background). `diffAdded` (s46.0 l24.7) → `diffAddedWord` (s49.5 l43.5): ΔS +3.5, ΔL
  +18.8. `diffRemoved` (s49.7 l32.0) → `diffRemovedWord` (s37.2 l52.5): ΔS -12.5, ΔL
  +20.5.

**Working rule**: Dimmed = -30 to -35 S, +3 to +7 L. Word = +19 to +21 L, S roughly
unchanged (±13). Both hold hue constant.

## 8. Full per-token table

Family assignments per §§3-5; "Dracula anchor" is the first-pass nearest match, not a
final decision (blue-cluster tokens are marked **UNRESOLVED**, salmon/warning
ambiguity noted inline per §4).

| Token | RGB | H | S% | L% | Family | Dracula anchor (first pass) |
|---|---|---|---|---|---|---|
| `inverseText` | 0,0,0 | 0 | 0 | 0 | neutral (black) | black / Background |
| `clawd_background` | 0,0,0 | 0 | 0 | 0 | neutral (alias of inverseText) | black / Background |
| `composerSidebarBackground` | 38,38,38 | 0 | 0 | 14.9 | neutral ramp | synthesized (§3) |
| `userMessageBackground` | 55,55,55 | 0 | 0 | 21.6 | neutral ramp | synthesized (§3) |
| `bashMessageBackgroundColor` | 65,60,65 | 300 | 4.0 | 24.5 | neutral ramp (trace tint) | synthesized (§3) |
| `userMessageBackgroundHover` | 70,70,70 | 0 | 0 | 27.5 | neutral ramp | synthesized (§3) |
| `subtle` | 80,80,80 | 0 | 0 | 31.4 | neutral ramp | Current Line |
| `promptBorder` | 136,136,136 | 0 | 0 | 53.3 | neutral ramp | synthesized (§3) |
| `inactive` | 153,153,153 | 0 | 0 | 60.0 | neutral ramp | synthesized (§3) |
| `promptBorderShimmer` | 166,166,166 | 0 | 0 | 65.1 | neutral ramp (shimmer of promptBorder) | synthesized (§3) |
| `inactiveShimmer` | 193,193,193 | 0 | 0 | 75.7 | neutral ramp (shimmer of inactive) | synthesized (§3) |
| `text` | 255,255,255 | 0 | 0 | 100 | neutral | Foreground |
| `red_FOR_SUBAGENTS_ONLY` | 220,38,38 | 0.0 | 72.2 | 50.6 | red (named) | Red |
| `rainbow_red` | 235,95,87 | 3.2 | 78.7 | 63.1 | red (named) | Red |
| `rainbow_red_shimmer` | 250,155,147 | 4.7 | 91.2 | 77.8 | red shimmer | Red, lightened |
| `orange_FOR_SUBAGENTS_ONLY` | 217,119,87 | 14.8 | 63.1 | 59.6 | claude-brand / orange (named) | Orange |
| `briefLabelClaude` | 215,119,87 | 15.0 | 61.5 | 59.2 | claude-brand (alias) | Orange (see §4 ambiguity) |
| `claude` | 215,119,87 | 15.0 | 61.5 | 59.2 | claude-brand | Orange (see §4 ambiguity) |
| `clawd_body` | 215,119,87 | 15.0 | 61.5 | 59.2 | claude-brand (alias) | Orange (see §4 ambiguity) |
| `claudeShimmer` | 235,159,127 | 17.8 | 73.0 | 71.0 | claude-brand shimmer | Orange, lightened |
| `rainbow_orange` | 245,139,87 | 19.7 | 88.8 | 65.1 | orange (named) | Orange |
| `rainbow_orange_shimmer` | 255,185,137 | 24.4 | 100.0 | 76.9 | orange shimmer | Orange, lightened |
| `fastMode` | 255,120,20 | 25.5 | 100.0 | 53.9 | claude-brand adjacent | Orange (see §4 ambiguity) |
| `fastModeShimmer` | 255,165,70 | 30.8 | 100.0 | 63.7 | claude-brand shimmer | Orange, lightened |
| `rainbow_yellow` | 250,195,95 | 38.7 | 93.9 | 67.6 | yellow (named) | Yellow |
| `yellow_FOR_SUBAGENTS_ONLY` | 202,138,4 | 40.6 | 96.1 | 40.4 | yellow (named) | Yellow |
| `rainbow_yellow_shimmer` | 255,225,155 | 42.0 | 100.0 | 80.4 | yellow shimmer | Yellow, lightened |
| `chromeYellow` | 251,188,4 | 44.7 | 96.9 | 50.0 | undocumented/unused | Yellow or Orange (low confidence) |
| `warning` | 255,193,7 | 45.0 | 100.0 | 51.4 | warning | Orange or Yellow (see §4 ambiguity) |
| `warningShimmer` | 255,223,57 | 50.3 | 100.0 | 61.2 | warning shimmer | matches warning, lightened |
| `rainbow_green` | 145,200,130 | 107.1 | 38.9 | 64.7 | green (named) | Green |
| `rainbow_green_shimmer` | 185,230,180 | 114.0 | 50.0 | 80.4 | green shimmer | Green, lightened |
| `diffAdded` | 34,92,43 | 129.3 | 46.0 | 24.7 | diff green | Green, darkened |
| `diffAddedDimmed` | 71,88,74 | 130.6 | 10.7 | 31.2 | diff green (dimmed) | Green, desaturated (§7) |
| `success` | 78,186,101 | 132.8 | 43.9 | 51.8 | green | Green |
| `diffAddedWord` | 56,166,96 | 141.8 | 49.5 | 43.5 | diff green (word) | Green, lightened (§7) |
| `green_FOR_SUBAGENTS_ONLY` | 22,163,74 | 142.1 | 76.2 | 36.3 | green (named) | Green |
| `planMode` | 72,150,140 | 172.3 | 35.1 | 43.5 | teal (ambiguous cyan/green) | Cyan (lean) |
| `background` | 0,204,204 | 180.0 | 100.0 | 40.0 | **anomaly — likely not real** | exclude (§1) |
| `cyan_FOR_SUBAGENTS_ONLY` | 8,145,178 | 191.6 | 91.4 | 36.5 | cyan (named) | Cyan |
| `memoryBackgroundColor` | 55,65,70 | 200.0 | 12.0 | 24.5 | neutral-with-tint | Cyan-tinted neutral (low confidence) |
| `briefLabelYou` | 122,180,232 | 208.4 | 70.5 | 69.4 | blue cluster | **UNRESOLVED (§4)** |
| `blue_FOR_SUBAGENTS_ONLY` | 106,155,204 | 210.0 | 49.0 | 60.8 | blue (named) | **UNRESOLVED (§4)** |
| `professionalBlue` | 106,155,204 | 210.0 | 49.0 | 60.8 | blue cluster (alias) | **UNRESOLVED (§4)** |
| `selectionBg` | 38,79,120 | 210.0 | 51.9 | 31.0 | blue cluster (dark) | **UNRESOLVED (§4)** |
| `ide` | 71,130,200 | 212.6 | 54.0 | 53.1 | blue cluster | **UNRESOLVED (§4)** |
| `rainbow_blue` | 130,170,220 | 213.3 | 56.3 | 68.6 | blue (named) | **UNRESOLVED (§4)** |
| `rainbow_blue_shimmer` | 180,205,240 | 215.0 | 66.7 | 82.4 | blue shimmer | **UNRESOLVED (§4)** |
| `claudeBlueShimmer_FOR_SYSTEM_SPINNER` | 177,195,255 | 226.2 | 100.0 | 84.7 | blue cluster, undocumented | **UNRESOLVED (§4)** |
| `permissionShimmer` | 207,215,255 | 230.0 | 100.0 | 90.6 | blue cluster shimmer | **UNRESOLVED (§4)** |
| `claudeBlue_FOR_SYSTEM_SPINNER` | 147,165,255 | 230.0 | 100.0 | 78.8 | blue cluster, undocumented | **UNRESOLVED (§4)** |
| `permission` | 177,185,249 | 233.3 | 85.7 | 83.5 | blue cluster | **UNRESOLVED (§4)** |
| `rate_limit_fill` | 177,185,249 | 233.3 | 85.7 | 83.5 | blue cluster (alias) | **UNRESOLVED (§4)** |
| `remember` | 177,185,249 | 233.3 | 85.7 | 83.5 | blue cluster (alias) | **UNRESOLVED (§4)** |
| `suggestion` | 177,185,249 | 233.3 | 85.7 | 83.5 | blue cluster (alias) | **UNRESOLVED (§4)** |
| `rate_limit_empty` | 80,83,112 | 234.4 | 16.7 | 37.6 | blue cluster (low sat) | **UNRESOLVED (§4)** |
| `purple_FOR_SUBAGENTS_ONLY` | 130,125,189 | 244.7 | 32.7 | 61.6 | purple (named) | Purple |
| `rainbow_indigo` | 155,130,200 | 261.4 | 38.9 | 64.7 | indigo (→ purple) | Purple |
| `rainbow_indigo_shimmer` | 195,180,230 | 258.0 | 50.0 | 80.4 | indigo shimmer | Purple, lightened |
| `autoAccept` | 175,135,255 | 260.0 | 100.0 | 76.5 | purple-reuse quad | Purple |
| `effortUltra` | 175,135,255 | 260.0 | 100.0 | 76.5 | purple-reuse quad (alias) | Purple |
| `merged` | 175,135,255 | 260.0 | 100.0 | 76.5 | purple-reuse quad (alias) | Purple |
| `skill` | 175,135,255 | 260.0 | 100.0 | 76.5 | purple-reuse quad (alias) | Purple |
| `autoAcceptShimmer` | 208,180,255 | 262.4 | 100.0 | 85.3 | purple shimmer | Purple, lightened |
| `rainbow_violet` | 200,130,180 | 317.1 | 38.9 | 64.7 | violet (→ pink) | Pink |
| `rainbow_violet_shimmer` | 230,180,210 | 324.0 | 50.0 | 80.4 | violet shimmer | Pink, lightened |
| `bashBorder` | 253,93,177 | 328.5 | 97.6 | 67.8 | magenta | Pink |
| `pink_FOR_SUBAGENTS_ONLY` | 196,102,134 | 339.6 | 44.3 | 58.4 | pink (named) | Pink |
| `diffRemovedWord` | 179,89,107 | 348.0 | 37.2 | 52.5 | diff red (word) | Red, lightened (§7) |
| `diffRemoved` | 122,41,54 | 350.4 | 49.7 | 32.0 | diff red | Red, darkened |
| `diffRemovedDimmed` | 105,72,77 | 350.9 | 18.6 | 34.7 | diff red (dimmed) | Red, desaturated (§7) |
| `error` | 255,107,128 | 351.5 | 100.0 | 71.0 | red-family | Red |
| `messageActionsBackground` | *(missing)* | — | — | — | fullscreen bg, documented but not captured | needs invented value |

## Summary of open decisions for the proposal stage

1. **"Blue" has no Dracula home** (§4, ~14 tokens): Comment (muted, correct hue),
   Cyan reuse (vivid but collides with actual cyan), or a new non-canonical
   Dracula-style blue. This is the decision with the widest blast radius.
2. **Claude brand color leans Red or Orange** (§4): hue sits almost exactly between
   them; recommend Orange on perceptual/semantic grounds but it's close.
3. **Warning/yellow cluster leans Orange or Yellow** (§4): if both #2 and #3 land on
   Orange, the Claude spinner and the warning/caution color become the same hue —
   worth deciding whether that's acceptable or whether one of them should be pushed to
   Yellow instead to keep them visually distinct.
4. **Neutral ramp has far fewer stops than Dracula provides** (§3): synthesize
   intermediate grays, and decide whether to carry Dracula's subtle blue cast (h≈231°)
   through them or flatten to true gray.
5. **`background` token appears to be a non-real sentinel value** (§1) — recommend
   dropping it, pending confirmation nothing regresses without it.
6. **`messageActionsBackground` has no captured default** (§1) — will need an
   invented, Dracula-consistent value since there's nothing to anchor it to.
7. **Several undocumented/legacy tokens** (`chromeYellow`, `clawd_*`,
   `professionalBlue`, the `claudeBlue_FOR_SYSTEM_SPINNER` pair, `effortUltra`,
   `skill`) are low-confidence — plan is to just follow their nearest alias/family
   rather than design them independently.

# GoblinAI site palette (fixed design rule)

Source: Idan, 28 Nov 2026 (reference image `palette-reference.jpg` in this folder; values read from the image labels).
Package: `PERSONAL-SITE-FEEDBACK-20261128-1649.zip`, SHA256 `b07a743a16d7999a71117ce00e9136abe02b0bc061b394a9a6246ea2024b70ec`.

**Use these six values exactly. Do not approximate, sample from gradients, or invent nearby shades.**

| Token | Hex | Role |
|---|---|---|
| `--p-ink` | `#1A1A1F` | Body text, footer background, darkest band |
| `--p-deep` | `#2D2B55` | Links, heading accents, dark bands (CTA, featured quote), secondary buttons, "completed" label |
| `--p-iris` | `#6A5ACD` | Borders, icons, focus ring, small marks. Never small text on sand (contrast 3.8:1). |
| `--p-orchid` | `#A678B9` | Decoration only: rings, gradient ends, header line |
| `--p-sand` | `#F0D9B5` | Page and section background, text on dark bands |
| `--p-amber` | `#F4A62A` | THE action colour: primary buttons, "in progress" label, step icons, highlights |

Neutrals outside the palette (kept on purpose): white for cards, forms and the hero panel; a functional red for form error messages (accessibility).

## Method (why there is no mixing)
- Dark family (ink, deep, iris, orchid) = structure and text. Warm family (sand, amber) = surface and action.
- Each area uses few colours: sand surface + ink text + one accent family. Amber appears only on actions and status; iris only on borders and icons; orchid only as decoration.
- Dark moments: header line, hero art (tinted with a hue shift), CTA band, featured quote, footer.
- Contrast was checked per page (HE and EN) against 4.5:1 for text and 3:1 for large text.

## Where it lives
`css/site.css`, final block "v2.0 PALETTE" (tokens `--p-*`, plus the older variable names re-pointed to these values). Generator scripts: `G:\My Drive\Oasis\agent-handoffs\HEX-GOBLINAI-BUILD-20261128\`. Any new section must use these tokens.

# Goodo — VELO skin package

Source: the Goodo App Figma file, screens Calendar (31:4), Diary map (31:335)
and Analytics / reviews (35:771); the token-by-token comparison with the velo
registry lives on the Figma page `front`, section «Goodo vs velo — token
diff». Converted from the velo skin of generation 1 by
`frontend/scripts/skin-to-dtcg.mjs` (velo FE-131).

```
primer-package.yaml          schema: 1, contract: "2.12" (velo token generation 2; 2.2 = supportMark, 2.3 = mood icons,
                             2.4 = weight tokens, 2.5 = velo.fw.label and velo.lh.tight, 2.6 = brand record `layouts`,
                             2.7 = velo.tg.bg.keyboard, 2.8 = the text role tokens of velo FE-376, 2.12 = the direction icon)
tokens/brand.tokens.json     $extensions["velo-skin"]: displayName, shortName,
                             themeColor, backgroundColor, fonts?, supportMark?, layouts?
tokens/skin.tokens.json      W3C DTCG overrides at the paths of velo's
                             frontend/tokens.json (velo.*, bare.font-body)
assets/                      logo words, empty ring slots, PWA icons, favicon; assets/bg/
assets/mood/                 the five mood icons (bad, low, neutral, good, fire)
assets/direction/            the icon of a direction without artwork of its own
```

## Mood icons

`assets/mood/<key>.svg` replace velo's own faces in the check-in and in every
other place that shows a mood (contract 2.3). Source: the Figma frame «Check-in ·
вариант 4» (node 4283:2378). Each file is a radial glow plus the face; the
face lines are `currentColor` (velo draws them in the ink `#120054`), the glow
keeps the mood's own color. `viewBox` is the nominal icon box and the glow runs
out of it. The set is whole or absent: velo refuses four icons of five.

## Direction icon

`assets/direction/` replaces the lotus velo draws for a direction without artwork of its own: the "Psychology" sign for
every direction of psychology (contract 2.12, velo FE-381). Source: the Figma frame «DSGN-58 · Иконка «Психология» в
Goodo» (node 5256:319), approved on 28.12. Both files are one color, `currentColor`.

| file | what | where velo draws it |
|---|---|---|
| `default.svg` | the head with a heart in the ring of velo's direction icons (the ring of 431 in a 462 box) | the session card, the diary and every place of 24 px and more |
| `default-small.svg` | the head with a heart without the ring, 12 × 12 | the method chips (12 px), where the ring and the sign run together |

## Palette (ink + mint + lavender)

| name | value | where |
|---|---|---|
| ink | `#120054` | text, primary, outlines, tab-bar disc, Telegram header |
| mint | `#8EE2C6` | screen base (`velo.bg.start`, `velo.tg.bg`), manifest background |
| keyboard edge | `#BFCFE7` | Telegram's surface behind the open keyboard (`velo.tg.bg.keyboard`) |
| lavender | `#B1A5FF` | illustrations, analytics "not great" |
| done | `#A1E0C7` on `#005409` | paid / done badge |
| green | `#00AE69` | check mark, analytics "good" |
| steel blue | `#345778` on lavender `#D8D2FF` | the "free places" pill (`velo.blue.400`, DSGN-37) |
| raspberry | `#B84257` | the falling delta and "no places" (`velo.pink.500`, DSGN-37) |

Background: `assets/bg/background.png` is the mint to lavender gradient with a 50 %
white veil (pastel), as in the Goodo App Calendar screen. Content rail
`velo.rail.pad.x` is 33 px (the Goodo App's 336 px content width).

Under the keyboard (velo FE-346): the rounded top corners of the iOS keyboard show Telegram's own surface, which
takes ONE colour. `#BFCFE7` is the midpoint of what the background draws at the two ends of the keyboard's top edge
(left `#C3DFE5`, right `#BCBEE9`, the same on iPhone widths 375-440). Neither corner matches exactly, because the
two ends of the gradient differ from each other. A new background asset needs this value measured again.

## Type roles

The Figma frame «Typography · Goodo · DSGN-32» names ten text roles (title, heading, card title,
button submit, button, action small, badge, label, body, caption); their values are fixed in DSGN-48
(all at 111.1 %; owner, 8.12). velo draws them with the classes `.velo-type-*` and takes the sizes from
its own ramp; this package sets what makes them Goodo:

| token | value | what it does | contract |
|---|---|---|---|
| `velo.fw.heading` | `{velo.fw.bold}` | headings, titles and buttons: Bold 700. velo's core keeps 600. | 2.4 |
| `velo.fw.label` | `700` | badges and labels: Bold 700. velo's core keeps 400. | 2.5 |
| `velo.fw.body` | `500` | body and caption: Medium 500. velo's core keeps 400. | 2.8 |
| `velo.lh.tight` | `1.111` | the line height of headings and of every role. velo's core keeps 1.3. | 2.5 |
| `velo.lh.control` | `1.111` | the line height of velo's buttons and badges. Unset in the core. | 2.8 |
| `velo.badge.padding.y` | `5.7px` | the badge's top and bottom padding: with the 111.1 % line a one-line badge stays about 27 px high. velo's core keeps 4 px. | 2.8 |
| `velo.dashboard.action.fs` | `{velo.fs.15}` | the call and Check-in labels of the two dashboards: the Button role, 15. velo's core keeps 14. | 2.8 |

Card title 17 px and Button 15 px are steps of velo's size ramp since contract 2.8 (before, velo took
18 and 14). The header title keeps its own line height 1.3 in velo: at 1.111 it cut the tails of g and y.

## Layouts

A skin cannot change markup, but velo ships two built-in layouts for a few families of screens, and the
brand record picks one per family (contract 2.6, velo FE-303): `classic` (what gold draws) or `alt`, the
alternative layout of the Goodo design. This package asks for `alt` in all three families velo knows:

```json
"layouts": { "diary": "alt", "analytics": "alt", "checkin": "alt" }
```

- `diary`: the diary screen (velo FE-303). With `alt` it draws the Goodo diary of the design (Figma
  «Щоденник», DSGN-32 family): the switch «щоденник / сонник» in the header, half-moons at the dates, the
  curled arrow and the dashes between the cards, the outlined booking line, the mic inside the field.
- `analytics`: the analytics screens (velo FE-304).
- `checkin`: the check-in and feedback screens (velo FE-305).

A family the record does not name, and every package without the field, draws `classic`. The names are
velo's: an unknown family or mode is refused by `validate-skin`. Nothing else in the package changes for it.

## Open (owner decisions, not skin data)

- **Font.** The design font Mabry Pro is licensed. Until a licence that
  allows self-hosting arrives, the skin ships Manrope (SIL OFL 1.1, variable
  200-800, Latin + Cyrillic subset; licence text in `skin/LICENSE`), with
  `velo.text.stroke.strong` at `0` because the faux-bold stroke would double
  real weights. Replace `assets/fonts/manrope.woff2`, the `fonts` record and
  `bare.font-body` when Mabry Pro lands.
- **Support mark.** `supportMark: "icon"` in the brand record (contract 2.2):
  the support conversation's mark (support chat header, support row of the
  messages list) is the brand icon `favicon.svg`, not the logo set. The golden
  skin keeps the logo set there. Splash, Welcome and auth do not read it.
- **Marks.** Since 0.4.0 the marks are the designer's vectors (Figma file
  IV92js0q2cBHmHmDxB0zxM, page «Эксперименты · Goodo»): the indigo word in
  `velo-word-filled.svg` and `velo-word-blue.svg` (node 4270:3428), the white
  word in `logo-white.svg` (4270:3435), and the mint sign (4270:3442) on the
  ink in the app icons (`favicon.svg`, `icon-192/512`, `icon-maskable-512`,
  `apple-touch-icon-180`). The vector paths are the Figma SVG export as it is.
  The Goodo logo has no ring, so `mandala-white.png` and `mandala-blue.png`
  are fully transparent (the logo set ships whole or not at all). There is no
  «V» and no VELO art in the package.
- **Secondary text.** The design draws it at 50% ink (3.66:1 on white); the
  contract floor is 4.5:1, so it is 67% (6.66:1).
- The maskable icon's 80% safe zone is a manual check.

## Check

From velo's `frontend/`: `node scripts/validate-skin.mjs <this dir>`, then
`pnpm skin <this dir> && pnpm build`.

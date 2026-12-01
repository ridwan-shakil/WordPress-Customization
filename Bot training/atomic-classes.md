# ellinaki.com – Elementor 4 (Atomic) global classes & variables
Read via REST (GET only). 57 classes, 32 variables. Breakpoints used: desktop (base), mobile (<=767px); tablet exists but only wrapper-all has a (empty) tablet override. "Desktop" values apply to all sizes unless a mobile row says otherwise. `$x` = global variable.

## Variables (32)
| Group | Name | Type | Value |
|---|---|---|---|
| Font | font-1 | font | Fraunces (headings) |
| Font | font-2 | font | Quicksand (body) |
| Colour | color-primary | colour | #F57C00 orange |
| Colour | color-secondery (sic) | colour | #0D387D navy |
| Colour | color-accent #121212, color-text #323232, color-muted #4d4d4d, color-bg #f5f7fa, color-bg2 #e3e3e3, color-white #ffffff, color-black #000000 | colour | |
| Text size | text-sm | custom size | clamp(0.8rem,0.75rem+0.2vw,0.9rem) |
| | text-md | | clamp(1rem,0.95rem+0.3vw,1.1rem) |
| | text-lg | | clamp(1.125rem,1.05rem+0.4vw,1.25rem) |
| | text-xl | | clamp(1.25rem,1.1rem+0.6vw,1.5rem) |
| Heading size | heading-xs | | clamp(1.375rem,1.2rem+0.7vw,1.75rem) |
| | heading-sm | | clamp(1.5rem,1.25rem+1vw,2rem) |
| | heading-md | | clamp(1.75rem,1.4rem+1.5vw,2.5rem) (28→40px) |
| | heading-lg | | clamp(2.125rem,1.7rem+1.8vw,3rem) |
| | heading-xl | | clamp(2.5rem,1.9rem+2.5vw,3.75rem) |
| | heading-xxl | | clamp(3rem,2.2rem+3vw,4.5rem) |
| Spacing | Space-0 (capital S!) | size | 0px |
| | space-1 | custom size | clamp(0.5rem,0.4rem+0.3vw,0.75rem) (8–12px) |
| | space-2 | | clamp(1rem,0.8rem+0.5vw,1.5rem) (16–24px) |
| | space-3 | | clamp(1.5rem,1.2rem+1vw,2rem) (24–32px) |
| | space-4 | | clamp(2rem,1.5rem+2vw,3rem) (32–48px) |
| | space-5 | | clamp(3rem,2rem+3vw,4rem) (48–64px) |
| | space-6 | | clamp(4rem,2.5rem+4vw,5rem) (64–80px) |
| Radius | radius-sm 4px, radius-md 8px, radius-lg 12px, radius-xl 20px | size | |

## Classes by group
### Layout / section
| Class | Styles |
|---|---|
| section-xl | padding top+bottom $space-6 |
| section-lg | padding top+bottom $space-5 (no mobile override; clamp scales it) |
| section-md | padding top+bottom $space-4 (desktop and mobile); desktop also justify-content:center |
| section-sm | padding top+bottom $space-3 (desktop and mobile) |
| wrapper | max-width 1250px, margin-inline auto, padding-inline $space-1, padding-block 0, align-items:center (mobile: only a background-clip reset) |
| wrapper-all | max-width 1200px, margin-inline auto, padding-inline $space-2 (tablet override empty). Unused |
| flex | display:flex |
| flex-col | display:flex; direction column |
| flex-row | display:flex; direction row; MOBILE: direction column (so it already stacks on mobile) |
| flex-row-mobile | MOBILE only: direction column (the "stack on mobile" class; there is NO class called flex-col-mobile) |
| flex-wrap | flex-wrap:wrap; MOBILE: direction row |
| items-center | align-items:center |
| justify-center / justify-between | justify-content center / space-between (justify-between also clears background colour) |
| center-all | text-align center + flex + justify center + align center |

### Gap
| gap-0 | gap $Space-0 (0) |
|---|---|
| gap-1 | gap $space-1 (8–12px) |
| gap-2 | gap $space-2 (16–24px) **and flex 3 1 0px** (hidden side effect: also sets grow 3 / basis 0) ; MOBILE: direction column |
| gap-3 | gap $space-3 |
| gap-4 | gap $space-4 |
| gap-5 | gap $space-5; MOBILE: direction column |
| gap-6 | gap $space-6 |

### Flex sizing (flex-basis family) – only these exist, there are NO classes like "1 0 350px"
| Class | flex grow / shrink / basis |
|---|---|
| flex-grow-1 | 1 / unset / unset |
| flex-grow-2 | 2 / unset / unset |
| flex-grow-3 | 3 / unset / unset |
| card | grow 1, basis 300px (shrink unset) + direction column |
| testing-css | grow 1, basis 500px (looks like a test class) |
| gap-2 | grow 3, basis 0px (side effect) |
| clients-card | width 45%, flex unset; mobile direction row |
Total flex-sizing classes: 3 pure (flex-grow-1/2/3) + 4 with embedded flex values. Fluid pattern (per owner): set the flex-basis locally (e.g. 1 0 350px) on children inside a flex-wrap parent: ~4 cols desktop, 2 tablet, 1 mobile; use flex-grow-1 for equal one-direction layouts and flex-row-mobile/flex-row to stack.

### Typography
| Class | Styles |
|---|---|
| heading-xl | $font-1 Fraunces, weight 900, $heading-xl |
| heading-lg | Fraunces, 700, $heading-lg |
| heading-md | Fraunces, 600, $heading-md |
| heading-sm | only font-size $heading-sm (no font family/weight) |
| text-xl | weight 400, $text-xl |
| text-lg | font-size $text-lg only |
| text-md | Quicksand ($font-2), 400, $text-md, **padding-bottom 20px** (side effect) |
| text-sm | font-size $text-sm only |
| text-muted | colour $color-muted |
| text-center | text-align center |
| font-1 / font-2 | font-family Fraunces / Quicksand |

### Card / radius / background / spacing
| Class | Styles |
|---|---|
| radius-sm/md/lg/xl | border-radius $radius-* (4/8/12/20px) |
| card | direction column, grow 1, basis 300px (no bg/shadow/radius) |
| bg-1 | background $color-secondery (navy), padding 0, align-content space-around; mobile align-items center |
| bg-2 | background $color-bg (#f5f7fa); mobile direction column |
| form-input | radius $radius-md, 2px solid #d4d4d4, bg #f7f9fa |
| p0 | padding $Space-0; p-1/p-2/p-3 padding $space-1/2/3 (all sides) |
| pt-4 / pb-4 | padding-top / padding-bottom $space-4 |
| m-1 / m-2 | margin $space-1 / $space-2 |
| No shadow classes exist. |

### Buttons
| btn | weight 700, $text-md, padding $space-1 / $space-2, margin-top $space-1, inline-block, align-self start, custom CSS cursor:pointer |
|---|---|
| btn-primary | white text, bg $color-primary, 1px primary border, radius $radius-sm; hover: primary text, white bg, 0 0 10px primary shadow |
| btn-secondery | weight 700, white text, bg $color-secondery (navy) (no radius/border) |
| btn-primary-r | weight 700, $text-md, primary text, white bg, 1px primary border, radius-sm (outline version) |
| btn-secondery-r | same but navy |
| button | Fraunces, $text-md, #e9e9e9 on #181818, padding 20/35px, radius 13px, align-self start (hardcoded colours: legacy) |

### Others
cart – empty, no styles. clients-card, testing-css – look like leftover tests.

## Odd things
- "secondery" typo in color-secondery, btn-secondery, btn-secondery-r; "Space-0" has capital S; wrapper max 1250px vs wrapper-all 1200px (and the user's design target of 1140 is not used).
- No flex-col-mobile and no flex-basis classes: flex-row-mobile is the stack class; basis must be set locally.
- Side effects: gap-2 sets flex 3 1 0; text-md adds 20px bottom padding; flex-row, gap-2, gap-5 stack on mobile; flex-wrap sets row on mobile; justify-between clears bg colour; section-md also centres content.
- Inconsistent: heading-sm has no font; heading-lg weight 700 vs md 600 vs xl 900; section-lg has no mobile variant (the clamp handles it); no tablet overrides anywhere meaningful.
- Used on template 200 (18 of 57): text-sm 4, flex-row 3, gap-1 2, items-center 4, radius-lg 2, flex-grow-1 3, card 1, p-3 1, flex-col 3, gap-2 2, heading-lg 1, text-md 4, btn-primary 1, gap-4 1, wrapper 2, gap-3 1, section-lg 2, heading-md 4. The other 39 show no usage on any page (unused by Elementor's usage endpoint).

# How to build with Elementor 4 (Atomic editor) on ellinaki.com

Read this fully before touching any template. It is the owner's (Maidul's) build method. Follow it exactly.
Full class and variable reference (57 classes, 32 variables): atomic-classes.md (same folder). Re-read the live list before each job, because it can change.

## 0. Golden rules
1. Use only the Elementor 4 Atomic editor and its widgets. No custom code (CSS, PHP, JS) without Maidul's explicit approval. If a feature truly can't do the job, explain why and wait.
2. Use the existing global classes and global variables (colours, fonts, sizes, spacing, radius) for almost everything.
3. NEVER edit a global class. Never change a style field while a class is selected or highlighted in the Style tab. Class edits apply to every element that uses the class and can break the whole site. If a class is close but not exact, leave the class alone and set a LOCAL style on that element.
4. Creating new classes is allowed, but only a few, and only when the same look will be reused (for example a new card or a new gap pattern). Name them in the same style as the existing ones (lowercase, hyphens). Ask first if unsure.
5. Colours and fonts come from the global variables. Never type a hex value or a font name when a variable exists. Navy is `color-secondery` (the typo is in the kit, keep using it as spelled). Orange is `color-primary`. Headings use `font-1` (Fraunces), body uses `font-2` (Quicksand).
6. Work one topic at a time: propose a plan, wait for approval, build, report with screenshots, then wait.
7. Every ACF placeholder starts with "e.g.". Follow the client's field naming (`cmn_`, `wotd_`, `res_`). Never rename existing fields.
8. Take screenshots before and after on desktop and mobile. Check English and Greek pages.

## 1. The standard page skeleton
Every full-width section is built the same way:

```
Section container      class: section-lg   (vertical padding space-5, 48 to 64px)
  Flexbox container    class: wrapper      (max width 1250px, centred, side padding space-1)
     rows / columns inside, with gap classes
```

- Main section: `section-lg` for normal sections. Use `section-xl` (64 to 80px) for a hero or a very airy section, `section-md` (32 to 48px) or `section-sm` (24 to 32px) for tighter strips. Watch out: `section-md` also centres content.
- The section's background colour comes from a variable, local style (for example `color-bg` for the light grey-blue, or the `bg-2` class for that colour). `bg-1` is navy.
- Inside the section, add ONE flexbox with the `wrapper` class. Everything else goes inside the wrapper. This keeps content width and side padding identical on every section.
- Do not set paddings on the section or wrapper locally unless a section truly needs to differ. Local overrides are the exception.

## 2. Layout with the flex classes
Use classes for direction, wrapping and gaps, and set sizing locally.

| Need | Use |
|---|---|
| Stack items vertically | `flex-col` |
| Items in a row (it stacks on mobile by itself) | `flex-row` |
| Row on desktop and tablet, column on mobile only | `flex-row-mobile` (this is the real "stack on mobile" class; there is no class called `flex-col-mobile`) |
| Let items wrap onto new lines | `flex-wrap` (sets wrap; on mobile it sets direction row) |
| Centre vertically or horizontally | `items-center`, `justify-center`, `justify-between`, or `center-all` for both |
| Space between children | `gap-0` to `gap-6` (see below) |

### Gap scale (row and column gap)
| Class | Size |
|---|---|
| gap-0 | 0 |
| gap-1 | 8 to 12px |
| gap-2 | 16 to 24px (side effect: also sets flex 3 1 0px and stacks on mobile, so only use it deliberately) |
| gap-3 | 24 to 32px |
| gap-4 | 32 to 48px |
| gap-5 | 48 to 64px (also stacks on mobile) |
| gap-6 | 64 to 80px |

Rule of thumb: tight related items (icon and label) `gap-1`; heading to content `gap-3`; columns of cards `gap-2` or `gap-3`; big blocks inside a section `gap-4`. If you need a gap that comes with no side effect, set the gap locally from the spacing variable (`space-1` to `space-6`) instead of using `gap-2` or `gap-5`.

## 3. Fluid columns with flex-basis (no media queries)
The owner's method: wrapping rows where each child has a flex value of grow, shrink, basis.

1. Parent: a flexbox with `flex-wrap` and a gap class (`gap-2` or `gap-3`, or a local variable gap).
2. Children: set the flex sizing LOCALLY on each child (Style tab, Size, Flex: grow, shrink, basis). There are no basis classes for this, so do not hunt for them. Only `card` (grow 1, basis 300px) and `testing-css` carry a basis.
3. Equal-width columns that adapt by themselves: `1 0 350px` means grow 1, do not shrink, start at 350px. The row fits as many 350px cards as the width allows and wraps the rest. For about 4 columns on desktop, 2 on tablet and 1 on mobile, pick a basis near a quarter of the wrapper width (about 260 to 280px) and test: at 1250px about 4 fit, at tablet about 2, at mobile 1.
4. One-direction layouts (a single row or a single column of equal parts): use `1 0 0`. Change only the grow value for proportion: `1 0 0` and `2 0 0` gives a one-third and two-thirds split. `flex-grow-1`, `flex-grow-2` and `flex-grow-3` set only the grow value if you want a class for it.
5. To force everything into a column on mobile (for example hero columns), put `flex-row-mobile` on the parent.
6. Always check three widths: about 1280, 768 and 390.

Tips: set `min-width: 0` on children that contain long text or images so they can shrink; use `max-width: 100%` on images; never use fixed pixel widths on the columns of a fluid row.

## 4. Typography
| Use | Class |
|---|---|
| Section headings | `heading-md` (Fraunces 600, 28 to 40px). Page title or hero: `heading-lg`. Small headings: `heading-sm` or `heading-xs` (note: `heading-sm` sets size only, so add `font-1` for Fraunces) |
| Body text | `text-md` (Quicksand, 16 to 17.6px, adds 20px bottom padding). Larger intro text: `text-lg`, small print: `text-sm` (size only; add `font-2`) |
| Muted text | `text-muted` |
| Centred text | `text-center` |
| Fonts | `font-1` (Fraunces) and `font-2` (Quicksand) |

Heading colour: navy `color-secondery`, set locally with the variable. Do not type sizes in px.

## 5. Cards, radius, backgrounds, buttons
- Radius: `radius-sm` 4px, `radius-md` 8px, `radius-lg` 12px, `radius-xl` 20px. Cards use `radius-lg`.
- `card`: a column with grow 1 and basis 300px. It has no background, shadow or radius. Add `radius-lg`, then set a white background and a soft shadow as local styles. There are no shadow classes. If the shadow will be reused a lot, ask before creating one.
- Padding and margin helpers: `p-1`, `p-2`, `p-3`, `pt-4`, `pb-4`, `p0`, `m-1`, `m-2`.
- Buttons: add `btn` plus a colour class. `btn-primary` is orange filled, `btn-secondery` navy filled, `btn-primary-r` and `btn-secondery-r` are the outline versions. Do not use the legacy `button` class.
- Form fields: `form-input`.

## 6. Dynamic content (ACF) inside the atomic layout
- Texts, images and links are bound with dynamic tags to ACF fields. Bind headings, paragraphs and images to the field, and use display conditions to hide a section when its switch (for example `cmn_show_faqs`) is not "1".
- Backgrounds from a field: a container background image is baked into Elementor's cached CSS and goes stale when the field changes. Use an Atomic Image widget bound to the field, positioned absolute inside a relative, overflow hidden container (z-index -1, 100% size, object-fit cover). The bottom banner section is the working example.
- Options-page fields are shared across the whole site. Post fields differ per post. Choose the right source when binding.
- Static English text in a template cannot be translated. All visible text should come from fields.

## 7. Safe working routine
1. Read the live class list first (REST read or the class manager) and re-check the names you plan to use.
2. Select the element, not the class. In the Style tab, only add or remove classes from the class field. Make every visual tweak in the local styles.
3. After a change, check the preview on desktop, tablet and mobile.
4. Publish, then clear Elementor's cache (Elementor, Tools, Clear Files and Data) so the front end is not stale.
5. If the editor hangs, open a fresh wp-admin tab and retry. Do not restore a backup unless Maidul asks.
6. Report what changed with the real values and screenshots.

## 8. Known quirks of this kit (read the full reference for details)
- Typos: `color-secondery`, `btn-secondery`, `btn-secondery-r`, and `Space-0` has a capital S. Keep using the names as they are.
- `gap-2` also sets grow 3 and basis 0; `gap-2`, `gap-5` and `flex-row` stack on mobile; `text-md` adds 20px bottom padding; `justify-between` clears the background colour; `section-md` centres content.
- `wrapper` is 1250px wide and `wrapper-all` is 1200px (unused).
- No shadow classes, no tablet overrides, no flex-basis classes and no `flex-col-mobile`.
- Possible leftover test classes: `testing-css`, `clients-card`, `cart`. Do not use them.

## 9. Quick example: a three-card row
```
Section   section-lg   (background colour variable color-bg, local)
 Flexbox  wrapper + flex-col + gap-3
   Heading   heading-md + text-center   (bound to the field)
   Text      text-md + text-center
   Flexbox   flex-wrap + gap-2     <- the row
     Card   card + radius-lg   (local: flex 1 0 280px, white background, soft shadow, padding from space-3)
     Card   same
     Card   same
```
Result: 3 or 4 cards per row on desktop, wrapping to 2 and then 1 as the screen narrows, with no media queries or custom code.

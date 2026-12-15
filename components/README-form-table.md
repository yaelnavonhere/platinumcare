# Form + table-bulk components (DS3 → HTML/CSS)

Files: `form.css`, `table-bulk.css` (load after `../ds3.css`; `table-bulk.css` also needs `form.css` for `.cb` and `.ico`).
Specimens: `../specimens/{checkbox,text-input,textarea,select,table-bulk}.html`, each with `<name>.figma.png` (reference), `<name>.render.png` and `<name>.diff-side.png` (reference | render | red heat map).
Figma (read-only): DS3 Components `dkJNXcs1wfrZzZ3xi1bY1Z`, DS3 Patterns `4VvawsaOYmjMP1a58Y6eG0`.

## Icons
New 16px SVGs in `../icons/`: `checkbox-check-16`, `checkbox-indeterminate-16` (glyphs only), `search-16`, `info-16`, `status-error-16`, `clear-16`, `chevron-up-16`, `lock-16`, `plus-16`, `edit-16`, `export-16`, `delete-16`, `more-vertical-16`, `status-disabled-16`. All are exported from the Figma vectors.
In CSS they are mask icons that take `currentColor`: `<i class="ico ico-search"></i>`. Classes: `ico-search`, `ico-info`, `ico-error`, `ico-clear`, `ico-hosts`, `ico-chevron-down`, `ico-chevron-up`, `ico-lock`, `ico-plus`, `ico-edit`, `ico-export`, `ico-delete`, `ico-more`, `ico-disable`. The masks are inlined as data URIs because Chrome blocks `file://` SVGs used as CSS masks.

## Checkbox (.Base Checkbox 27559:39002, Checkbox 26204:26915)
- `.cb` works on a `<span>` or on `<input type="checkbox">` (`:checked`, `:indeterminate`, `:disabled` also work).
- States: `.is-checked`, `.is-indeterminate`, `.is-hover` (36px halo, white 4%; real `:hover` also shows it), `.is-disabled`, `.is-readonly`.
- Box: 16px, radius 2.67. Unchecked: 1.78px `--icon-default` outline. Checked/indeterminate: `--com-active` fill + `#ededee` glyph. Disabled: white 24% (box and glyph). Read only: 1px `--com-outline` outline, radius 2, no fill.
```html
<span class="cb"></span>  <span class="cb is-checked"></span>  <span class="cb is-indeterminate is-disabled"></span>
<label class="cb-row"><span class="cb is-checked"></span>
  <span class="flabel"><span class="txt"><span>Label</span><i class="ico ico-info"></i></span></span></label>
```
The label next to a checkbox measured `#ededee` (text_primary), not `text_label`.

## Field Label (26204:26511)
`.flabel` (h16, Caption02 12/14) with modifiers `.is-readonly` (#ededee), `.is-disabled` (white 24%), `.is-error` (#ff4842). Mandatory: add `<span class="req">*</span>` first. Info icon: `<i class="ico ico-info"></i>` (#7d7e87).
```html
<span class="flabel"><span class="req">*</span><span class="txt"><span>Label</span><i class="ico ico-info"></i></span></span>
```

## Text Input (26204:19292)
Wrapper `.form-item` (Top label, 280 wide) or `.form-item.side` (label left, 16 gap). Wrapper state: `.is-active`, `.is-filled`, `.is-disabled`, `.is-error`, `.is-readonly`. Field `.control` (L, 40) or `.control.m` (M, 32). Helper `.helper` (10/10, always takes 10px).
```html
<div class="form-item is-error">
  <span class="flabel"><span class="req">*</span><span class="txt"><span>Label</span><i class="ico ico-info"></i></span></span>
  <div class="stack">
    <div class="control"><i class="ico ico-search"></i><input class="val" placeholder="Search/ enter [Entity]"><i class="ico ico-error"></i></div>
    <div class="helper">Incorrect Field input</div>
  </div>
</div>
```
Filled: add `<i class="ico ico-clear"></i>` at the end. Read only: no left icon in Top variants, bg white 4%, bottom border only, radius 8 8 0 0.

## Text Area (26204:19175)
`.form-item.area` (276 wide; add `.side` for the side label) + `<textarea class="textarea">` + `.helper` counter (`0/100`, or the error text in `.is-error`). States as above (`.is-active`, `.is-filled`, `.is-disabled`, `.is-error`). Body1 16/24, height 149 (Top) / 171 (Side).
```html
<div class="form-item area"><span class="flabel"><span class="txt"><span>Label</span></span></span>
  <div class="stack"><textarea class="textarea" placeholder="Add Comment"></textarea><div class="helper">0/100</div></div></div>
```

## Single Select (26204:24103, page 26204:22969)
`.form-item.select` (225 wide; `.side` 282) + `.control.select` (`.m` for 32). Right side: `ico-chevron-down` (closed), `ico-chevron-up` (open, with `.is-active`), `ico-error` + chevron (error), `ico-lock` (read only). Open list `.select-list` goes inside `.stack`, after the field; it is absolutely positioned 4px under it (2px for side) at the field's width.
```html
<div class="form-item select is-active">
  <span class="flabel"><span class="txt"><span>Label</span><i class="ico ico-info"></i></span></span>
  <div class="stack">
    <div class="control select"><i class="ico ico-hosts"></i><span class="val">Select an [Entity]</span><i class="ico ico-chevron-up"></i></div>
    <div class="select-list">
      <div class="form-item"><div class="stack"><div class="control m"><i class="ico ico-search"></i><span class="val">Search/ enter [Entity]</span></div><div class="helper"></div></div></div>
      <div class="select-items">
        <div class="select-item"><i class="ico ico-plus"></i>Create New</div>
        <div class="select-item danger"><i class="ico ico-delete"></i>Delete</div>
      </div>
    </div>
  </div>
</div>
```
Item states: `.is-hover` / `:hover` (#54555f), `.is-selected` (white text), `.danger` (red).

## Table actions bar + checkbox column (Patterns 27457:29082, 28926:113102, 22407:17762)
```html
<!-- Idle 25212:150268 -->
<div class="table-bar">
  <button class="btn btn-ghost btn-h40">Customize columns<i class="ico ico-chevron-down"></i></button>
  <div class="actions">
    <button class="btn-tbar icon"><i class="ico ico-more"></i></button>
    <button class="btn-tbar icon"><i class="ico ico-export"></i></button>
    <button class="btn btn-primary btn-h40"><i class="ico ico-plus"></i>New [entity]</button>
  </div>
</div>
<!-- Bulk 27509:7477: shown instead of Idle when >= 1 row is checked -->
<div class="table-bar bulk">
  <span class="bulk-count">3 Selected</span>
  <div class="actions">
    <button class="btn-tbar icon"><i class="ico ico-more"></i></button>
    <button class="btn-tbar"><i class="ico ico-disable"></i>Disable/ Enable</button>
    <button class="btn-tbar"><i class="ico ico-edit"></i>Edit</button>
    <button class="btn-tbar danger"><i class="ico ico-delete"></i>Delete</button>
  </div>
</div>
<!-- header and first cell -->
<div class="th-check"><span class="cb is-indeterminate"></span></div>
<div class="td-check is-checked"><span class="cb is-checked"></span></div>
```
- `.th-check` 44x44 (`.none` = 8px spacer). `.td-check` 44x56 with `.is-hover`, `.is-selected` (2px blue top/bottom/left), `.is-disabled` (48% `bg_stage_dark` overlay), `.is-checked` (idle background, checked box). `.td-check.none` is the 8px cell for a row without a checkbox.
- Inside a ds3.css `.trow`, `.td-check` is transparent and the row paints the background. A checked row (`.trow.checked`) looks the same as idle except for the checkbox. `.trow.disabled` adds the overlay and tertiary text.

## Measured diffs (pixeldiff.py, structural = blur 1.5, >24/255)
| Specimen | Whole frame | Tight crop |
|---|---|---|
| checkbox (570x677) | 2.08% | 0.68% (10,10,450,600, inside the dashed frames) |
| text-input + field label (1847x1446) | 0.22% | 0.03% (L/Top Idle); 0.00% (M Read only Side) |
| textarea (790x1270, Tags Filled excluded) | 0.38% | — |
| select (2677x1331) | 0.26% | 0.00% (open list, Top and Side) |
| table-bulk (1631x866) | 0.42% | 1.18% (bulk actions buttons) |

Whole-frame numbers are diluted by empty canvas, so tight crops are listed too. Reference PNGs were transparent and are flattened onto `--bg-default` #1e1f2c. `checkbox.figma.png`, `text-input.figma.png` and `table-bulk.figma.png` are composites of several set screenshots (the raw ones are kept as `checkbox-base`, `checkbox-label`, `text-input-set`, `field-label`, `table-bar`, `table-label-checkbox`, `table-first-cell` `.figma.png`).

## Not matched / open
- Checkbox whole-frame 2.08%: the remaining diff is the dashed frame borders (Chrome's dash pattern ≠ Figma's), not the components.
- Glyph anti-aliasing: Figma renders the 1.78px indeterminate dash and 1.78px outline at fractional coverage (#cfdcf1); Chrome snaps to whole pixels. The Label Checkbox in Figma sits on a half pixel (bottom border at y 43.5). These can't be fixed in CSS.
- Bulk bar buttons drift by 1–2px because Chrome's Inter text is slightly narrower than Figma's, and the buttons are right-aligned.
- Text Area "Tags Filled" (pink archive) is not built. Text Multi Input, Number Input, MultiSelect, and the open "Customize columns" menu (28286:64534) are out of scope.
- Figma outliers copied only in the specimens (inline styles), not in the CSS: Text Area Idle/Side is 143px tall (other Side variants are 171); Text Input M Read only Side has a 120px label column with the label centered; Single Select Active/Side fields are 209 wide (others 217).
- Single Select has no Hover/Focus state in Figma (inventory gap), so none is defined. The `.btn-tbar:hover` color is a guess.
- `/* NEEDS TOKEN */`: `btn_secondary_default` resolves to #3a3b46 in the Patterns file, but tokens.css `--btn-secondary-default` is #42434e. Tree-item hover is #54555f. Toolbar secondary hover is #42434e (guessed).
- The Figma copy "Disabel/ Enable" is kept in the specimen so it can be diffed. Use "Disable/ Enable" (or the product copy) in prototypes.
- Field heights include the inside stroke: Figma padding 6/8 becomes CSS 5/7 + a 1px border (the same applies to the text area and the list).

# Modal, Toast, Wizard: DS3 prototype kit components

Source: DS3 Components `dkJNXcs1wfrZzZ3xi1bY1Z` (read only, read on 2026-12-09). Load `../ds3.css` first, then the component CSS. Golden behavior (`references/golden/policy-wizard/notes.md`) wins over the library frames.

| File | Figma nodes |
|---|---|
| `modal.css` | Modal CS 22048:13833 (XL 22048:19271, L 24215:51054, M 24215:51109, S 24215:51161), Confirmation Modal Danger 23095:90315, Info 30579:134389 |
| `toast.css` | Toast CS 23338:57696 (Vertical: Error 23338:57695, Success 23338:57694, Info 23338:57693, Warning 23338:57692) |
| `wizard.css` | Wizard [in modal] 1st 27554:11936, last 27554:11938; single step CS 27262:699 (current 27262:700, done 27262:706, next 27262:712) |

New icons in `../icons/`, exported from Figma as SVG: `status-error-24.svg`, `status-error-confirm-24.svg` (the same glyph scaled to the 18px circle the confirm modal uses), `status-success-24.svg`, `status-info-24.svg`, `status-info-confirm-24.svg`, `status-warning-24.svg`, `close-24.svg`, `check-24.svg`.

## Modal

Classes:
- `.blanket`: fixed overlay in `--bg-blanket`. It centers the dialog.
- `.modal`: dialog box with radius 12, shadow `0 24 48 #00000033`, and a 32px gap between title, body and footer.
- Size modifiers:
  - `.modal-xl`: 1040×776.
  - `.modal-l`: 668×680.
  - `.modal-m`: 520×584.
  - `.modal-s`: 344×392.
  - `.no-gap`: removes the 32px gap. The wizard uses it.
- Parts:
  - `.modal-title`: 72px bar with `.modal-title-row`, `.modal-title-text` (20/28) and `.modal-close` (24px ×), then `.modal-divider`.
  - `.modal-body`: 40px side padding.
  - `.modal-footer`: 72px. Holds a divider on top, then `.modal-actions` with `.modal-actions-left` and `.modal-actions-right`, gap 16 and 40px buttons.
  - `.modal-scroll`: the scroll indicator.
  - `.slot-placeholder`: specimen only.
- Buttons:
  - `.btn-danger` is new.
  - Inside a modal, `.btn-secondary` uses #3a3b46, the value Figma renders (`NEEDS TOKEN`).
  - Disabled buttons use the `disabled` attribute.

```html
<div class="blanket">
  <div class="modal modal-m" role="dialog" aria-labelledby="t">
    <div class="modal-title">
      <div class="modal-title-row"><div class="modal-title-text" id="t">Pop-Up Title</div>
        <button class="modal-close" aria-label="Close"><img src="../icons/close-24.svg" alt=""></button></div>
      <div class="modal-divider"></div>
    </div>
    <div class="modal-body"><!-- content --></div>
    <div class="modal-footer"><div class="modal-divider"></div>
      <div class="modal-actions">
        <div class="modal-actions-left"><button class="btn btn-secondary" disabled>Reset</button>
          <button class="btn btn-ghost"><img src="../icons/hosts-16.svg" alt="">Label</button></div>
        <div class="modal-actions-right"><button class="btn btn-secondary">Cancel</button>
          <button class="btn btn-primary">Save</button></div>
      </div></div>
  </div>
</div>
```
Size S has no left actions (`.modal-actions-left` omitted).

### Confirmation modal (Danger / Info)

```html
<div class="blanket">
  <div class="modal modal-confirm" role="alertdialog" aria-labelledby="c">   <!-- Info: style="width:392px" (hugs one-line title) -->
    <div class="modal-confirm-top"><button class="modal-close" aria-label="Close"><img src="../icons/close-24.svg" alt=""></button></div>
    <div class="modal-confirm-content">
      <div class="modal-confirm-text">
        <img src="../icons/status-error-confirm-24.svg" alt="">          <!-- Info: status-info-confirm-24.svg -->
        <div class="modal-confirm-title" id="c">Confirm [action]</div>
        <p class="modal-confirm-body">Body copy…</p>
      </div>
      <div class="modal-confirm-actions">
        <button class="btn btn-secondary">Cancel</button>
        <button class="btn btn-danger">Delete</button>                    <!-- Info: btn-primary -->
      </div>
    </div>
  </div>
</div>
```

## Toast (Vertical)

- `.toast-stack` is fixed at top 80, right 16, with a 16px gap. It sits under the 72px header.
- `.toast` is 472px wide, `#3a3b46`, radius 4, with an 8px colored stripe.
- Types:
  - `.toast-success`: green.
  - `.toast-error`: red.
  - `.toast-info`: blue #006aff.
  - `.toast-warning`: #ffc107.
- Toasts without actions leave out `.toast-actions`. They auto-dismiss; toasts with actions stay until the user dismisses them.

```html
<div class="toast-stack" role="region" aria-label="Notifications">
  <div class="toast toast-success" role="status">              <!-- error/warning: role="alert" -->
    <div class="toast-message">
      <img class="toast-icon" src="../icons/status-success-24.svg" alt="Success">
      <div class="toast-content">
        <div class="toast-texts">
          <div class="toast-title-row"><div class="toast-title">Successfully created policy</div>
            <button class="toast-close" aria-label="Close"><img src="../icons/close-24.svg" alt=""></button></div>
          <p class="toast-body">The policy “<a href="#">Clinic AI guardrails</a>” was successfully created.</p>
        </div>
        <div class="toast-actions"><button class="btn btn-ghost">Secondary</button><button class="btn btn-outline">Main CTA</button></div>
      </div>
    </div>
  </div>
</div>
```

## Wizard in modal

- It uses `.modal.modal-xl.no-gap`.
- Body classes:
  - `.wizard-slot` holds `.wizard`.
  - `ol.stepper` holds `li.step`, set to `.is-current`, `.is-done` or `.is-next`. Each step has a `.step-rail` with `.step-dot` and a `.step-content` with `.step-title` and `.step-desc`.
  - `.wizard-main` holds `.wizard-head`, with `.wizard-head-title` (28/36) and `.wizard-head-desc`, then `.wizard-form`.
- The step circle is **48px**, not 32 as the inventory says. Steps are 71px tall in the modal, and a 1px `--com-dividers` connector joins the circles.
- Footer (golden): **Back** (Secondary) on the left; **Next** (Primary) on the right. On the last step the primary reads **"Create [entity]"**.
  - There is no Cancel and no "Create as draft". × is the only exit.
  - On step 1, Back is shown disabled. Next stays disabled until the required field is filled.

```html
<div class="modal modal-xl no-gap" role="dialog">
  <div class="modal-title">…</div>
  <div class="wizard-slot"><div class="wizard">
    <ol class="stepper">
      <li class="step is-done"><div class="step-rail"><div class="step-dot"><img src="../icons/check-24.svg" alt="Done"></div></div>
        <div class="step-content"><div class="step-title">Policy details</div><div class="step-desc">Name and description</div></div></li>
      <li class="step is-current" aria-current="step"><div class="step-rail"><div class="step-dot">2</div></div>…</li>
      <li class="step is-next"><div class="step-rail"><div class="step-dot">3</div></div>…</li>
    </ol>
    <div class="wizard-main">
      <div class="wizard-head"><div class="wizard-head-title">Apps</div><div class="wizard-head-desc">Set an approval for each app.</div></div>
      <div class="wizard-form"><!-- form --></div>
    </div>
  </div></div>
  <div class="modal-footer"><div class="modal-divider"></div>
    <div class="modal-actions">
      <div class="modal-actions-left"><button class="btn btn-secondary">Back</button></div>
      <div class="modal-actions-right"><button class="btn btn-primary">Next</button></div>
    </div></div>
</div>
```

## Measured diffs

Tool: `scripts/pixeldiff.py`, structural measure (blur 1.5, >24/255). Renders are 1440×810 from `render.sh`.

Reference offsets:
- The modal Figma PNGs are 1440×811, 1x. The Blanket sits at y = −1, so I used offset `0 1`.
- The wizard PNGs are 1440×872 and 1440×833, 1x. They include neighbouring canvas content above and below; the frame starts at y = 7, so I used offset `0 7`.
- `toast.figma.png` is assembled from `toast-set.figma.png` (the 2539×792 set at 1x). I pasted the four Vertical toast crops at the specimen positions (x 952; y 80/248/416/604) on a bg-default page with a 72px header bar.

| Specimen | Region | Structural |
|---|---|---|
| modal-confirm-danger | dialog 548,240 344×338 | **0.69%** |
| modal-confirm-info | dialog 524,254 392×310 | **0.58%** |
| modal-m | dialog 460,113 520×592 | **1.64%** (dash rhythm of the pink placeholder, button text ±1px) |
| toast (4 stacked) | 952,80 472×716 | **1.06%** |
| wizard-step1 | modal 200,17 1040×776 | **1.02%**; stepper alone 0.08%; footer 0.66% (draft button removed) |
| wizard-last | modal 1040×776 | 4.56% overall, **expected**; title bar 0.00%; content column 2.41%; footer 3.12% |
| step states (scratch render vs 27262:699) | done / next | 0.00% / 0.08% |

wizard-last departs from the Figma frame on purpose: the stepper shows steps 1–7 done and step 8 current, the head reads "Summary", and the footer is Back + "Create [entity]". The library frame still shows step 1 as current, a disabled "Reset" button and "Create as draft". The done and current states were checked separately against the single-step set.

## Not matched / open

- **Pink placeholder slot**: CSS `dashed` can't reproduce Figma's dash pattern. This accounts for most of the remaining modal-m diff.
- **Wizard content column width**: Figma's Basic Wizard (960px) overflows its slot by 10px and is clipped at x = 1200. The kit makes the content column flex (574px) so its right edge lands at 1200 without clipping.
- **"Label" ghost button icon**: it uses the kit `hosts-16.svg` (#c0c0c4). Figma renders it lighter.
- **Toast stack spacing**: the right inset and stack gap (both 16px) are assumptions. DS3 doesn't document placement or stacking.
- **Missing tokens**: there are `NEEDS TOKEN` notes in the CSS for:
  - #3a3b46 (secondary button and toast background)
  - the modal shadow `0 24 48 #00000033`
  - the toast shadow `0 4 4 #00000040`
  - #028bff (current step)
  - rgba(255,255,255,.078) (next step)
  - #dda600 (warning glyph)
  - text styles 18/28 600 and 14/22 400 in the confirm modal, which are not ✅ Foundations styles

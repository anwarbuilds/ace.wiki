# Chrome Extension

A Manifest V3 extension that fills application forms from an answer bank
held in your local ACE instance.

**It fills and stops.** Nothing here submits a form, and nothing
overwrites a field that already has a value. Every uncertain case is left
for you and reported, because a wrong answer on a form about to reach an
employer is worse than a blank one.

---

## Shape

| File | Role |
|---|---|
| `fields.js` | **Pure matching logic.** Which question is this, and which option fits? Unit-tested standalone with `node test-rules.js`. |
| `content.js` | Everything that touches the DOM. Panel, filling, undo. |
| `background.js` | Talks to ACE at `localhost:8000`. |
| `popup.js` | Status, address configuration, on-demand injection. |

The boundary between `fields.js` and `content.js` is the same boundary as
adapters-versus-gate in the backend: one side decides, the other side
acts.

---

## Filling a field

```mermaid
flowchart TB
    F["A form control"] --> Q["Read the question<br/>a person would read"]
    Q --> R{"Match against<br/>ACE_RULES"}
    R -->|"no rule"| SKIP["Leave it.<br/>Report it as left for you."]
    R -->|"matched"| K{"Control type"}

    K -->|"text"| T["Native value setter<br/>+ input, change<br/>+ focus and blur"]
    K -->|"radio, checkbox,<br/>button pair"| C["Decide across<br/>the whole group"]
    K -->|"combobox"| CB["Open · type to load options ·<br/>match, or restore blank"]

    T --> V["Verify the write survived"]
    C --> P
    CB --> V
    V --> P["Panel reports:<br/>filled · matched no option ·<br/>left for you"]
    SKIP --> P

    style SKIP fill:#4a3a10,color:#fff
    style P fill:#6b4fa0,color:#fff
```

---

## Rules learned from live forms

Every rule below was written blind, failed against a real form, and was
corrected. **Testing against fixtures would have shipped all of them.**

| Rule | The bug it fixed |
|---|---|
| Match the **question text**, never the `name` attribute | Those are generated per tenant and carry nothing |
| The **first** source that names a field wins, never the concatenation | Greenhouse's container around the sponsorship question also holds the preceding work-authorisation question, so every sponsorship field matched work authorisation |
| A field's own group is the **smallest block holding one control** | Taking the first label in any ancestor matched whichever question came first in a shared container |
| A radio's own label is the **option**, not the question | Ashby's "how did you hear about us" has an option reading "LinkedIn", so a stored profile URL would have ticked a referral box |
| A heading that wraps a control is an option | Lever puts each choice in its own label, so the group question read "he/him" |
| Strip a block's own controls before reading it | A select carries every option in its text: Lever's gender label read "gender select male female decline to self-identify" |
| **Whole words**, with an optional plural | "ethnicity" contains "city", so a stored city went into an ethnicity question. Adding boundaries then broke "pronouns" against the rule "pronoun", so a trailing `s` is allowed and nothing else |
| Options compare as **whole words too** | "female" contains "male", so a stored "Male" ticked both boxes in the gender group |
| Emptiness is `checked` for a box, not `value` | A checkbox reports `"on"` whether ticked or not, so 19 unfilled fields on one form were reported as already filled |
| A select showing "Select ..." is **empty** | Its placeholder option carries a real value, so the guard skipped the disability question |
| "No answer" is a placeholder, not an answer | JazzHR's default for every dropdown, so relocation and felony questions were reported as already filled. **"None" is deliberately not on that list** — a person can mean it |
| Read the field's **own** dropdown | `document.querySelector("[role=listbox]")` returned the first listbox in the document. One Greenhouse form keeps a phone country-code list of 244 options permanently mounted, so every question on it was answered against a list of countries |
| **Verify your own writes survived** | Choosing a country made the phone widget reset the number ACE had just typed. The two fill passes were fighting each other |

`extension/test-rules.js` pins **89 cases, roughly half of them questions
that must stay empty.**

---

## Three mechanics that matter

**Committing a value.** React tracks its own value on the node and ignores
a plain assignment, so the change never reaches component state and the
box reverts on the next render. ACE writes through the prototype setter,
which is what React's own listeners see, then dispatches `input` and
`change`.

It also **focuses before and blurs after**. Formik and React Hook Form
mark a field touched, and run its validator, on blur and not before —
without it, a box with the right answer visibly in it still submits as
*"this field is required"*.

**Comboboxes that show nothing until you type.** City, school and degree
lists hold every city on earth and every university, and offer no options
at all until something is typed. ACE types the answer to load them, tries
the whole answer first (because "University of Washington" is written the
way the list writes it) and then the first word (because a city is not —
the answer says "Bothell" and the list says "Bothell, Washington, United
States"). If nothing matches, **the search text is taken back out**: half
a typed city left in a required field is worse than the blank it replaced.

**A shadow root for the panel.** The panel was a plain `div` under
`document.body`, so an employer's stylesheet reached straight into ACE's
markup. On one Ashby form every line was drawn on top of the one above and
none of it was readable. Defensive CSS does not settle that argument,
because the next board resets something else. Nothing the page declares
crosses a shadow boundary.

> An event crossing a shadow boundary is **retargeted to the host**, so a
> document-level `closest("[data-ace]")` finds nothing. The click handler
> binds to the shadow root instead.

---

## No marker on the page

Filled fields look exactly like fields you typed. There is deliberately no
highlight.

It used to be a permanent gold outline, then a purple one that faded after
3.5 seconds. Both were ACE announcing itself on a form about to be sent to
an employer, for no benefit, since the panel already lists every field it
touched. The comparison that settled it was a browser's own autofill: it
fills, and says nothing.

---

## Diagnosing a form you cannot open

Workday, Oracle and others put their application forms behind an account,
so a misbehaving form cannot be opened and read from outside your own
session — and guessing at markup is exactly what went wrong repeatedly
above.

The panel therefore carries **"Copy what ACE sees"**: every question
found, the widget shape, whether the field already had a value, which bank
entry it matched, and for a combobox the options it can actually read.

It deliberately carries **no answer values**, only the matched label and
what the page itself offered. That text is going to be pasted somewhere by
definition, and the bank holds a home address and demographic answers.

---

## Installing and reloading

1. `chrome://extensions` → enable **Developer mode**
2. **Load unpacked** → select `extension/`
3. Fill your answers in ACE first. An empty bank fills nothing.

> **The extension does not reload itself.** A change to `extension/`
> reaches the browser only after the refresh icon on its card, and **only
> on pages opened after that** — a content script injects while a page
> loads, so a tab that was already open still has the old one. Reload the
> tab, or use **Fill this page** in the popup, which injects on demand.
>
> The panel header prints the build number so a screenshot says which
> version it is. A bug was reported twice from a build that had already
> been fixed.

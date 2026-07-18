# content-compose-email-example

A worked example of a **composed content project** built with
[throughline-compose](https://github.com/timebacksolutions/throughline-compose), and the
third point in the *medium-swap trio* alongside
[content-compose-example](https://github.com/timebacksolutions/content-compose-example)
(a web page) and
[content-compose-letter-example](https://github.com/timebacksolutions/content-compose-letter-example)
(a posted letter).

All three carry the **same council message to the same lay tenant**. Five of the six
composed axes are identical across the trio, and only the **medium** changes. This one is
the **email**.

| Namespace | Source | Axis | Same as the web page & letter? |
|---|---|---|---|
| `plain` | [throughline-plain-language](https://github.com/timebacksolutions/throughline-plain-language) `@v2026-07` | readability | ✅ identical |
| `conventions` | [throughline-conventions-uk](https://github.com/timebacksolutions/throughline-conventions-uk) `@v2026-07` | British-English conventions | ✅ identical |
| `tone` | [throughline-tone-formal](https://github.com/timebacksolutions/throughline-tone-formal) `@v2026-07` | register (formal) | ✅ identical |
| `purpose` | [throughline-purpose-instruct](https://github.com/timebacksolutions/throughline-purpose-instruct) `@v2026-07` | purpose (instruct) | ✅ identical |
| `audience` | [throughline-audience-general](https://github.com/timebacksolutions/throughline-audience-general) `@v2026-07` | audience (general reader) | ✅ identical |
| `medium` | [throughline-medium-email](https://github.com/timebacksolutions/throughline-medium-email) `@v2026-07` | medium (**email**) | ❌ **web / letter → email** |

## Email sits between the web page and the letter

Email is the instructive middle of the trio. Like the **letter**, it is *addressed
correspondence* — it opens with a greeting and closes with a sign-off (`medium:SR-0008`).
Like the **web page**, it is *live* — it carries a clickable pay link and one clear call
to action rather than a written-out address (`medium:SR-0005`). And it has traits the
other two do not: a **subject line** that must earn the open (`medium:SR-0007`), a
**preview pane** that front-loads the point (`medium:SR-0001`), and the need to survive
**images being blocked** and **rendering across clients** (`medium:SR-0009`,
`medium:SR-0010`). What it drops from the letter is the **postal address block**
(`medium:SR-0008` is explicit that an email carries none).

The council still wants the message readable, correctly styled, in the formal register,
doing the instruct job and pitched at a lay tenant — so readability, conventions, tone,
purpose and audience are composed **unchanged**. Swapping to email was a **one-line
change** in `throughline.toml`: the `medium` source's `url` points at
`throughline-medium-email`.

## The seam between medium and tone, twice

Email meets the tone axis at *two* framing slots, and the graph keeps ownership separate
at both:

- **Greeting.** That the email *has* a "Dear Ms Okafor" opening is a **medium** decision
  (`medium:SR-0008`); that it reads formally rather than "Hi Amara" is a **tone** decision
  (`tone:SR-0003`).
- **Sign-off.** That the email *has* a close at all is a **medium** decision
  (`medium:SR-0008`); that it reads *"Yours sincerely"* rather than *"Cheers"* is a
  **tone** decision (`tone:SR-0011`).

The email's `SR-0003` cites **all three** side by side — the channel owns both slots, the
register fills them. A web page composes none of this, because it has no greeting or
sign-off.

## The authored email

The requirements graph is the *spec*; the email it governs is
[`content/rent-arrears-email.md`](content/rent-arrears-email.md). Read it against the
graph and see each composed axis bite: the subject line and greeting/sign-off framing of
the email channel, the point-first opening that survives the preview pane, the formal
salutation and valediction, the general-reader gloss of *arrears*, the GOV.UK amount and
date style (£318.60, 1 August 2026), the single pay link with the phone number written
out beside it so it still works with images off, and the uncontracted formal register
throughout.

## How it's wired

- The project's own graph lives under `intents/`, `user-requirements/` and
  `system-requirements/`. Each email requirement **grounds** through `implements` →
  `UR-0001` → `derives_from` → `INT-0001` (its own throughline), and **separately**
  `satisfies` the borrowed
  `plain:`/`conventions:`/`tone:`/`purpose:`/`audience:`/`medium:` clause it honours.
- `satisfies` is a traceability link, not a grounding link — so an email requirement
  still justifies itself through its own intent, not through a borrowed standard.

## Running it

```sh
tl-compose check --strict     # fetches all six pinned sources, merges, validates
tl-compose trace SR-0003      # show the greeting/sign-off requirement across medium and tone
```

Drive this project with `tl-compose`, never bare `tl`: bare `tl` fails fast the moment
it meets a namespace-qualified reference (`medium:SR-0008`) it cannot resolve, because
only the composition-aware tool fetches and merges the sources.

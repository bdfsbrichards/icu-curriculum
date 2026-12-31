# ICU Bedside Practice: project instructions

AI-authored by Claude Code on December 18, 2026. Codex and Claude Code both read this file. Edit it rather than CLAUDE.md so the two agents stay in step.

## What this is

This is a public GitHub Pages site with case-based ICU practice for senior residents. It has seven fictional patients, 51 decisions, three learning modules (fluids and access; heparin-induced thrombocytopenia; acute aortic dissection), calculators, and a rounds checklist. The whole site is `index.html`, with no build step and no dependencies. Pushing to `main` publishes it to https://bdfsbrichards.github.io/icu-curriculum/ within a minute or two.

## Editing rules

- **Fictional patients only.** Never add real patient, resident, or faculty information, even de-identified. The repo and site are public.
- **Cite sources for clinical claims.** Use guidelines and primary literature, and keep each key point's sources next to it in the `CASES` array. Mark weak or conflicting evidence as uncertain; don't present it as settled.
- **Update the date.** When you change a case or a learning module, set its `updated` field (YYYY-MM-DD) so the unit board shows the revision date.
- **Keep the case consistent.** If you change a lab value, dose, or timeline, check that the vignette, options, explanations, and debrief still agree.
- **Record reviews.** Corrections from an outside review, such as OpenEvidence or a faculty reviewer, go in one commit per case, with a message that lists what changed. Add a row to `reviews/README.md`.
- **Keep the safety wording.** Leave the "education only, not for real patients" wording in the footer and README. Don't claim the cases have faculty or institutional approval unless that has actually happened.
- **Don't publish without being asked.** Commit and push only when the owner asks, because every push updates the live site.

## Checks before committing

- Open `index.html` in a browser, play through any case you changed to its debrief, and any module you changed to its key points, and check the browser console for errors.
- If you edited the blood gas interpreter or the calculators, test them with a few known values.

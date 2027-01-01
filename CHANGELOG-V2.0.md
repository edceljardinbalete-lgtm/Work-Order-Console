# Field Replacement Service Console V2.0: change log

Final file: `BK and Whopper Co Field Replacement Service Console V2.0.html` (standalone HTML, CSS and vanilla JS, no external dependencies).
Original: `BK and Whopper Co Field Replacement Service Console V1.20.html` is unchanged.

## Summary of improvements over V1.20
- Five tabs became four sections: Workflow, Work Order, Emails, Resources.
- Workflow shows one of the 8 steps at a time with Previous/Next, a progress list, and pinned SAF and Priority Exchange banners. Full original wording stays under "Full procedure".
- The request form is five stages (Request, Restaurant and contact, Device and problem, SAF and Datawire, Review) with missing-field counts per stage. All fields stay in the page, so no value is lost.
- Work Order and Emails use a 38.2% / 61.8% layout (max 1,400px) with the output on the larger side. Tablet and mobile use one column with an Input/Output toggle.
- Parts and Reference merged into Resources: Parts (device and location filters), SLA, Contacts (search), Knowledge Base, Pending clarifications (three groups).
- Unresolved items are shown only where relevant, and all remain listed under Resources.
- Accessibility: visible focus, aria states on toggles, labelled inputs, live status messages.

## Approved behaviour changes (operational logic)
- A1: an identifier that does not apply to the selected device type (DID for P400, MID/TID for P630) prints N/A in the work order. Typed values are kept.
- B1: a Priority Exchange warning is shown in Work Order. Copy is not blocked.
- C: one SAF value drives both the workflow and the form.
- D: Clear also resets the workflow choices, stage and selected email template.
- Brand change resets only the entitlement choice (BK only).

## Unchanged
Validation rules, work order, SAF and TVS templates, the three emails, part numbers, SLA data, paste parser, storage keys (`bkwhfr.agent`, `bkwhfr.team`), logos, and all pending-item wording. Existing quirks left as they were: Copy Subject skips validation, long mailto bodies, native confirm prompts.

## Known limitations
- Open in Outlook was not launched in testing (handler code is identical to V1.20).
- Tested in Chromium only. No automated accessibility audit or screen-reader test.
- The classification of the 9 pending items into three groups, and the concise step wording, are proposals awaiting operational review.

## Unresolved operational questions (not answered by this release)
See Resources > Pending clarifications in the app (9 items).

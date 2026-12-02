# Build and release plan

Use the [approved designs](approved-designs.md) and [build blueprint](build-blueprint.md). Work in [app PR #1](https://github.com/kelseym20092019-prog/paw-pad-app/pull/1). Use fictional records until the connected workflow passes verification.

| Order | Build | Done when |
|---|---|---|
| 1. Approved screens | Build Today with four filter cards, a compact stay list, and New stay. Build the mobile Review & Share step with a named facility, dates, allergy information, vaccination status and a stay-only note. | Staff can switch lists and open a stay. An owner can review, return to edit, and share explicitly. Their note appears on the stay and does not carry to the next visit. |
| 2. Connect and verify | Provision Supabase, apply migrations, configure email and host the connected app. Use separate test accounts for staff and owner. | Staff create and share an invitation. The invited account submits a saved profile. The staff dashboard shows it from another device. Wrong accounts and other facilities cannot read the stay. |
| 3. Finish owner and staff essentials | Add My Pets and drafts, private vaccination evidence and corrections, room inventory and calendar, conflict-safe assignment and movement, and critical-update acknowledgments. | Owner reuses a profile and responds to a vaccine correction. Staff find proof and new care flags, assign an eligible room and complete check-in/out. Concurrent room conflicts are rejected. |
| 4. Release | Walk the whole flow on phone and desktop with fictional records. Verify permissions, upload access, email delivery, and backup recovery. Publish to the agreed host and provision the first facility. | The facility can invite an owner and run a complete stay securely. Document the release URL and remaining follow-up items. |

Keep marketing, pricing, broader booking integrations and the weekly room grid outside this build sequence. The current draft supports text vaccination details. Proof status changes when private uploads are implemented.

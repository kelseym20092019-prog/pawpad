# StayRoster AI prompts

Copy any fenced block as-is. Start with the product prompt if you want a planning chat, or paste the design prompt directly into Figma Make. Use the coding prompt after reviewing the prototype. Attach the prototype link or screenshots if you have them.

## A. Product blueprint prompt

```text
Act as a product lead for StayRoster, a B2B web app sold to independent dog and cat boarding facilities. Create one responsive app with two role-based workspaces: Pet Profile for owners and Boarding Desk for staff. The business problem is repeated intake paperwork, chasing vaccination proof, missing special care instructions and tracking which pet is in which room.

First workflow: Staff create a stay with arrival and departure times, location and owner email, then send an expiring invitation. The owner signs in by verified email, adds or selects a dog or cat, confirms or updates care details, uploads vaccine proof, and shares a version of the profile with the named facility for this stay. Staff review it, request missing details, assign a suitable room and handle check-in and checkout. Next time the owner reuses the same profile. Another facility needs its own explicitly approved share.

Owner fields: pet name, optional photo, species, breed or mix, birthdate or estimated age, weight with units, sex and spay/neuter status when relevant, owner and emergency contacts, veterinarian, approved pickup contacts where required, vaccine name, date given, expiry or next-due date and supporting image or PDF, allergies and reactions, medications with owner-entered dose/route/schedule, feeding and litter preferences, fears and triggers, handling, escape risk, compatibility and other health or care concerns. Support multiple pets, drafts, conditional fields, none known versus unsure, stay-specific instructions, access history and revocation of future sharing. Keep historical submissions according to a clearly stated facility policy.

Facility: admin and staff roles, invitations, pet search, today’s arrivals and departures, future calendar and room grid, unassigned stays, dog/cat room compatibility, unavailable room blocks, moves, conflict protection and reservation lifecycle. Let staff configure vaccine requirements by species, review evidence with reviewer and date, request updates, and find allergy, fear and medication flags in one step. Surface critical updates and require acknowledgment. Keep internal notes facility-only.

Plan a single-location, invite-first pilot with fictional data for demos. Prioritize profile reuse, intake review, care flags and occupancy. Defer public self-booking, payments, subscriptions, native apps, integrations and multi-location UI. Use a dated version of every submission and keep file access scoped. Treat admission as a facility policy decision.

Return the scope split by role, core user journeys, screen list, data model, permissions matrix, implementation milestones and measurable acceptance criteria. State any assumptions that change pilot behavior. Prioritize the smallest full workflow that can be validated with real operators before expanding.
```

## B. Design prompt for Figma Make

```text
Design an original clickable prototype for StayRoster. It is a single responsive web app for dog and cat boarding facilities. Pet owners use Pet Profile on phones and staff use Boarding Desk on desktop or tablet. Use fictional names and sample data. Choose a calm, high-readability visual style. Use clear labels, keyboard-friendly interaction patterns and status icons with text. Build for time-pressed front-desk staff and owners opening a link one-handed.

Prototype three connected tasks:
1. Mobile owner accepts “Pine Street Boarding” invitation, signs in, selects returning dog Luna, confirms feeding, enters an allergy and thunder fear, uploads a vaccine PDF with given and valid-through dates, reviews exactly what will be shared, and submits. Include a first-time pet, cat-specific habits, save and resume, field errors and an upload retry.
2. Staff opens Today's Arrivals, sees Luna's review status alongside an allergy flag, opens the review queue, previews the proof and accepts it or requests a correction. Show a visible, timestamped owner update to medication and an acknowledgment action. Demonstrate an overdue record and an empty queue.
3. Staff opens a date-based room grid with species labels and switches to list view. Drag is optional. Provide an accessible assign-room action with an eligible-room picker, a conflict state, an unassigned reservation, a room unavailable for cleaning, a room move and check-in or checkout.

Make owner sections short and progressive. Show contact, health, food, behavior and upload fields using realistic labels. Distinguish no known allergies from an unanswered question. Keep the dog and cat flows equally legible. For staff, put pet, dates, room, vaccine status and care flags within easy reach. Keep internal notes clearly staff-only. Include invitation expiry and mobile/desktop states. Return the linked prototype, screen inventory, key components and design tokens, and a short test script for these three tasks. All prototype interactions can use mock data.
```

## C. Coding prompt for Lovable, Claude Code or Codex

```text
Implement StayRoster as a small, testable web app. I am a nontechnical founder. Explain progress in plain English, provide a preview or local launch instructions, and tell me how to manually verify each completed milestone. Work in a single version-controlled repository. Use my Figma prototype or screenshots when supplied. In Lovable use the available Supabase and GitHub integrations. In a coding agent preserve the existing stack if suitable, or use a conventional TypeScript web stack with Supabase Auth, Postgres and private Storage if starting fresh.

Start now by creating a responsive demo with fictional data for two facilities, two owners, dogs and cats, expired and pending vaccine records, room conflicts and actionable care alerts. Use separate demo routes or identities for Pet Profile and Boarding Desk, label it Demo, and keep any demo role switching out of production. Deliver the runnable vertical slice and a short implementation plan. Then build real data milestones in order, using a private development environment:
1. Verified owner authentication, facility admin and staff memberships, staff-created stays, expiring email-bound invitations, owner-owned pet profiles, drafts and explicit sharing. Begin with one location per facility.
2. Implement private PDF/image proof uploads, vaccine dates and configurable species requirements, review and correction requests, versioned stay submissions, critical care flags and acknowledgment. Follow the field inventory below.
3. Implement arrivals, departures, calendar, room blocks, unassigned stays, moves, check-in and checkout. Use location time and explicit times. Treat occupancy as [arrival, departure). Enforce one pet per room at any instant and block overlapping assignments and room blocks with atomic database writes even under concurrency. Preserve room-move history, show late-checkout conflicts and support species compatibility.
4. Implement grant revocation, audit history, production-quality empty/error states, backup and restore instructions, and an end-to-end test run. Keep real data use and public deployment behind a human release decision.

Field inventory: Pet name, photo, dog/cat, breed, birthdate or estimated age, size/weight, sex and spay/neuter when relevant, owner, emergency contact, veterinarian, pickup contacts, vaccine name/given date/expiry/proof, allergies/reactions, medicines with dose/route/schedule entered by owner, feeding, litter preferences, fears/triggers and calming steps, handling, escape risk, compatibility and other concerns. Support multiple pets and returning profiles. Keep stay-specific changes separate from the owner's reusable profile unless the owner chooses to update it. Staff have a queue for missing, pending, accepted, rejected and expiring evidence, a short list of actionable care flags and staff-only notes. Require acknowledgment of major changes made after intake.

Authorize every data and document access. Apply row-level policies and private storage access, validate uploads and avoid exposing privileged keys. Only the invited verified owner may redeem an invitation. Scope new profile access to the grant and precise facility/stay. Submitted versions and any referenced proof must remain consistent and follow the stated retention settings. Facility A may never read Facility B's stays, reviews, notes or private files. An owner's edits must never silently overwrite prior stay submissions. Use facility-specific vaccine decisions, with dates labeled clearly. Allow authorized staff to request clarification and mark review decisions with an audit trail. Use sample data only until a developer has reviewed permissions, scheduling and recovery.

Acceptance checks: owner completes a first mobile submission, resumes a draft and reuses the same pet for a later visit; the wrong email and an expired invitation cannot redeem; an unshared pet/file is inaccessible to another facility; revoking a grant stops future access; a staff-only note is never visible to the owner; expired or unreviewed proof cannot appear accepted for a stay; changed allergy or medicine is visible on the arrival screen and can be acknowledged; concurrent overlapping assignments cannot both succeed; adjacent assignments respect the facility's turnover policy; incompatible and unavailable rooms cannot be assigned; staff can move a pet, check it in and check it out. Verify accessibility and useful errors on phone and desktop. Report tests run and any remaining work. Defer payments, public booking, marketplace, native apps, live vet integrations and multi-location UI.
```

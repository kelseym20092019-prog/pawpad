# StayRoster · Copy-paste build blueprint for Claude

Paste this entire document into the Claude conversation that is already building the app.

## 1. Build instruction

Act as the engineer finishing StayRoster today. Read the existing project first and continue from what works. Preserve the existing stack, database, and screens where they support this brief. Start implementing immediately. Use StayRoster, Pet Profile and Boarding Desk as temporary labels. Keep exactly two user-facing sides. A facility admin is a permission level inside Boarding Desk. Invite acceptance and sign-in are entry points shared by the app.

**Purpose:** Dog and cat owners enter their pet’s care information once. Facility staff see who is arriving, what each pet needs, and where it will stay. A front-desk employee must be able to identify a chicken allergy from Today without opening the full profile. A returning owner must be able to confirm a saved profile without filling out the same paperwork again.

**Today’s scope:** Implement all **Extreme high** features. **High** means the first follow-up if core work is complete. **Medium** and **Not important right now** go on the two-week review list. Use functional tables, lists, and forms. Reuse existing UI components. Ship the existing project’s normal web deployment if authorized and available. Use fictional data in any public demo. Use private authenticated access for live owner records. Configuration that needs an account or secret must be listed precisely as a launch dependency. Never simulate success for a real invite, upload, or save.

## 2. Pet Profile · Owner workspace

Keep navigation to **My Pets** and **My Stays**. On an invitation, go straight to selecting a pet or adding one. Use a short form with sections for Basics, Contacts, Health, Daily Care, and Behavior. Review before sharing. Show a clear save action and allow incomplete drafts. Collapse optional questions by default. Use phone-friendly controls.

### Exact field inventory

**Day-one rule:** Every Extreme high row is implemented today. A day-one field can be optional for the owner. Critical questions require an explicit answer, including “Unsure” where appropriate. Blank, unsure and no known issue are different values.

| Section | Field and behavior | Priority |
|---|---|---|
| Basics | Pet name and species (Dog or Cat) required. Optional profile photo with an initials fallback. | Extreme high |
| Basics | Breed or mix, with Unknown available. Birth date or estimated age in years/months, with Unknown available. Derive displayed age when birth date is known. | Extreme high |
| Basics | Weight, positive number with lb or kg, or Unknown. Height, optional positive number with in or cm. Label as height at shoulder and hide under optional details. | Extreme high |
| Basics | Sex and spayed/neutered status, with Unknown and optional completion. | Extreme high |
| Contacts | Verified owner email, owner name, primary phone, alternate emergency contact name and phone, veterinary clinic and phone. Allow “No alternate” and “Vet contact unavailable,” shown as such to staff. | Extreme high |
| Contacts | Authorized pickup contacts, optional repeatable name, phone, and relationship. | Extreme high |
| Vaccinations | Repeatable records with vaccine name, date administered, expiration or next due date if known, clinic if available, and supporting PDF/photo. One proof file can support multiple records. Allow proof before dates are known and flag for review. Preserve original files privately. | Extreme high |
| Allergies | None known, Yes, or Unsure. For each known allergy capture substance, reaction, and plain-language instruction such as “No chicken or chicken treats.” | Extreme high |
| Medications | None, Yes, or Unsure. For each medication capture name, owner-entered dose with units, route, schedule or specific due times, and administration instructions. Optional last dose and next due time for this stay. Preserve the owner’s wording. | Extreme high |
| Health | Current conditions, mobility or accessibility needs, recent concerns and additional notes. Prompt for none known, present or unsure. | Extreme high |
| Feeding | Food type or name, amount and unit, meals/times, restrictions and whether owner supplies food. One or multiple feeding entries with an optional note. | Extreme high |
| Routine | Dogs: potty break cadence and relevant crate or leash instructions. Cats: litter preferences, hiding behavior and indoor-only status. Optional exercise or play instructions for either. | Extreme high |
| Behavior | Fear or trigger, what the pet does, how to avoid it, what helps, and handling precautions. Capture dog, cat and people compatibility separately (OK, Needs separation, Unsure, or Not applicable). Capture escape risk and any bite history or other handling risk if disclosed. | Extreme high |
| Stay details | Owner sees facility, pet, dates, intake status and any requested correction. Owner can enter temporary instructions, choose whether to update the reusable profile, review and share. Show submission time and confirmation. | Extreme high |
| Extra profile details | Microchip number, coat/color, and favorite toys or comfort items as dedicated fields. The day-one notes fields can capture anything staff need immediately. | Medium |

### Owner workflow

1. Open a stay invite, verify the email it was sent to, view the named facility and stay dates, and select an existing pet or add one. A household with multiple pets creates separate profiles. Staff can create a stay per pet using the same owner email.
2. Create or update the reusable profile and upload supporting documents. Save drafts independently of sharing. Display upload state and allow retry.
3. Confirm stay-specific changes, see a review of the information shared with the facility, then submit. Preserve that version for the stay. Returning owners review saved information and confirm it instead of refilling it.
4. If staff request a correction or the owner has updated care instructions for an upcoming or active stay, let the owner explicitly resubmit an updated version. Flag changed critical details for staff. Editing My Pets by itself never silently changes a submitted stay.
5. Show a read-only summary of shared information, facility, date and status in My Stays. Owner sees their own profile and submitted stay information. Staff-only notes, other owners and room operations remain outside their permissions.

## 3. Boarding Desk · Facility workspace

Keep navigation to **Today**, **Calendar**, and **Pets**. Put room inventory and vaccination rules under Settings. Use a separate admin permission for facility settings and staff invitations. Use a date selector and search rather than adding extra pages.

| Screen | Exact behavior | Priority |
|---|---|---|
| Today | Default to the facility’s local date. Show Arriving today, Departing today, Currently checked in, and Needs attention. Arrival count is scheduled pet stays for that date, excluding canceled stays. Mark already checked-in arrivals individually. On phones show stacked cards. On desktop show a scan-friendly list. | Extreme high |
| Arrival summary | Name, species, breed or size if known, arrival time, owner name, room or Unassigned, stay status, intake status, vaccine status and the highest-priority actionable care flags. Sort by arrival time. Click or tap the entire row for details. Example: “Luna · Dog · 10:00 AM · Kennel 2 · Chicken allergy — no chicken treats.” | Extreme high |
| Needs attention | Incomplete intake, missing/pending/expired vaccine evidence, unassigned room, medication due during stay when a specific time is supplied, and unacknowledged critical changes. Keep allergies, severe fears, separation and handling flags visible even after acknowledgment. Use text labels as well as color. Link every item to the affected stay. | Extreme high |
| Full stay | Show summary and care flags first, then Health & Vaccines, Feeding & Medications, Behavior, Contacts, and Stay Details. Include click-to-call owner/emergency/vet contacts, owner-provided instructions, current and prior submission, and staff-only notes. | Extreme high |
| New stay | Enter owner email, arrival, departure and optional room. Send an email invitation or expose an authenticated staff copy-link action if mail delivery is unavailable. Bind invite to the named stay and verified email. Support resend, expired state, cancel and reissue. | Extreme high |
| Calendar | Date picker with Today, previous/next, and a day list. Show each room and its scheduled pet/time for selected date, plus unassigned stays and arrivals/departures across the selected date. Allow jump to any date. No drag interaction required to complete assignments. | Extreme high |
| Room operations | Admin names rooms or kennels, selects Dog, Cat or Both, and can block a room for a date/time range. Staff assign or move a pet through a picker, with clear conflict errors. Allow unassigned confirmed stays. Show currently occupied rooms and preserve reassignment history. | Extreme high |
| Stay actions | Confirm, check in, check out or cancel. Display scheduled times and record actual check-in/out. Flag late checkout against a following assignment, and prevent check-in to a room already physically occupied. | Extreme high |
| Vaccine review | Open the original proof, enter or confirm dates if necessary, and mark missing, pending, accepted, correction requested or expired for the stay. Record reviewer/time and reason for correction. Facility admin can create named requirements per species and select valid at arrival or through checkout. Show “Requirements not configured” where applicable. | Extreme high |
| Pets | Search facility-authorized pets by pet or owner name. Show latest submitted summary and facility stay history. Multiple pets in one household are separate entries. | Extreme high |
| Operational extras | Week room grid, automatic owner reminders and a daily printable arrivals sheet. | High |
| Future scheduling | Drag-and-drop room moves, bonded/shared rooms, multi-location controls and external calendar/booking sync. | Medium |

**Readiness is separate from stay status.** Show intake, vaccine review and room readiness separately. An uploaded file starts pending. An accepted record that expires under facility rules becomes out of date for that stay. If a pet is missing requirements, show the reason before check-in and follow the facility’s admission decision. For a permitted exception, require a facility admin, a reason, and an audit record. Keep a clear warning visible.

## 4. Shared implementation rules · No third workspace

- Use existing identity and persistence. If absent, add managed authentication, relational storage and private file storage. Store the facility timezone and explicit arrival and departure timestamps. Compute Today on the facility’s clock. Display date-only vaccination values as dates.
- Model users, facility memberships, owner pets, vaccine records and proof files, rooms, room blocks, stays, timed room assignments, invitations, dated submissions, reviews and acknowledgments. Facility admins manage their staff. Owners own their reusable profiles.
- Validate permissions on the server and in database and storage policies. Each staff member can see only authorized facility data. Stay invitations expire and can only be used by the verified intended email. Staff see the version the owner submitted for that stay and its authorized proof. Keep proofs private. Validate file type and size; use short-lived authorized links and keep credentials private. Version or otherwise preserve the proof referenced by an already submitted record.
- Use arrival inclusive, departure exclusive for room reservations. Require departure after arrival. For example, Kennel 2 may be reserved 9:00–12:00 and 12:00–15:00 if no room block intervenes. Block overlapping assignments and unavailable intervals in an atomic database operation even if two staff members save at once. One pet per room at a time. Assign compatible rooms only. A move ends the old assignment and starts the new one atomically. Canceling frees the future reservation.
- Critical changes include new or updated allergies, medications, and handling/escape risks. Display what changed, when and which stay it affects. Acknowledgment records staff member and time. It clears the “new change” marker and preserves the underlying care flag.
- Allow staff to operate with incomplete intake and support clear empty, error, loading and saved states. Use inline validation and labeled controls. Do not mark a feature complete if it only works on mock data.
- A private indexed database and authenticated file store are launch dependencies for real data. Where unavailable, complete the clickable build with fictional records and explicitly label it Demo. Report actual deployment and delivery status.

## 5. Rover feature comparison and priorities

Adapt the underlying workflows in an original interface. Rover publicly documents editable profiles with care and veterinary info, a care worksheet covering routines, feeding, handling and behavior, and a date-based booking calendar. The facility-specific features below are StayRoster requirements. The ranking reflects the day-one boarding workflow.

| Priority | Borrow or adapt from Rover | StayRoster-specific decision | When |
|---|---|---|---|
| **Extreme high** | Reusable pet details, daily care instructions, veterinary contacts, feeding and potty/litter routines, fears and behavior, date-based bookings | Owner invitation and explicit profile sharing, weight and optional height, vaccine proof and facility review, arrival count and care flags, searchable pet details, room assignment/conflict handling, and check-in/out | Build and launch today |
| **High** | Broader calendar and capacity patterns | Week view by room, low-noise intake reminders, printable arrival summary | First pass after the day-one workflow is working |
| **Medium** | Availability and richer pet-profile details | External booking/calendar sync, richer pet metadata, multi-location management, room drag-and-drop, approved shared rooms | Revisit at the two-week review |
| **Not important right now** | Marketplace discovery, provider listings, reviews, shopper-facing booking and payments | Public search, ratings, owner self-booking, billing, chat, native apps, photo updates and loyalty | Revisit in two weeks only if demand justifies them |

Rover references: [Pet profiles](https://support.rover.com/hc/en-us/articles/206195383-How-do-I-add-edit-or-delete-a-pet-profile), [Meet & Greet care worksheet](https://www.rover.com/blog/wp-content/uploads/rover_meet_and_greet_worksheet.pdf), [Calendar booking details](https://support.rover.com/hc/en-us/articles/14637360720532-Viewing-booking-details-on-calendar), [Booking with an owner](https://support.rover.com/hc/en-us/articles/202838444-How-do-I-book-with-an-owner).

## 6. Tell Claude to execute in this order today

1. Inspect the current project. Identify the existing screens, schema, authentication and deployment target. Preserve completed work.
2. Connect a staff-created stay to an owner invite, profile, submission and staff view. Implement this against working persistence, including file upload and staff review.
3. Build Today with five sample arrivals across dogs and cats, one actionable allergy, one correction request and an unassigned pet. Add the full pet view, date-based calendar, room rules and check-in/out.
4. Run a quick same-session launch check using fictional records. No separate pilot period. Verify owner invite → share → staff review → assign → check in, repeat intake without retyping, changed care flag, cross-facility file denial, and blocked overlapping assignment. Check phone and desktop.
5. Publish through the project’s authorized deployment path where available. Return the actual launch URL or preview, what works, what remains blocked, and any account setup needed. Start implementation now.

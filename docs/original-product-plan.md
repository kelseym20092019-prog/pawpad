# StayRoster
## Product blueprint and launch plan
Working name · December 2026

**Build one mobile-friendly web app with two workspaces.** Pet owners use **Pet Profile** to enter care details once, update them, and share them with a facility. Facilities use **Boarding Desk** to see upcoming stays, review vaccination proof, assign rooms or kennels, and find the instructions they need at check-in. The facility is the buyer. Owners join through their facility’s invitation.

**First use case:** A pet already has a reservation. The facility sends an intake link. The owner shares their profile and confirms what’s different for this stay. The boarding team reviews it before the pet arrives. Start with one location per pilot customer, dogs and cats, and staff-created stays. Assume a U.S. pilot in one local market for discovery and name research. Confirm the geography before setting facility policies.

## 1. Product feature map

| Area | Pet Profile for pet owners | Boarding Desk for facilities |
|---|---|---|
| Access | Open a mobile link, sign in by email, save progress, manage multiple pets | Admin and staff sign-in, assign staff roles, invite an owner against a stay, resend or revoke pending invites |
| Pet identity | Name, optional photo, dog or cat, breed or mix, birthdate or estimated age, weight with units, sex and spay/neuter status when relevant | Search by pet or owner, distinguish pets with the same name, filter by species, stay status and review status |
| Contacts | Owner name, phone and email, emergency contact, veterinary clinic and phone, authorized pickup contacts where required | View relevant contacts during a stay, with phone actions on mobile |
| Health and vaccinations | Record vaccine name, date given, expiry or next due date when known, clinic and PDF or photo proof. Update and resubmit | Configure requirements by species and location. Review proof, request clarification and see missing, pending, accepted, rejected or out-of-date requirements. Show reviewer, date and notes |
| Care instructions | Structured allergies and known reactions, medications with owner-provided dose, route and schedule, feeding instructions, medical concerns and accessibility needs | Surface critical allergies, time-sensitive medication and special handling prominently in arrivals and stay details. Include staff acknowledgment for critical updates |
| Behavior | Fears and triggers such as thunder or handling, signs of stress, escape risk, other-animal compatibility, handling advice and calming strategies | See specific triggers and the corresponding handling instructions before rooming or handling the pet |
| Stay intake | Confirm current instructions, add stay-specific changes, see what was shared and follow up on requested corrections | Create and edit stays, mark confirmed, checked in, checked out or canceled, and retain the submitted version and change history |
| Calendar | See own stay dates and readiness requests | See today’s arrivals and departures, upcoming stays, occupancy and unassigned stays. Use a date-based room or kennel grid and a list view |
| Room assignment | Provide relevant housing notes such as bonded companion or separation needs | Define dog and cat spaces, mark rooms unavailable, assign and move guests, prevent conflicting allocations and surface transfers |
| Sharing | Choose the pet for each invite, confirm sharing with the named facility, view active shares, revoke future access | See submitted data for authorized stays and manage internal notes with visibility limited to facility staff |

**Required-field design.** Use structured questions, plain language and conditional follow-ups. Separate “none known” from “unsure” and from an unanswered field. Accept approximate age and mixed or unknown breed. Provide a clear example for vaccine proof and let owners finish later. For cats, include litter preferences and hiding behavior alongside medication and handling. Avoid duplicating the entire profile for repeat stays. Ask owners to confirm changes each time.

**After the pilot:** Reminder automation, CSV import or integrations with existing booking systems, co-owner access, same-room boarding for approved bonded pets, multi-location operations, optional facility-specific agreements, and a care-task log if staff need one.

**Later candidates:** Owner self-booking, payments, reporting, native apps, vet-system integrations, and boarding marketplace. Pricing is a separate discussion.

## 2. How the two sides connect

1. A staff member adds a stay with a facility, arrival and departure, and owner email. The stay can be unassigned.
2. The owner signs in with the invited email, creates or selects a pet, confirms sharing with that facility, and submits a profile plus stay-specific instructions.
3. The system creates a copy of the submitted details tied to the stay. The owner keeps the reusable master profile. The facility gets the submitted version, relevant vaccine evidence and a review queue.
4. Staff review the evidence against their own requirements, handle missing information and assign a suitable room. The calendar displays room availability and the desk displays care flags.
5. If the owner updates critical details, they explicitly share the change for the affected stay or the app prompts them to do so. The desk surfaces the new version and highlights the difference until staff acknowledge it. Preserve the prior version.
6. On subsequent stays, the owner picks the same pet and confirms the current profile. Sharing creates a grant for that facility and stay. Revocation ends future access to the reusable profile or new versions. Clearly disclose how the facility handles previously submitted stay records. Keep the smallest useful record for the time established in the pilot’s retention policy. Keep staff-only notes separate from owner-visible requests.

**Example:** Jamie enters Luna’s details once. At the first boarding stay, the desk sees “chicken allergy” and “startles at loud doors,” plus the vaccination proof. When Jamie books elsewhere, the second facility gets a new submission after Jamie accepts its invitation. Each facility has its own review decision and room calendar.

### Data model and implementation decisions

| Record | What belongs there |
|---|---|
| Owner and pet | Owner-controlled contact data and multi-pet profiles |
| Clinic proof and vaccination | Vaccine dates, document metadata and private file reference. Keep proof versions immutable where a stay references one |
| Facility, staff membership and room | Location timezone, species compatibility, staff roles, room status |
| Stay and room assignment | One pet per stay, planned times, lifecycle and separate assignment intervals for future moves |
| Invitation and sharing grant | Verified recipient, facility, scoped stay, expiry, redemption or revocation status |
| Stay submission and review | Versions, accepted proof decisions, flags, change acknowledgments, audit events and separate internal notes |

Use a private database and file storage, server-side authorization and a permissions test suite. Invite links should expire and require the invited account to sign in. Use a managed email service for delivery. Keep sensitive care details out of email. Log permission changes, reviews and room changes. If using Supabase, use row-level access policies on exposed tables and private storage policies. Verify least-privilege access, short-lived document links, upload limits and file validation, backups, and restore before using real data. Ask a developer to review those controls and ask pilot facilities to agree on policies for access, retention and deletion before rollout.

**Calendar rules.** Start with one pet per room at any instant. Use the location’s timezone and explicit check-in and checkout times. Treat the departure timestamp as the end of occupancy so an adjacent booking can start at the same time if turnover policy permits. Configure a cleaning buffer only if pilot workflows require one, or enter it as a room block initially. Moves split room assignments while keeping one stay. Active room blocks and assignments must conflict at the database level even when two staff members save concurrently. A late checkout must surface the conflict for staff to resolve. Allow staff to hold unassigned reservations so an unavailable room doesn’t hide a confirmed stay.

**Vaccination decisions.** Facility admins set requirements by species and decide whether evidence must cover arrival or the whole stay. The app flags missing dates and upcoming expirations. For the pilot, gate ready status on staff review and record review decisions. The facility decides admission under its policies. The app stores dates and evidence and makes no medical judgment.

## 3. Research and positioning

| Comparable product | What its documentation confirms | Implication |
|---|---|---|
| Gingr | Owners can update pet profiles, request reservations and upload immunization records | Online intake and vaccine uploads are established features |
| Revelation Pets | Its feature page describes an online booking portal with registration and vaccine records, alongside boarding tools | A long feature list won’t distinguish a new entrant |
| KennelBooker | Its portal lets owners sign up, manage pets, book and pay | Full booking replacement creates a larger sales and migration challenge |
| PetDesk | Owners can share clinic-synced reminder records by email | Portable records have adjacent alternatives, including tools owners may already use |

**Positioning to test:** “Give every arriving dog or cat a care profile your team can use at check-in.” Demonstrate the second visit: the owner confirms the same profile in seconds, and the front desk can find food, fears, allergies, vaccine status and the room assignment from the arrival list. Treat reusability across participating facilities as an additional benefit to test. The research above establishes overlap in current offerings. It does not establish market exclusivity or how much time this will save.

**Most promising first buyer:** An owner or operations manager at an independent boarding facility with recurring customers and a paper, PDF, email or fragmented intake process. Have the front desk and animal-care leads test it with them. Facilities happy with a bundled system may be a weaker starting segment. Ask what they would have to enter twice before proposing an integration.

## 4. Build order and decision gates

The schedule is a planning estimate for a narrow pilot. Progress depends on recruiting facilities and completing the verification below.

| When | What to do | Why and what earns the next step |
|---|---|---|
| Weeks 1–2 | Interview 8–12 operators and 5 owners. Ask staff to walk through a recent check-in, show blank forms, and describe a late vaccine or room conflict. Capture current staff minutes, follow-ups and systems | Recruit at least 2 facilities willing to supply example forms, test weekly and run a limited pilot. Look for repeated problems with intake, alerts or room visibility |
| Week 2 | Build a Figma Make prototype. Have 3–5 staff and 3–5 owners try it with fictional data | Watch users complete an invite, find an allergy, review a vaccine and assign a kennel without guidance. Revise confusing fields before building |
| Weeks 3–5 | Build the first end-to-end workflow in a private test environment. Start with sharing and document review, then add arrivals, room grid and conflict handling | Verify one owner can reuse a profile, one facility can review it, and another facility cannot see it without its own submission |
| Week 6 onward | Review permissions and backup recovery. Run a small pilot with two facilities, each selecting a limited set of stays. Keep their existing process available during the trial | Compare pilot performance to their baseline and ask the decision maker whether they want to continue |
| After pilot | Fix the biggest cause of repeat work or failed check-in, then expand locally | Expand when facilities keep using it and staff can point to measurable improvements |

### Failure modes worth addressing early

| Risk | Response |
|---|---|
| Staff have to enter every booking twice | Start with facilities with simple intake or staffing pain. Time the second entry. Prioritize import or integration if duplication cancels the savings |
| Vaccination date and valid-through date get confused | Label both fields, use actual proof, show review state and apply explicit facility rules |
| Staff miss changed medication or allergy | Name the change on the arrival screen, show when it was submitted, and require acknowledgment by staff |
| Double booking or late checkout | Enforce room conflicts in the database, show unassigned stays, and provide an auditable room-move workflow |
| Owner abandons a long form | Mobile layout, save and resume, conditional questions, and a staff-assisted process for owners who need it |
| A record goes to the wrong facility or owner | Verify account identity, scope sharing to the stay, enforce staff roles and access isolation, and verify revocation |
| Adoption sounds good but nobody changes their process | Ask for actual pilot commitments. Measure work saved and what still happens outside the app |

## 5. AI tools and workflow

| Job | Tool | Why I’d use it |
|---|---|---|
| Design, first choice | **Figma Make** | Generate a clickable mobile owner flow and desktop staff dashboard from the design prompt. Use it for interviews and iteration |
| Design critique and wording | **Claude** | Refine form questions and review workflows, error messages and accessibility alongside the prototype |
| Coding, easiest start | **Lovable** with **Supabase** and **GitHub** | Start from browser chat, use managed auth/database/storage, and connect the project to version control early |
| Coding in a repository | **Claude Code** or **OpenAI Codex** | Both are suited to working through code, migrations and tests. Choose one as the main tool once development moves into a repository |
| Coding alternative | **Grok Build** | xAI offers a coding agent. Consider it if you already use Grok and want to evaluate its workflow against the same milestone |

Use Figma Make and Lovable for the initial demo. If you want Claude to do the coding, use Claude Code with the coding prompt and keep Figma for design. Either path gets one shared spec, one repository and a clear set of acceptance checks. Give the builder the approved prototype link or screenshots, field rules and examples. Keep the project, database and repository in accounts you control. Have a developer review access controls and scheduling before live use. The supplied prompts tell each tool where to start.

## 6. Marketing and founder-led sales

**Buyer promise:** “Collect care instructions and vaccine proof before arrival. Give your staff one place to see who’s coming, what they need and where they’re staying.”

| Stage | Channel and action | Measure |
|---|---|---|
| Recruit | Build a list of 30 local independent boarding facilities from public listings and referrals. Start with 10 personalized messages and a short phone follow-up where appropriate | Replies, workflow interviews and pilot commitments |
| Capture demand | Build a simple landing page with a 90-second demo and “Request a pilot.” Show the owner completing a repeat stay and staff spotting an allergy and assigning a room | Qualified demo requests and completed discovery calls |
| Onboard | Work with two pilot sites. Configure pet requirements and room inventory together, name a staff lead and choose a subset of stays | Time from setup to first completed intake and weekly use by staff |
| Measure | Compare baseline with pilot for median intake time, completion before arrival, vaccine chase-ups, duplicate entry time and care flags acknowledged | Example pilot targets: 25% less staff intake time, 80% of invited stays complete before arrival, and both pilot sites wanting to continue. Treat these as targets and report denominators |
| Expand | With permission, turn pilot results into a case study. Ask for introductions to neighboring facilities. Test outreach through local pet-care networks and relevant industry groups | Referral-to-demo rate, onboarding time and continued usage after 30 days |

**Outreach draft**

> Hi [Name], I’m building a tool for boarding facilities that collects vaccine proof and care instructions before check-in and puts them next to arrivals and kennel assignments. I’m looking for two local facilities to help shape the first version. Would you be open to a 15-minute call to walk me through a typical check-in and tell me where the paperwork slows your team down?

**Discovery prompts:** What do you collect again for returning pets? What happens when proof expires during a stay? Who resolves room conflicts? Where do staff look for allergies once the owner leaves? How much staff time does one intake take, including follow-up? What would stop you from trying this on five stays?

## 7. Naming

| App name candidate | Owner workspace | Facility workspace | Tone |
|---|---|---|---|
| **StayRoster** | **Pet Profile** | **Boarding Desk** | Clear, operational, dog- and cat-friendly |
| Room & Paw | My Pets | Boarding Desk | Warm and hospitality-oriented |
| Pawfolio | Pet Profiles | Stay Desk | Owner-profile emphasis |
| Stay & Sit | My Pets | Facility Desk | Friendly and easy to say |

Use **StayRoster** in the prototype. Caption the owner workspace “Your reusable care profile.” Pet Profile reduces confusion with travel documentation. These are working names. Check similar marks, domains, social handles and relevant markets before investing in a brand. Pricing is intentionally deferred.

## Research links

- Boarding competitors: [Gingr Customer Portal](https://support.gingrapp.com/hc/en-us/articles/28303758802189-Customer-Portal-Feature-Overview), [Revelation Pets features](https://www.revelationpets.com/features), [KennelBooker portal](https://help.kennelbooker.com/en/articles/6976105-online-booking-portal-online-bookings)
- Adjacent product: [PetDesk record sharing](https://petdesk.zendesk.com/hc/en-us/articles/360052833813-Accessing-or-Editing-Pet-Reminder-Prescription-Records)
- Design and coding: [Figma Make](https://www.figma.com/make/), [Figma AI](https://help.figma.com/hc/en-us/articles/23870272542231-Get-started-with-Figma-AI), [Lovable Supabase integration](https://lovable.dev/supabase-integration), [Lovable GitHub sync](https://docs.lovable.dev/integrations/github), [Claude Code](https://code.claude.com/docs/en/overview), [Codex and Figma](https://developers.openai.com/blog/building-frontend-uis-with-codex-and-figma), [Grok Build](https://grok.com/news/grok-build-cli)
- Implementation references: [Supabase row-level security](https://supabase.com/docs/guides/database/postgres/row-level-security), [Supabase storage access control](https://supabase.com/docs/guides/storage/security/access-control)
- Naming reference: [USPTO comprehensive clearance search](https://www.uspto.gov/trademarks/search/comprehensive-clearance-search-similar-trademarks)

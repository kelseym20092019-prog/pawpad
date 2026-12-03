# Product decision log

## 2026-12-02

| Decision | Current direction |
|---|---|
| Product and buyer | One responsive web app for dog and cat boarding. Facilities are the buyers. Owners participate by invitation. |
| Workspaces | Pet Profile for owners and Boarding Desk for facility staff. Facility admin is a permission level. |
| Owner intake | Reuse one profile per pet. Include measurements, vaccination dates and proof, contacts, health and medications, food, routines, and behavior. Height is optional. Share a dated submission per stay. |
| Staff workflow | Lead with Today: arrival count, pet summaries and immediate care instructions. Open the pet for full details. Include vaccination review, departures, kennel calendar, conflict prevention and check-in/out. |
| Release scope | Start with Extreme high items in the current blueprint. Do a quick launch check with fictional records in the same session. Review lower priorities in two weeks. The earlier five-week plan is historical. |
| Naming | StayRoster, Pet Profile and Boarding Desk are temporary. Final branding is open. |
| Sequencing | Finish documentation now. Begin implementation in the app repository after the project owner gives the go-ahead. Design discussion, marketing and pricing are deferred. |
| Decision ownership | Record new product decisions here. Update the current blueprint when a decision changes implementation scope. |

## Open decisions

- Final name and design direction.
- App stack and deployment settings if the implementation repo has no existing setup when work starts.
- Facility-specific vaccine requirements, admission policies and retention settings.
- Pricing, marketing and lower-priority features after core implementation.

See the [current build blueprint](build-blueprint.md) for exact scope, the Rover comparison, and acceptance checks.

## Owner-first release focus

- Lead with My Pets. A person can create an account, build a reusable pet profile, and share it without booking a stay.
- Owners can include selected care details and vaccination documents in a read-only copy for a groomer, vet, or other provider.
- The link expires in 1, 7, or 30 days and the owner can revoke it. A recipient label is optional and serves as a reminder for the owner. Possession of the link grants access to the selected data while the link is active.
- Keep the existing facility invitation and dated stay submission workflow available under My Stays & Boarding Desk.
- Verify this release locally with fictional data. Cloudways deployment, live email and backup verification are release dependencies.

## December 3 — Boarding-first workflow

- Use the supplied mobile references for a warm cream background, evergreen primary actions, soft sage, sand and blue cards, rounded pet photos and simple navigation.
- Owners book directly from a boarding facility’s booking link. Show available runs for the selected dates and species without displaying other customers or pets.
- Staff opt in to online booking, set drop-off instructions, and see the pet and care details for each reservation. Owners can mark drop-off on arrival day. Staff still confirm receipt through check-in.
- Owners can add a photo to their pet profile.
- Owners use the app free. Facilities are the intended paying customers; billing is deferred.
- Defer nearby facility discovery, messaging and care updates, and groomer or vet sharing. Existing share links are preserved while sharing is removed from the main owner navigation.

## Boarding accounts and reservation approval

- Account type is fixed at signup and enforced on the server. Boarders use Boarding Desk. An owner signs up through a facility link and uses the pet and stay workspace.
- Boarders configure facility information, species-compatible runs, nightly prices, drop-off instructions, and blackout dates. Owners see only available runs for their selected dates.
- An owner requests a run. A pending request temporarily holds it. Declining frees it. Staff see the pet name, run and dates before deciding. Full pet details and proof are released to facility staff after acceptance.
- Acceptance shows and posts the boarder's instructions in the owner's stay. The owner can mark drop-off; staff separately confirm check-in. Accepted stays have a private two-way message thread.
- Facility billing, paid owner reservations, location discovery, and vet/groomer sharing are outside this preview. Use the supplied palette and Finch's friendly, manageable flow as design inspiration for an original interface.

## Petfence brand book

- Public brand: Petfence. Tagline: Every Paw In Place. Use the paw-in-heart mark, Quicksand headings, Nunito body text, and the Matcha, Deep Matcha, Soft Sky, Alabaster, Chai, and Carob palette.
- On phones, signed-in navigation uses Home, Pets, Updates, and Account. Boarder and owner permissions remain separate. Stay photos are shared with the owner and the facility; feeding and care tasks stay staff-only.
- Publish public pages for boarding places, pet owners, pricing, about, help, privacy and terms. Business pricing, confirmed support details, native downloads, social links, and legally reviewed policies are release inputs. Payments, invoices and signed waivers are later scope.

# Beautytox Medical Aesthetics, sample website

Built 2026-12-07. Archetype F5 Bento Dashboard. Live at https://icesage101.github.io/beautytox-sample/

## Archetype
F5 Bento Dashboard, from ~/workspace/brainstorm/FORMAT-LIBRARY.md. No long narrative scroll. The whole offer sits in one asymmetric 12 column grid of mixed-size blocks: a big brand block, a looping photo block, a stats strip, a scrolling marquee, the treatment board with filter tabs, a method block, an FAQ block, the booking block inside the grid, and a visit block. Dense, data-forward, everything visible almost at once.

## One big idea
The treatment board. Every treatment is one tile on a single board you can read at a glance, and the booking tile sits inside the board, not below it. The board answers the booking gap directly: the clinic's own booking button used to open a third party booking page in a new tab, so a new client left the clinic's own site to book. On this sample the enquiry never leaves the page.

## References studied
1. Fountain, Awwwards nominee Dec 4 2026 (awwwards.com/sites/fountain). Doctor-led treatment plans with a concierge experience, product animation, calm dashboard-like presentation. Borrowed: the plan as the product, and calm motion over spectacle.
2. Zarla med spa roundup (zarla.com/inspiration/med-spa), real clinics Upkeep, Cienega Medical, Skin Verse, Peachy. Borrowed: Cienega's concern-based menu you can scan in seconds, Skin Verse's treatment marquee strip, and the rule that medical proof sits beside the promise.
3. Likha Aesthetic Clinic (likhaaesthetic.ie), Awwwards-winning aesthetic clinic site, 6 awards including Best UI and Best UX. Borrowed: restraint, the clinic earns trust by being calm and specific, not loud.

## Palette
Pale lilac grey ground #EDEAF1, deeper lilac grey #E4DFE9, charcoal ink #232028, soft ink #4A4552, muted grey #7A7484, white cards #FFFFFF, soft rose accent #D96C7E with deep rose #B94E63, rose soft #F6E3E7, lilac #CFC6DE. One accent only: soft rose. Differs from recent samples: no teal, no brass, no clay, no plum field, no signal orange.

## Type pairing
Fraunces (serif, with italic accents) for display headlines and big figures, Inter for body, labels and UI. The serif carries the premium clinic feel, the sans keeps the board data readable.

## Motion
Motion floor met with a continuous looping photo crossfade in the photo block, 5 second cycle, plus a slow 18 second zoom pan on the active photo, both running on load with no scrolling or hovering. A scrolling treatment marquee loops continuously. Count-up numbers in the stats strip run when they enter view. Card hover lift, image zoom on hover, button shine sweep plus 0.96 press, smooth FAQ opening. GSAP 3.12.5 plus ScrollTrigger via jsdelivr CDN only; all initial animation states are set in JS, so the page is fully readable if the CDN fails. prefers-reduced-motion fully respected: loops, marquee, counters and reveals all stop, counters jump to final values. Finished with better-ui and better-motion numerical values: outer radius equals inner radius plus padding, layered shadows, 0.96 press over 150ms ease-out, 100ms stagger language on entrances, 300ms ease-out enters with 12px travel.

## Booking flow
Inside the grid. Treatment picker with 7 generic treatment names, appointment type picker (Consultation, New treatment appointment, Follow-up appointment), preferred date picker (no past dates) and preferred time picker, name, phone and email. Submitting generates a reference in the format BTX-YYMMDD-XXXX, shows it on screen, and composes an email to bebeautiful@beautytox.ca with the reference, treatment, type, date, time and contact details. The confirmation panel notes this is an enquiry, not a confirmed booking, and that times are preferred times, not a live calendar. Every treatment tile has a "Book this" button that preselects the treatment and scrolls to the form. Floating contact button opens an email to the clinic.

## Honesty notes
- Facts used, all verified: business name Beautytox Medical Aesthetics; King Street West, Toronto, Ontario; email bebeautiful@beautytox.ca; Instagram @beautytox.med; phone 416-347-8884; led by Nurse Sharda, RPN; treatments offered on the clinic's own site and listings (Botox/Dysport, dermal fillers, lip filler, microneedling, laser hair removal, facials, chemical peels).
- No prices anywhere. Every treatment says "Confirm price on booking". The clinic's own laser hair removal page does publish prices, but this sample follows the standing rule and confirms price at booking, so no price is shown.
- No reviews or testimonials section. The clinic's own site shows a 4.9 rating from 50 plus reviews, but the brief says omit reviews, so none are shown.
- No opening hours shown. Hours on third party listings were not verified on the clinic's own site, so the visit block says "Confirmed when you book".
- No medical claims. Copy sells only the consultation and appointment enquiry flow. No results, safety or efficacy claims.
- Stats strip counts only things that are true of the page itself: 7 treatment groups on the board, 3 steps from first message to appointment, 1 clinic on King Street West, 2 ways to reach the clinic.
- FLAG FOR THE PARENT: the clinic's own live site (beautytox.ca, checked 2026-12-07) currently lists an Oshawa address, 2103 Lowry Drive, Oshawa, Ontario, while the brief and the place listing give 121 King Street West, Toronto. The sample uses the Toronto address from the brief. Confirm with the business which address is current before sending.
- Photos are generic Unsplash spa and clinic images, all verified returning HTTP 200 on 2026-12-07. They are illustrative, not the clinic's own rooms.
- Footer credit reads "Sample website built by Villesage" as plain text, no link.
- No em dashes or en dashes anywhere in the copy.

## Design direction
Bento dashboard, lilac grey and soft rose, Fraunces plus Inter. Two structural differences from the last samples built: the offer is a grid of tiles instead of a scrolling story, and the booking form is a dark tile inside the grid rather than a band at the bottom.

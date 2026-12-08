---
post: topical
date: 2026-12-08
edition: Flow
module: Corridor care — the exit problem
routes: /flow · /bed-management · /discharge-hub
status: Screenshot is a genuine platform capture of community bed occupancy (/bed-management, Live), build B-592, seeded units. Every status in the post matches the site's own capability tables.
needs: Attach shots/corridor-bed-occupancy.png and put the explainer link in the post.
shot: ../shots/corridor-bed-occupancy.png
pdf: ../explainers/corridor-care.pdf
link: https://commvita.com/explainers/commvita-explainer-corridor-care.html  # verify www vs apex before posting
card: ../cards/2026-12-08-corridor-care.png
card_kicker: Corridor care
card_headline: Corridor care is an exit problem
card_sub: What it tells you today, and the four things that would let it count
---

Corridor care isn&rsquo;t an emergency department problem. Almost none of the causes sit inside the department.

Somebody is on a trolley in a corridor because there&rsquo;s no cubicle. There&rsquo;s no cubicle because the assessment unit is holding people who need a ward bed. There&rsquo;s no ward bed because somebody medically fit to go home is still in one, waiting on a care package, a transport booking, or a decision nobody owns.

The corridor is the last place the pressure shows and the first place everyone looks.

The screenshot is community bed state. Occupancy by unit, what&rsquo;s predicted to free up over the next 24, 48 and 72 hours, and every delayed transfer with the reason against it. The reason is the useful part. &ldquo;Three delays&rdquo; is a number. &ldquo;Two waiting on a care package and one waiting on transport&rdquo; is a job list with two owners.

Behind it, the flow canvas draws the whole system as one line and works out the single constraint holding everyone up, from a live model fed by real operational data.

Most of that sits in the &pound;1 Flow Edition, which is the part people don&rsquo;t expect.

Now the bit worth being straight about. commvita can tell you why your corridor is full. It can&rsquo;t yet tell you how many people were cared for in one, or for how long, which is what the national measure asks for. The model holds no space type meaning &ldquo;this isn&rsquo;t a designated care space&rdquo;.

Closing that comes down to four things: a space type on the location model, a clock that starts when somebody occupies one, the qualifying time held as a dated configuration value, and the count fed into the returns that already populate from Flow. All four sit on a model that already tracks bed state, occupancy and every movement between locations.

It&rsquo;s worth building in the model rather than in a separate return. Corridor hours counted beside the constraint that caused them show whether clearing last month&rsquo;s delayed transfers moved the number. A standalone count tells you how bad it was. This tells you whether what you did worked.

Six pages, including the scope and the assumptions behind it.

https://commvita.com/explainers/commvita-explainer-corridor-care.html

Screenshot is from the running system on seeded units, build B-592.

#NHS #PatientFlow #UrgentAndEmergencyCare #DigitalHealth

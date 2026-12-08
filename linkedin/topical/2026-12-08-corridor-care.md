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
card_sub: What it shows you today, and what still needs building
---

Sir James Mackey has said corridor care has become normalised in the NHS. Yvette Cooper has committed to ending it. Under Andy Burnham it sits among this government&rsquo;s stated priorities, trusts have been given deadlines, and corridor care is moving into how hospital performance gets measured.

Which brings an awkward problem with it. You can&rsquo;t prove you&rsquo;ve ended something you can&rsquo;t count.

Start with why it happens. Corridor care isn&rsquo;t an emergency department problem, and almost none of the causes sit inside the department.

Somebody is on a trolley in a corridor because there&rsquo;s no cubicle. There&rsquo;s no cubicle because the assessment unit is holding people who need a ward bed. There&rsquo;s no ward bed because somebody medically fit to go home is still in one, waiting on a care package, a transport booking, or a decision nobody owns.

The corridor is the last place the pressure shows and the first place everyone looks.

The screenshot is community bed state. Occupancy by unit, what&rsquo;s predicted to free up over the next 24, 48 and 72 hours, and every delayed transfer with the reason against it. The reason is the useful part. &ldquo;Three delays&rdquo; is a number. &ldquo;Two waiting on a care package and one waiting on transport&rdquo; is a job list with two owners.

Behind it, the flow canvas draws the whole system as one line and works out the single constraint holding everyone up, from a live model fed by real operational data. Most of that sits in the &pound;1 Flow Edition.

Now what we can&rsquo;t do yet. commvita can tell you why your corridor is full. It can&rsquo;t tell you how many people were cared for in one, or for how long, which is what the new measure asks for. Nothing in the model can mark a place that isn&rsquo;t a proper care space, so a patient on a trolley is either in a bed or nowhere.

Four things would close that:

&bull; a way to mark a location as somewhere that isn&rsquo;t a designated care space
&bull; a clock that starts when a patient is put in one
&bull; the qualifying time held as a setting we can change when the rules change
&bull; the count fed into the returns that already go out from Flow

All four sit on a model that already tracks bed state, occupancy and every movement between locations. None of them are built yet, and I&rsquo;d rather say that now than after somebody has written a business case.

Build it into the model instead of a separate return, though. Corridor hours counted beside the constraint that caused them show whether clearing last month&rsquo;s delayed transfers moved the number. A standalone count only tells you how bad it was.

Six pages, including the scope and the assumptions behind it.

https://commvita.com/explainers/commvita-explainer-corridor-care.html

Screenshot is from the running system on seeded units, build B-592.

#NHS #PatientFlow #UrgentAndEmergencyCare #DigitalHealth

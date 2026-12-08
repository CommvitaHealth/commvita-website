---
post: topical
date: 2026-12-08
edition: Population
module: Single point of access / referral management
routes: /online-consult · /referral-hub · /advice-guidance
status: Screenshot is a genuine platform capture of the online consultation triage queue (/online-consult, Live), build B-592, seeded submissions. Every claim in the post is drawn from the site's own status tables.
needs: Attach shots/spoa-triage-queue.png and put the explainer link in the post. NOTE: this now points at main’s own single-point-of-access explainer, which does not carry the Population Platform edition split or the e-RS endpoint gap that this post states. Both claims come from our own research and stand, but check the linked page says what the post implies before posting.
shot: ../shots/spoa-triage-queue.png
pdf: ../explainers/spoa-and-referral-management.pdf
link: https://commvita.com/explainers/commvita-explainer-single-point-of-access.html  # verify www vs apex before posting
card: ../cards/2026-12-08-spoa-referral-management.png
card_kicker: Single point of access
card_headline: One front door, and the queue behind it
card_sub: What a SPOA has to do, what we have, and the gap that matters most
---

Somebody asked whether commvita could run a single point of access.

The short answer is that most of the machinery is there, and none of it is called SPOA.

This is a triage queue. Submissions arrive with the reason in the person&rsquo;s own words, an urgency, a status and an owner, and there&rsquo;s an assign button on every row. That&rsquo;s a front door, and it runs on real API logic today.

Behind it, the referral hub counts the queue and scores who&rsquo;s closest to breaching, worst first. Advice and guidance lets a GP ask a specialist and get an answer, so the case never joins the queue at all. Allocation goes to a named person on a named team &mdash; and where no team is configured, the response says the request reached nobody. It doesn&rsquo;t drop into a default queue, which is how referrals go missing.

Two things I&rsquo;d want anyone to know before they got excited. The referral engine sits in the Population Platform, so a working single point of access isn&rsquo;t a &pound;1 Flow deployment. And our e-Referral Service connector has no endpoint attached yet, which in England is the gap that matters most.

So I wrote the whole thing down, including the list of what we haven&rsquo;t got.

https://commvita.com/explainers/commvita-explainer-single-point-of-access.html

Screenshot is from the running system on seeded submissions, build B-592.

#NHS #DigitalHealth #ReferralManagement #MentalHealth

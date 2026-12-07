# Changelog

## 2026-12-07 — Run 6 (manual, targeted)

A six-day follow-up to the scheduled 1 December run, not another full sweep. Re-checked only the pages that could plausibly have moved and that matter soonest: the January deadline cluster, plus the three items Run 5 could not verify. 150 dates.

### CHI student volunteer typo is fixed

The SV call previously read "February 1st, **2026** AoE" in its body text against Feb 1 2027 in its table, which this tracker flagged on 2026-11-20. The body now reads 2027, and the Important Dates section states plainly that all times are Anywhere on Earth. Both the date and the time zone are settled, and the entry's time zone field moves from unstated to AoE.

### NeurIPS 2027 has a continent

The Future Meetings page now lists "2027 -- Europe". No city, no dates, no deadlines, and the 2027 conference pages still error out. Recorded as partial news on the existing entry; still not projected, for the reason already on file — this tracker's only single-cycle projection, UIST 2027, came out a week wrong.

### UIST doctoral symposium day added

26 October 2027, alongside the workshops and the day before the main conference. This is the event day, not a deadline; no UIST 2027 doctoral symposium submission deadline exists yet. The UIST deadlines still carry neither a year nor a time zone on the official page.

### Re-checked, unchanged

HAIC 2027 (abstract 21 Jan, submission 28 Jan) is unchanged, the submission portal has still not opened, and the Demo and Doctoral Consortium deadlines are still "to be announced". DIS 2027 and CHIL 2027 are unchanged, and CHIL's submission route is now named as an OpenReview group.

### Still unresolved

- **DIS Pictorials camera-ready** remains contradictory on ACM's own page: 16 Apr 2027 in the Important Dates table, 28 Apr 2027 in the body text. Storing the earlier date.
- **ACM HEALTH and ACM IMWUT** were tried again and dl.acm.org is still behind bot protection. Neither date has been independently re-confirmed since first recording. Both stay confirmed rather than downgraded, since they came from official sources rather than estimates, but the notes now record the failed re-check.

### Housekeeping

The 1 December scheduled run left two helper scripts in a `_to_delete/` folder, because deleting inside the mounted folder is disabled and that is the documented fallback. `_to_delete/` is now in `.gitignore` so it never reaches the repo, and the scheduled task's instructions have been changed to keep scratch outside the mounted folder so it stops happening.

## 2026-12-01 — Run 5 (scheduled, monthly)

All 14 venues re-checked. The tracker now holds 149 dates (was 147): one correction and two new dates this run; everything else reconfirmed unchanged.

### MLHC 2027 — the call for papers starts to take shape

mlhc.org has moved past a bare "Details coming soon." It now publishes two dates for the 2027 cycle:

- **Submission portal opens 16 April 2027** (not a deadline — just when submissions can start)
- **Decision notifications 2 July 2027**

There is still no submission closing deadline and no clinical-abstract deadline; the call for papers itself still reads "More details coming soon." Both new dates are added as separate entries (`manuscript` and `notification`) rather than attached to the existing "Papers: submission" line, since neither is actually the deadline that line is tracking. Conference dates (11-13 Aug 2027, ETH Zurich) are unchanged.

### ACM UbiComp/ISWC 2027 — venue name corrected

The official UbiComp/ISWC 2027 site (ubicomp.org/ubicomp-iswc-2027/) is now live, confirming Oct 3-7, 2027 in Seoul. It names the venue as **Grand Walkerhill Seoul** — the tracker had been carrying "Seoul Dragon City" from a generic SIGCHI events listing, which was wrong. Corrected directly against the official site. The homepage field was also updated to point at the 2027 site now that it exists. Still no call for papers or track deadlines (workshops, posters/demos, SV, travel grants) for the 2027 cycle.

### Everything else: reconfirmed, no changes

ACM CHI 2027, ACM IMWUT, ACM CSCW 2027, ACM UIST 2027, ACM DIS 2027, CHIL 2027, ML4H 2026, ACM Interactive Health, HAIC 2027, ACM ICMI, and NeurIPS were all re-checked against their official pages and every date, status, and open item matches what was already on file — including the DIS camera-ready conflict (16 Apr table vs. 28 Apr body text, still unresolved on ACM's own page) and all of CHI's long-standing unknowns (Late-Breaking Work, Doctoral Consortium, travel grants).

ML4H 2026 is days away (6-7 Dec, Sydney); its full Important Dates table was checked line by line with no further last-minute changes beyond the ones already flagged in past runs.

### Could not verify this run

- **ACM HEALTH** (Special Section on Human-Centered Computing in Healthcare, closes 1 Feb 2027): dl.acm.org remains blocked by bot protection, and the specific PDF call previously cited is now *also* unreachable. Could not independently re-confirm the date this run. Left as confirmed, since it was originally read from an official PDF rather than estimated — not downgraded, per policy.
- **ACM IMWUT** quarterly cycle dates (1 Feb / 1 May / 1 Nov): still resting on the journal's own submission guidance rather than an independently verifiable page. Checked again whether the UbiComp/ISWC 2027 site restates them (as past UbiComp CFPs have for IMWUT); it does not yet carry a call for papers at all. Left as confirmed and unchanged.

## 2026-11-22 — Run 4 (manual): NeurIPS added

Emma asked to add ML4H, NeurIPS, UbiComp/IMWUT and CHIL. Three of the four were already tracked — ML4H (8 dates), UbiComp (9) and IMWUT (6) as separate entries, and CHIL (11) — so only **NeurIPS** was new. It is added with 20 dates, bringing the tracker to 14 venues and 147 dates. A line was appended to `venues.md` so the scheduled run keeps it.

### NeurIPS 2026 — upcoming, and multi-site

**Sydney 6-12 December 2026 is the main venue, with satellite sites in Atlanta and Paris, both 9-13 December.** Accepted authors submitted a site preference form and were assigned a location. Sydney runs Expo 6 Dec, tutorials 7 Dec, main conference 8-10 Dec, workshops and competitions 11-12 Dec. Worth noting the overlap: ML4H 2026 is 6-7 December in Sydney, against NeurIPS's Sydney dates.

Every submission deadline for the 2026 cycle has passed: abstract 4 May, paper 6 May, reviews 22 July, notification 24 September, camera-ready 6 November, all AoE. NeurIPS runs discussion periods rather than a rebuttal deadline. The Evaluations & Datasets track, formerly Datasets & Benchmarks, shares the main track's dates exactly.

Two items are still live: complimentary registrations and final schedules are due **2 December 2026 at 12:00 AEDT**, and the career site accepts applications until **8 December 2026**, closing 12 January 2027.

### One scope limit worth knowing

NeurIPS financial assistance covers **registration and accommodation only**. The page states plainly that no travel support is provided, so despite being filed under the travel-grant category there is no travel award. Applications for 2026 closed 6 October.

### NeurIPS 2027 deliberately not projected

Every 2027 URL on neurips.cc returns a client error, so no dates exist to record. Nothing is estimated. Only one cycle has been verified here, and the single-cycle projection this tracker previously attempted — UIST 2027 — proved a week wrong when the real dates appeared, so the note records early May as a planning hint rather than storing a date that would show up in countdowns as if it were real.

### Conflicts on official pages

Both stored with the earlier date and the conflict in the note, consistent with how the tracker has handled these before.

1. **Tutorials proposal deadline**: the tutorials call says 3 July 2026, the Dates page says 4 July.
2. **Workshop applications opening**: the call says 21 April 2026, the Dates page says 20 April.

### Category note

The NeurIPS career site deadline is filed under `event` because no existing category fits a recruiting deadline. Flagging rather than adding a new category value for a single entry.

## 2026-11-20 — Run 3 (manual, full refresh)

All 13 venues re-checked except ACM HEALTH, whose pages sit behind ACM's bot protection. 24 new date entries; the tracker now holds 127 dates across 13 venues.

### CHI student volunteers: the call exists now

Emma asked specifically. The SV call went up on **2026-11-07**, after the last run found no page, and it lives as a blog post rather than a track page.

- Lottery enrolment opened 12 Nov 2026 and **closes 1 Feb 2027 AoE**; results 8 Feb 2027; orientation 9 May 2027. Applications go through new.chisv.org, not email.
- Caution worth carrying: the page's body text reads "February 1st, **2026** AoE" while its own table says Feb 1 2027. The 2026 is a typo, but the day is worth confirming before relying on it.
- Two related SV dates added: the recommendation form closes 15 Jan 2027, and the SV T-shirt design competition closes 15 Jan 2027 AoE.

### CSCW 2027 — dates and venue, still rolling

From the site Emma supplied. **16-20 October 2027 at the Loews Philadelphia Hotel, Philadelphia PA.** The rolling model is re-confirmed in new wording: "There is no secret deadline!" Papers must be accepted at PACM HCI (CSCW) or TOCHI, and acceptance before the program is set earns an invitation to present; that cutoff is not dated. DC and SV chairs are now named but neither has a page or a date.

### HAIC 2027 — full call published, and it is close

The biggest change for planning. HAIC replaced its vague "Late January 2027" with a complete call:

- **Abstract 21 January 2027**, full submission **28 January 2027** (covers both Papers and the Industry & Practice Track)
- Reviews 25 March, rebuttal 25 March - 1 April, notification 15 April, camera-ready 29 April 2027
- Submission portal opens December 2026; Demos and Doctoral Consortium deadlines are still "to be announced"
- No time zone appears anywhere in the call, so stored instants assume 23:59 AoE

### UIST 2027 — site is live, and the old projection was wrong

**26-29 October 2027 at VIECON, Vienna.** Abstract **31 March**, full paper **7 April**, supplementary materials **9 April**. The projection carried since run 1 (23 and 30 March) was off by about a week and has been replaced. Two gaps on the page: it states neither a year nor a time zone beside the deadlines, so the stored instants assume 2027 and 23:59 AoE.

### Changed date, flagged per policy

**ML4H camera-ready moved 7 November to 13 November 2026.** The earlier value was marked tentative on the official page; the page now gives the later date plainly. Both have passed. Also new: **presenting-author registration closes 24 November 2026**, which is the nearest live deadline in the tracker.

### Resolved from earlier runs

- **DIS 2027 Doctoral Consortium now has dates**: submission 19 Feb 2027, notification 19 Mar, camera-ready 16 Apr. Unlike DIS's other pages this one carries no AoE footnote, so no time zone is stated.
- **MLHC domain confusion is settled.** www.mlforhc.org now 302-redirects to mlhc.org, and mlhc.org serves the genuine conference site. The unrelated organisation's content seen on run 1 is gone. Still no call for papers: "11-13 August 2027, ETH Zurich. Details coming soon."
- **ICMI 2027 is confirmed not announced.** https://icmi.acm.org/2027/ returns a clean HTTP 404, where earlier runs could not reach it at all. Nothing projected, since ICMI 2026's deadlines were repeatedly extended.

### New tracks found

CHI 2027: Digital Experience Competition (submission 4 Dec 2026), a Journals track (14 Jan 2027), and a second Student Mentoring Program strand, "Building a Research Cohort for Students", which has no deadline because places are first come, first served with no application. DIS 2027: Interactivity & Arts (submission 19 Feb 2027 AoE). CHIL 2027: OpenReview accounts due 15 Jan 2027 and reviews released 12 Mar 2027; the conference is **28-30 June 2027 in Chicago**, which is new.

### Two contradictions on official pages

Both are recorded with the safer date stored and the conflict in the note.

1. **CHI registration deadline.** The Papers and Workshops pages say 4 Mar 2027; the Student Mentoring Program Roundtable page says 18 Mar 2027 for the same thing. Keeping 4 March.
2. **DIS Pictorials camera-ready.** The Important Dates table says 16 Apr 2027; the body text on the same page says 28 Apr 2027. Keeping 16 April.

### Still unresolved

- **CHI 2027 has no Doctoral Consortium**, and the two Student Mentoring Program tracks look like this cycle's replacement without anything official saying so. No Late-Breaking Work track either. No CHI travel grant page; the Roundtable page points to the SIGCHI Gary Marsden Travel Fund instead.
- **UbiComp/ISWC 2027** still has only its Seoul dates (3-7 Oct 2027); ubicomp.org serves the 2026 site and no 2027 call exists.
- **IMWUT** cycle dates stand as confirmed from the guidance Emma supplied on 2026-11-01; dl.acm.org remains unreadable.
- **ACM HEALTH was not re-checked** this run and keeps its 2026-11-01 check date, so the dashboard will flag it as stale after 1 December. The 1 Feb 2027 special-section close is unaffected.
- **ML4H 2027** and **IH'27** are not announced.

## 2026-11-01 — Run 2b (manual, same day)

Changes Emma asked for directly, on top of the automated Run 2 earlier the same day.

### Venues added

- **HAIC — Human-AI Interaction Conference 2027** (inaugural), June 27–30 2027, Hopkins Bloomberg Center, Washington DC. Conference dates confirmed. The submission deadline is recorded as `unknown`: the official site says only "Late January 2027" with no day, time or time zone, and the full call is still "coming soon". Nothing was estimated, because an inaugural edition has no prior cycle to project from.
- **ACM ICMI — International Conference on Multimodal Interaction.** ICMI 2026 (Napoli, Oct 5–9 2026) recorded in full across 13 tracks, all now passed. Note the page's own rule: every deadline is 23:59 PDT except the paper submission, which is AoE. Several 2026 deadlines were shown struck through or marked extended. ICMI 2027 is `unknown` and deliberately not projected — the only cycle on record had several extended deadlines, making it a poor basis for estimation, and searches surfaced only predatory aggregator listings reusing the ICMI name, which were disregarded.
- **ACM HEALTH — ACM Transactions on Computing for Healthcare**, tracked for the Special Section on Human-Centered Computing in Healthcare. Emma supplied the official call-for-papers PDF after ACM's bot protection blocked every automated attempt to read dl.acm.org, including through a real browser.

### Correction

An earlier draft of the ACM HEALTH entry inferred from indirect evidence that the special section's call had probably closed. **That was wrong.** The call Emma supplied shows it is open, rolling, with a last new submission date of **1 February 2027**. The inference had been recorded as `unknown` rather than as a date, so no false deadline ever entered the data, but the reasoning is noted here because it was wrong and the same indirect signals may recur. Also recorded from that call: authors of each submission are collectively expected to volunteer to review at least three submissions, and the corresponding author must complete a reviewer form before the guest editors will send the paper out for review. No clock time or time zone appears anywhere in the call; the stored instant assumes 23:59 AoE.

### New field: category

Every tracked date now carries a `category`, saying what sort of opportunity or obligation it is, independent of its confirmed/projected status. All 101 entries are labelled across 15 values: manuscript, rebuttal, notification, camera-ready, poster-demo, workshop-organization, workshop-participation, doctoral-consortium, student-volunteer, travel-grant, reviewing, registration, journal-cycle, panel-meetup, event.

Workshop organizing and workshop participation are deliberately separate. Two judgement calls worth knowing about: CHI 2027's Student Mentoring Program (Dissertation Research Roundtable) is filed under `doctoral-consortium`, since it may be that cycle's replacement for the DC, though nothing official says so; and "Workshops: organizer notification" is filed under `workshop-organization` rather than `notification`, to keep the organizer track together under a filter.

### Dashboard

- The top section is now **Next 30 days**, down from 60.
- Urgency labels (DUE SOON / APPROACHING) moved from beside the title to beside the date they qualify.
- Every upcoming entry now carries a direct source link.
- Category badges appear in both sections, with a Category filter in the venue toolbar. Filtering by category re-ranks each venue by its next deadline *of that category*, and highlights matching rows inside an expanded venue.
- Fixed: a deadline that had passed within the previous 24 hours could still show as due "Today", because the countdown rounded to whole days. Upcoming entries are now filtered on the exact instant. ML4H's Early Career Travel Grant (31 Oct, 23:59 AoE) was the case that exposed it.

### Also in this pass

- The three new venues were appended to `venues.md`, so the scheduled refresh keeps tracking them. That file is otherwise Emma's to edit; this was done at her request.
- The new field was first called `kind` and was renamed to `category` before anything was committed. "Track" was considered and rejected: several values (notification, camera-ready, registration) are stages rather than tracks, so the word would have been wrong for roughly a third of the entries.

### Schedule reconciled

The scheduled refresh runs **monthly on the 1st** (07:00 Europe/Rome). `next_update` is now 2026-12-01 and `update_cadence` reads "monthly, on the 1st", so the date in the page header matches when the task actually fires. The task's own instructions were rewritten to match; they previously described a fortnightly gate on a Monday schedule.

### IMWUT confirmed, and a missing deadline found

Emma supplied IMWUT's own submission guidance, which dl.acm.org had blocked on every previous run. Three things follow.

**The projected schedule was right.** New submissions are accepted three times a year — 1 February, 1 May, 1 November — exactly as projected since run 1. All three are upgraded from `projected` to `confirmed`. The assumed 23:59 AoE cutoff was also correct: the guidance states every IMWUT deadline closes at 23:59 AoE on the date itself, and that deadlines are firm with no extensions granted.

**A deadline was missing entirely: 1 August.** It is open only to papers that received a major-revision decision, and is closed to new submissions. A paper that receives major revisions may resubmit at either of the two deadlines following its original submission — so a 1 February submission can resubmit on 1 May or 1 August. This is now tracked as its own entry under the `rebuttal` category. Nothing in the tracker had carried it before.

**Also recorded:** the submission site (new.precisionconference.com/submissions) opens roughly two weeks before each deadline, and authors of accepted papers are invited to present at UbiComp/ISWC each year.

Source provenance is noted on every entry: the text came from Emma rather than from a page this tracker could read, since ACM's bot protection stops both automated fetches and a real browser.

The SIGCHI UbiComp 2027 page was also checked. It confirms the conference dates already recorded in Run 2 (3-7 Oct 2027, Seoul Dragon City) and carries no IMWUT deadlines, which is expected: the journal sets its own cycles and conference pages restate them only incidentally.

## 2026-11-01 — Run 2

Second run, about five weeks late (the schedule's `next_update` had been 2026-09-28; this run processes all changes since the 2026-09-16 baseline in one pass).

### Changed dates (flagged per policy)

- **ML4H 2026 — "Decisions released" moved from Oct 22, 2026 to Oct 26, 2026** on the official call-for-papers page (ml4h.ahli.cc). Both dates are already in the past as of today, so this has no forward-looking effect, but it's a change to a previously confirmed date and is flagged as required.

### Newly confirmed / resolved

- **CHIL 2027 call for papers is now published.** Submission deadline Feb 3, 2027 — upgraded from `projected` to `confirmed` (the projection made last run matched exactly). Also added: author/reviewer discussion (Mar 26, 2027), meta-review deadline (Apr 2, 2027), notification (Apr 12, 2027). No time zone stated on the page for any of these; `instant_utc` assumes 23:59 AoE as before. Doctoral symposium still has no dates.
- **UbiComp/ISWC 2027 is now announced**: Oct 3–7, 2027, Seoul Dragon City, Seoul, South Korea. No call-for-papers or deadlines yet. Venue-level fields in `deadlines.json` now point at this 2027 cycle instead of the completed 2026 one; IMWUT remains the real submission path for long papers.
- **MLHC open item partially resolved.** `mlhc.org` is reachable again and is the genuine official site (previous runs found it unreachable, or showing unrelated content). It confirms MLHC 2027 will be Aug 11–13, 2027 at ETH Zurich, Switzerland, but says the call for papers is "details coming soon" — so submission deadlines are still `unknown`. Will keep checking each run as instructed.
- **ACM CHI 2027** — two newly published dates: conference registration deadline and video presentation deadline, both Mar 4, 2027. Also found a new **Student Mentoring Program: Dissertation Research Roundtable** track (submission Jan 21, 2027; notification Feb 18, 2027), which may be CHI 2027's replacement for the traditional Doctoral Consortium — not confirmed as such, so DC itself remains recorded as `unknown`.

### Could not verify this run

- **MLHC papers / clinical abstracts submission deadlines** — site is up but CFP isn't published yet. Per the task's standing instruction, will try again next run.
- **ACM CHI 2027 Doctoral Consortium, Student Volunteers, and Travel Grants** — no pages found for any of the three (the DC URL now 404s). SV and travel grant pages have never existed for this cycle.
- **IMWUT November 2026 cycle deadline** — dl.acm.org/journal/imwut still returns a client error on every attempt, so the Nov 1, 2026 date remains `projected`, not `confirmed`, and its time zone is still unstated. Note: today is Nov 1, 2026 — if this is in fact the live deadline, Emma should verify the exact cutoff directly in the submission system rather than relying on the assumed AoE time here.
- **ML4H Early Career Travel Grant** (previously Oct 31, 2026) — no longer findable on the current call-for-papers page, which now mentions an "Author, Reviewer and Career Mentorship Program" instead with no date given. Left the old date in place since it's already past and there's no live risk either way; flagging the discrepancy for the record.
- **ACM DIS 2027 Doctoral Consortium** — still no dates; the page now at least gives a contact address (dc@dis2027.acm.org) and a 16-participant cap.

### Unchanged, re-verified

ACM CHI papers/workshops core dates, ACM DIS papers & pictorials dates, ACM CSCW rolling-submission status and 2026 DC, ACM UIST 2026 (all passed) and projected UIST 2027 dates, ML4H camera-ready (still "tentative"), ACM Interactive Health (IH'27 still not announced) — all re-checked against their official pages with no changes found.


## 2026-09-16 — Run 1 (first run)

First run. `deadlines.json`, `dashboard.html` and this changelog created from scratch against the ten venues in `venues.md`.

### Venue name resolved

- **ACM Interactive Health** — confirmed as a real venue at the URL you supplied, `https://ih.acm.org/`. Official title: ACM Interactive Health Conference (IH). The 2026 edition was the inaugural one, held July 5–8, 2026 in Porto, Portugal. The `NAME UNVERIFIED` note in `venues.md` can be considered resolved, though `venues.md` is yours to edit.

### New dates recorded — confirmed

**ACM CHI (CHI 2027, Pittsburgh, May 10–14 2027)** — full cycle confirmed from chi2027.acm.org:
papers Sep 10 2026 (passed), reviews Nov 5, resubmission Dec 3, final notification Dec 17 2026, camera-ready chain Jan 7 / Jan 14 / Feb 18 2027. Workshops juror application Sep 28 2026, workshop proposals Oct 1 2026. Posters, Interactive Demos and SRC all Jan 21 2027. Panels Nov 19 2026. Meet-Ups Oct 1 2026. All AoE.

**ACM DIS (DIS 2027, Stockholm, Jun 28 – Jul 2 2027)** — abstract Jan 11 2027, papers and pictorials Jan 18 2027, notification Mar 19 2027, workshop proposals Feb 1 2027. All AoE.

**ML4H 2026 (Sydney, Dec 6–7 2026)** — papers Sep 10 2026 (passed), author response closes Oct 12, decisions Oct 22, early-career travel grant Oct 31, camera-ready Nov 7 2026 (tentative). All AoE.

**ACM UIST (UIST 2026, Detroit, Nov 2–5 2026)** — full 2026 cycle recorded; every submission deadline has passed. Conference is upcoming.

**ACM UbiComp (UbiComp/ISWC 2026, Shanghai, Oct 11–15 2026)** — ISWC Notes & Briefs May 24 2026 and Doctoral Colloquium Jun 19 2026, both passed and both already extended from their original dates. Registration regular rate ends Oct 1 2026.

**ACM CSCW (CSCW 2026, Salt Lake City, Oct 10–14 2026)** — Doctoral Consortium May 15 2026, passed.

**CHIL 2026 (Seattle, Jun 28–30 2026)** — full 2026 cycle recorded, all passed.

### Structural changes worth your attention

1. **CSCW has moved to rolling submission.** The official page at `cscw.acm.org/rolling.html` states plainly that there are no submission deadlines for any year's conference from CSCW 2027 onward. Papers go through PACM HCI (CSCW) or TOCHI, and on acceptance authors are emailed to request a presentation slot at whichever conference the timing allows. This answers the "verify current submission cycle" note in `venues.md`: there is no cycle to track anymore for the papers track. Workshops, DC and SV for CSCW 2027 presumably still have deadlines, but no CSCW 2027 site exists yet.

2. **CHI 2027 appears to have no Late-Breaking Work track.** The author-tracks page lists Papers, Posters, Interactive Demos, Panels, Workshops, Meet-Ups and Student Research Competition, and nothing else. Posters (Jan 21 2027) may be the replacement for LBW, but nothing on the site says so, so LBW is recorded as `unknown` rather than mapped onto Posters. Worth watching.

3. **CHI 2027 replaced the rebuttal with a revise-and-resubmit window.** Reviews land Nov 5 2026 and the resubmission is due Dec 3 2026, a four-week revision period rather than a short rebuttal.

4. **IMWUT may have dropped from four cycles to three.** The official ISWC 2026 call for papers states IMWUT now has three deadlines a year: 1 February, 1 May, 1 November. This conflicts with the older quarterly schedule. See "could not verify" below.

5. **ISWC long papers now route through IMWUT.** ISWC's own track is Notes & Briefs only; anything longer goes to the IMWUT journal system. That makes the IMWUT cycle the real submission path for UbiComp work.

### Could not verify

- **MLHC — nothing recorded at all.** Every official domain I tried was unreachable. `mlforhc.org` and `mlhc.org/2026-conference` both failed on robots.txt, and `mlhc.org` itself returned content from an unrelated Milwaukee community organization, which suggests the domain is not what it appears to be. Aggregator listings exist but I will not use them as a source. MLHC is recorded as `unknown` with no dates. This one needs a manual look in a browser.
- **IMWUT cycle dates — recorded as projected, not confirmed.** The journal's own page at `dl.acm.org/journal/imwut` returned HTTP 403 on every attempt. The 1 Feb / 1 May / 1 Nov schedule comes from the official ISWC 2026 CFP describing the journal, not from the journal itself, and no clock time or time zone is stated anywhere I could reach. Treat Nov 1 2026 as indicative.
- **CHI 2027 Doctoral Consortium, Student Volunteers, travel grants** — no pages exist on the CHI 2027 site yet.
- **DIS 2027 Doctoral Consortium** — page exists and confirms the DC runs in person at KTH, but carries no dates.
- **UbiComp/ISWC 2026 workshops, posters/demos, student volunteers, travel grants** — track pages exist but the specific deadlines were not retrievable. The 2026 cycle has closed regardless.
- **UbiComp/ISWC 2027, CSCW 2027, UIST 2027, CHIL 2027, IH 2027** — no sites or calls announced yet.
- **Time zones for CHIL 2026 and IH 2026** — neither site stated a time zone. Stored instants assume 23:59 AoE and are flagged in the JSON notes.

### Projected dates added

- **UIST 2027** papers: abstract Mar 23 2027, full Mar 30 2027. Projected from the UIST 2026 pattern of an abstract on the last Tuesday of March with the paper a week later.
- **CHIL 2027** papers: Feb 3 2027. Projected from CHIL 2026's first-Wednesday-of-February deadline.
- **IMWUT** Feb 1 and May 1 2027 cycles, on the same unverified basis as the Nov 1 2026 cycle.
- **IH 2027** — deliberately not projected. 2026 was the inaugural edition, so there is no multi-year pattern to estimate from.

### Extensions flagged

Two UbiComp/ISWC 2026 deadlines were already extended before this run and are stored at their extended values, with the original date noted: ISWC Notes & Briefs moved May 17 → May 24 2026, and the Doctoral Colloquium moved Jun 15 → Jun 19 2026 (with notification and camera-ready shifting to Jul 15 and Jul 22).

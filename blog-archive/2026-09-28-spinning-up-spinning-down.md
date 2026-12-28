---
title: "Spinning Up, Spinning Down"
subtitle: "Why K12 IT keeps relearning the same lessons, and what it takes to break the loop"
date: 2026-09-28
author: Andy Lombardo
source: https://www.edtechirl.com/p/spinning-up-spinning-down
---

# Spinning Up, Spinning Down

*Why K12 IT keeps relearning the same lessons, and what it takes to break the loop*

[![AaDokKQ8h8fyiVLdW8eNgA-AaDokKQ86ZM3qid3a6F2YQ.jpg](images/8ea58af3-0d1d-4df9-8ffc-3695d285ab81_1776x896.jpeg "AaDokKQ8h8fyiVLdW8eNgA-AaDokKQ86ZM3qid3a6F2YQ.jpg")](images/8ea58af3-0d1d-4df9-8ffc-3695d285ab81_1776x896.jpeg)

*By Andy Lombardo and James Saniger. Andy is the CTO and James is the network admin at a K12 school district. Together they co-founded K12 Level Up LLC and [SupportStudioK12.com](https://www.supportstudiok12.com)*

A ticket comes in on a Tuesday morning. The bus routing software won’t sync with the SIS. Or the cafeteria point-of-sale barcode scanner stops working. Or a vendor you’ve never heard of needs an SSO integration configured by Friday, because someone signed a contract in June and nobody told IT.

You look around the office. Nobody on the team has ever touched it. There’s no documentation. The person who set it up left two years ago, and their notes, if they ever existed, are somewhere in a OneDrive that got deleted 30 days after their last day.

So you do what K12 IT always does. You figure it out.

If you work in a school district, you’ve lived this a hundred times. If you don’t, stick with us, because this pattern explains a lot about why school IT departments always seem to be underwater, even when the people in them are really good at their jobs.

## Everybody is a generalist

In a corporate IT shop of any real size, there’s usually a person for things. A network team. An identity team. Someone who owns the ERP. Someone who owns endpoint management. When a weird problem comes in, it gets routed to the person who already knows the system.

K12 doesn’t work like that. Most districts run lean, and we mean *lean*. When Andy started as CTO in 2017, the whole department was him and one technician.

We’ve grown a lot since then. Today we’re 8 full-time and 8 part-time staff supporting about 6,700 users and 10,000 endpoints. Even counting every part-timer (and the CTO) as a whole person, that’s roughly 420 users and 625 devices each. Take out the leadership and specialist roles (CTO, network admin, sysadmin, and software manager), and each front-line tech is covering around 560 users.

For comparison, the benchmark [usually cited](https://www.solarwinds.com/blog/whats-the-average-service-desk-to-employee-ratio) for corporate service desks, from Gartner research, is about 70 users per tech. Students don’t generate as many tickets as staff do (student help desk walk-ins make up 14% of our district’s tickets so far this school year), so it isn’t a perfect apples-to-apples comparison. But it isn’t close, either.

And that portfolio isn’t just “IT stuff.” It’s the SIS, the LMS, and the assessment platforms, sure. But it’s also transportation, nutrition, HVAC monitoring, HR and payroll, special education case management, library circulation, door access, cameras, bell schedules, the stadium scoreboard, and whatever app a principal found at a conference last spring. Andy wrote about this in more depth last year in *[There is No “Just” in Technology](https://www.edtechirl.com/p/just-technology)*.

Nobody can be an expert in all of that. So nobody is. Everyone on the team is a generalist, and the job becomes less about *knowing* things and more about *learning things fast*.

## Expertise on demand

On our team, we call this **spinning up expertise on demand.** If you’ve ever worked with cloud infrastructure, the metaphor probably clicks right away. When demand hits, you spin up a server, it does the work, and when the work is done, you spin it back down so you’re not paying for idle capacity.

That’s exactly what a K12 tech does with knowledge. We aren’t just learning something new. We’re **provisioning knowledge**: standing up just enough expertise, just in time, to handle the workload in front of us.

**Spin up.** The ticket lands. You read the vendor docs (if they exist). You talk to your generative AI model of choice. You search the vendor’s community forum and find a thread from 2019 with the exact error and no replies. You open a support case and wait. You poke at the admin console. You call a friend in the next district over who you *think* uses the same product. Somewhere in there, you become the district’s temporary expert on a system you’d never heard of before that morning.

**Solve.** You find the setting, fix the sync, reconfigure the integration, and close the ticket.

**Spin down.** And then, immediately, you move on. There are 40 other tickets in your queue. There’s a Chromebook cart that won’t charge, a dead interactive board in room 214, and an email from the superintendent’s office with “URGENT” in the subject line. The expertise you just built gets set down, and it starts to fade almost right away.

Honestly, the spin-up part is something K12 IT people are incredibly good at. As James puts it, we’re professionals at winging it. It’s a real skill, and it’s one of the things we’re proudest of in the people we work with. The problem isn’t the spin-up. It’s what we *don’t* do on the way down.

## The loop

Here’s the hypothesis we want to put out there: **the biggest drain on a lean K12 IT team isn’t the number of problems. It’s solving the same problems from scratch, over and over.**

When you spin down without capturing what you learned, the knowledge lives in exactly one place: the head of the person who solved it. In infrastructure terms, it’s like provisioning a server by hand, never saving the config, and tearing it down when you’re done. The next time you need it, you’re building from scratch again. That works fine until one of three things happens.

- **Time passes.** The problem comes back a year later. The school year is cyclical, so plenty of problems only surface during back-to-school season, during state testing, or whenever the RADIUS server’s TLS cert expires. The person who fixed it last time vaguely remembers it was “something in the admin settings,” which is roughly as useful as no memory at all.
- **Someone else gets the ticket.** Their teammate solved it last year, but they don’t know that, so they start from zero.
- **Someone leaves.** Turnover in K12 IT is real. When a tech takes a better-paying job in the private sector (and who could blame them), every spin-up they ever did walks out the door with them.

When any of those happen, the next person spins up from scratch. They burn the same hours, hit the same dead ends, wait on the same vendor support queue, and eventually land on the same fix. Then they spin down, and the cycle resets.

That’s the loop. Every hour spent re-solving an old problem is an hour not spent on the backlog, which keeps the backlog big, which keeps everyone too busy to write anything down, which guarantees the next person re-solves the problem too. It’s self-perpetuating. The team isn’t overwhelmed because it’s bad at its job. It’s overwhelmed partly *because* it keeps paying the same learning tax again and again.

## “Just document it” isn’t a plan

[![](images/260a7191-cc50-4621-8a68-ef959487a1e7_1308x1330.png)](images/260a7191-cc50-4621-8a68-ef959487a1e7_1308x1330.png)

The obvious answer is “well, just write it down.” And yes. Every IT leader has said that in a staff meeting. Andy has a sign over his desk that says “But did you document it?” New-to-the-job Andy said it with a lot of confidence and a brand-new documentation template that nobody ever opened.

The issue isn’t that techs don’t care about documentation. It’s that documentation, the way most teams do it, is a **separate task in a separate tool at the worst possible time.**

- **It’s separate.** The ticket is in the help desk. The docs live in SharePoint, a Google Drive folder, a wiki, or a OneNote notebook somebody started in 2017. Writing it up means switching tools and rebuilding context you already had.
- **It’s after the fact.** By the time the ticket is closed, the adrenaline is gone and the next fire is already burning. “I’ll write it up later” is where knowledge goes to die.
- **It’s a blank page.** Turning a messy trail of ticket notes, vendor emails, and trial-and-error into a clean how-to article takes real effort. That effort competes directly with the queue, and the queue always wins.

So the lesson we’ve landed on is this: if capturing knowledge depends on someone finding extra time, it won’t happen. Lean teams don’t have extra time. It has to happen *inside* the work that’s already happening, with as little friction as possible.

Which brings us to the part where we talk about the thing we built.

## Capturing knowledge where the work happens

When we were designing [SupportStudioK12](https://www.supportstudiok12.com), this loop was one of the problems we were most determined to solve. Not by adding another documentation tool, but by making the work you’re already doing the raw material for documentation.

The idea is simple: the ticket already *is* the knowledge. The troubleshooting notes, the vendor replies, and the fix that finally worked are all sitting right there. The trick is getting that out of a closed ticket and in front of the next person who needs it, without asking anyone to find time they don’t have.

Here’s how SupportStudio handles it:

- **The knowledge base drafts itself from your tickets.** Every week, Lumen, the built-in assistant, looks at what came in. When the same problem shows up three or more times and there’s no article for it yet, it drafts one from how your techs actually resolved it. Those drafts wait in a suggestions queue. Nobody starts from a blank page, and nothing gets published until a person on your team has reviewed and edited it. For a new district, it does the same with imported ticket history, so you don’t start with an empty library either.

  [![](images/d7998d55-e510-4d00-8d7d-4f4bc2a7682d_2486x858.png)](images/d7998d55-e510-4d00-8d7d-4f4bc2a7682d_2486x858.png)

- **Past fixes show up on new tickets.** When a tech asks for a suggested reply, the draft is built from similar tickets your district has already resolved. The fix from last spring surfaces on this spring’s ticket, even if the person who found it is long gone.

  [![](images/89700a92-3d5d-455f-86d3-ea20b6b2c22a_1938x1044.png)](images/89700a92-3d5d-455f-86d3-ea20b6b2c22a_1938x1044.png)

- **The procedure finds the tech.** For the stuff you do over and over, like camera outages, AP failures, or Chromebook enrollment, your team can write a runbook and attach it to a category. Any ticket in that category offers it by name, so a tech who didn’t know it existed still finds it. Work through the steps, and a summary of what was done gets posted to the ticket automatically.

  [![](images/82ff1146-f174-4558-8c97-43f66729c53e_1942x1360.png)](images/82ff1146-f174-4558-8c97-43f66729c53e_1942x1360.png)

- **Docs live next to the queue, and stay yours.** The knowledge base (for school staff) and Tech Docs (for your team’s internal notes) sit in the same tool as the tickets. No switching apps to write something up. Tech Docs can also be synced to and stored in your district’s own SharePoint or Google shared drive, so the knowledge belongs to the district, not to a vendor. We want to say that again, just to make sure it’s clear: if a customer decides to leave [SupportStudioK12](https://www.supportstudiok12.com) and has configured SharePoint or Google Drive, their docs are already synced to their own file storage, so their knowledge stays completely portable.

  [![](images/490d3855-f6f4-428d-a6f7-24564e7837bd_2924x1406.png)](images/490d3855-f6f4-428d-a6f7-24564e7837bd_2924x1406.png)

- **Ask it like you’d ask a coworker.** Every tool has a built-in AI assistant now. SupportStudio’s is named Lumen, and it can search ticket history, docs, and the knowledge base to answer questions in plain language. “How do we reset the front office copier?” gets answered from the article your team already wrote. That’s the “call a friend in the next district over” step, except the friend is your own team’s past work.

  [![](images/5f75266e-7402-460c-b21b-de2c0547af6d_796x1070.png)](images/5f75266e-7402-460c-b21b-de2c0547af6d_796x1070.png)

- **Stale docs get flagged, not ignored.** When a tech hits an outdated article, they flag it with a quick note and keep working. It goes into a revision queue so someone can fix it later.

  [![](images/808dc8f3-730d-4a62-aff3-f84da2c45c3f_1506x450.png)](images/808dc8f3-730d-4a62-aff3-f84da2c45c3f_1506x450.png)

A quick note on the AI piece, because we know how people feel about it right now. It’s off until a district admin turns it on, and each feature has its own switch. You can see what gets sent and why, and your data is never used to train AI models. It’s there to take the blank-page problem off your plate (like in the image below), not to write your documentation unsupervised.

[![](images/5061006b-70bb-4ebc-86cb-90ed66366414_2196x284.png)](images/5061006b-70bb-4ebc-86cb-90ed66366414_2196x284.png)

A human reviews and publishes every article, because the people who know the district are the ones who should decide what’s accurate. The goal is to make capturing knowledge a byproduct of the work instead of a separate chore. If a tech writes down what the cause was and what fixed it, that’s enough. The system handles the write-up on the way down. That’s the only way we’ve seen documentation actually happen on a lean team.

## Breaking the loop

K12 IT is always going to run lean, and we’re always going to get tickets for things nobody has seen before. Spinning up expertise on demand is part of the job, and it’s a skill worth being proud of.

But every spin-up is an investment. If we let it evaporate the moment the ticket closes, we’re choosing to pay for it again later. Capture it on the way down, and the next spin-up gets shorter. Do that enough times, and the loop starts to run the other direction.

Whatever tool you use, the principle is the same: make documentation a byproduct of closing the ticket, not a chore for someday. If you want to see how we do it in SupportStudioK12, start a free trial at [supportstudiok12.com](https://www.supportstudiok12.com) and we’ll walk you through it ourselves.

---
title: "Hints about the future of CMMC from Kirsten Davies' confirmation hearing"
date: 2026-12-11
author: Andy Lombardo
source: https://www.edtechirl.com/p/hints-about-the-future-of-cmmc-from
---

# Hints about the future of CMMC from Kirsten Davies' confirmation hearing

[![generated-image.png](images/a476750b-8610-4e7d-ba17-bfe9db370fdc_1672x941.png "generated-image.png")](images/a476750b-8610-4e7d-ba17-bfe9db370fdc_1672x941.png)

Kirsten Davies went before the Senate Homeland Security and Governmental Affairs Committee as the nominee for National Cyber Director. Most of the coverage will be about the sharp exchanges over the 2020 election and her past social media posts. For anyone who handles Controlled Unclassified Information (CUI), though, the useful part came in two shorter exchanges about the Cybersecurity Maturity Model Certification (CMMC) program.

Those exchanges matter because Davies is the person who paused CMMC. As Department of Defense CIO, she signed the July 2026 memo that suspended Phase 2. Her answers under oath are the clearest public statement we have of where she thinks the program should go, and she said them in front of senators who could help or hinder that direction.

## Where CMMC stands right now

A quick recap of the past five months:

- **July 13, 2026:** DoW suspended CMMC Phase 2. That was the phase that would have made a third-party (C3PAO) Level 2 assessment a condition of contract award starting November 10, 2026. Phases 3 and 4 were put on hold too, and a CMMC Reform Task Force was given 60 days to review the program.
- **August 2026:** An industry request for information (RFI) drew roughly 1,100 responses. At the DIBX conference, Davies spent much of her time on operational technology (OT) threats, which CMMC scopes in today but only lightly assesses.
- **September 2026:** A class deviation told contracting officers to remove third-party CMMC assessment requirements from solicitations and contracts. The task force report went to Davies around September 11 and has not been released.
- **October 2026:** Federal News Network reported on a task force summary. It described options including restarting Phase 2 for a narrower group of contractors within about 90 days, and finishing the move to NIST SP 800-171 Revision 3.
- **December 9, 2026:** Cybersec Investments, a Florida-based C3PAO, [sued DoD](https://federalnewsnetwork.com/defense-news/2026/12/cyber-assessment-firm-sues-dod-over-cmmc-pause/) in the U.S. District Court for the Eastern District of Virginia. The suit claims the Phase 2 suspension violated the Administrative Procedure Act because it skipped notice-and-comment and was arbitrary and capricious. The firm wants the court to block the suspension so assessments resume, and is not seeking damages. DoD declined to comment.

Throughout, DoW and outside counsel have stressed one thing: **the pause covers verification, not obligations.** DFARS 252.204-7012 and NIST SP 800-171 Rev. 2 still apply, and contractors are still expected to self-attest.

## Hint 1: Assessment moves after contract award

The clearest signal was about *timing*. Davies said again and again that CMMC was designed as a requirement to clear *before* a company could even do business with the department. She wants it applied *after* a contract is awarded.

The presiding chairman pushed this further, and agreed with her. He described CMMC as a $100,000-plus cost just to be eligible to bid. He argued there’s a big difference between companies hoping to win a contract and companies that already hold one. Davies’ answer: requirements should apply “after a company has already been awarded a contract so that they can then be required to fulfill them.”

**Read:** Expect a model where you can win work first and prove compliance afterward, probably with a deadline. That fits the task force’s reported idea of restarting Phase 2 for a narrower group.

## Hint 2: Continuous monitoring instead of a point-in-time audit

Davies used almost the same phrasing in both exchanges. CMMC, she said, should be a dynamic cybersecurity posture rather than a “point in time check the box exercise.” She talked about “dynamic threat monitoring of active attacks” against contractors once they’re doing business with the department.

**Read:** A future CMMC may care less about a triennial assessment snapshot and more about ongoing evidence: telemetry, monitoring, incident reporting. Organizations that already run a SOC or managed detection service may find that this counts for more than it does today.

## Hint 3: Requirements written for OT, not just OT near CUI

Davies told the committee CMMC “had no operational technology in it” and was largely duplicative of existing federal data-handling rules. The first claim overstates things. CMMC’s [scoping rule](https://www.ecfr.gov/current/title-32/subtitle-A/chapter-I/subchapter-G/part-170/subpart-D/section-170.19) already brings OT in as a “Specialized Asset,” alongside IoT and IIoT devices, government-furnished equipment and test equipment. At Level 2, those assets go in the asset inventory, SSP, and network diagram and are managed with risk-based policies. An assessor generally reviews that documentation rather than testing the assets against 800-171 controls. Level 3 is stricter.

Her real complaint seems to be about purpose. CMMC pulls OT in because it touches CUI, and the goal is keeping CUI confidential. It isn’t designed to keep a production line running or its output intact. Davies pointed out that much of the defense industrial base builds missiles, planes and ships, and said protecting the factory floor is different from protecting information. She wants requirements to “expand beyond existing federal regulation for federal data handling” into OT and manufacturing.

**Read:** This lines up with her OT focus at DIBX. Reform may not just lighten CMMC; it may add requirements aimed at OT availability and integrity. For assets like CNC machines, wind tunnels and lab control systems, that could mean real controls where today there’s documentation and risk management.

## Hint 4: “Not reducing standards”

Davies was careful to say that “we don’t want to reduce standards of cyber security for companies that do business with the government, but we want to make them meaningful.” That matches her July line that DoW was cutting red tape, not cybersecurity.

**Read:** Nothing she said suggests NIST SP 800-171 is going away as the baseline control set. What looks likely to change is *how* and *when* compliance gets checked, not the controls behind it.

## Hint 5: There’s political pushback, but it may not stop reform

Ranking Member Gary Peters described the pause as unilateral. He argued it made it easier for Russia and China to steal sensitive defense information, and asked her to commit to well-researched decisions with agency input in future. Davies disputed his description and didn’t make that commitment directly. The chairman, meanwhile, openly backed her direction. He said CMMC had kept new contractors out at a time when DoD needs more of them.

**Read:** Expect continued oversight questions, especially from Democrats. But the cost and barrier-to-entry argument has support from the chair, so reform is likely to keep moving, especially if Davies moves into a White House coordinating role.

## What wasn’t said

Some topics compliance teams are watching never came up:

- **NIST SP 800-172** and **CMMC Level 3** weren’t mentioned.
- **NIST SP 800-171 Rev. 3** wasn’t mentioned, even though the task force reportedly recommended finishing that transition.
- No DFARS clauses were named.
- Nothing about the future of C3PAOs, POA&M rules, FedRAMP equivalency for cloud services, or CUI marking. CUI marking was reportedly one of the biggest cost drivers raised in RFI responses.

The gaps make sense: this was a hearing for a different job. But it means the hearing gives no hint about the higher tiers of the program.

## Related signals worth watching

- **Threat information sharing:** Davies twice asked Congress to renew the Cybersecurity Information Sharing Act of 2015, mainly for its liability protections for companies that share threat information. If CMMC moves toward continuous monitoring, two-way sharing becomes more important.
- **Post-quantum cryptography:** The Office of the National Cyber Director (ONCD) estimated in 2024 that the migration would cost about $7.1 billion. Davies said she thinks the real cost is higher, based on DoD’s encryption inventory work. Cryptography requirements in 800-171 and 800-172 will eventually have to reflect that.
- **Coordination role:** As National Cyber Director, Davies would coordinate across government instead of running a DoD program. CMMC decisions would formally sit with her successor as CIO, but her views have clearly shaped the reform effort.

## What this means for universities and research institutions

For research security teams handling CUI under DoD awards:

1. **Don’t stop your 800-171 work.** DFARS 7012 obligations, SPRS scores and self-attestation are all still in effect, and False Claims Act risk hasn’t gone away.
2. **Plan for post-award verification.** If assessments move after award, the risk shifts from losing a bid to having to prove compliance by a deadline on a live project. Enclaves that are ready to scale quickly will matter.
3. **Invest in monitoring and evidence.** Continuous logging, detection and incident response are likely to count for more in a reformed program than paperwork alone.
4. **Inventory OT and lab control systems.** Equipment like CNC machines and lab control systems are usually scoped as Specialized Assets today: documented, not fully assessed. If reform adds OT-specific requirements, those assets could face stricter controls. Make sure your inventory and SSP treatment of them is current.
5. **Keep an eye on Rev. 3.** The hearing didn’t mention it, but the task force reportedly did.

## Bottom line

Davies didn’t announce anything new. But she described a CMMC that applies after award, relies on continuous monitoring instead of a point-in-time audit, adds additional requirements for OT and manufacturing, and keeps the underlying standards. The committee chair agreed with her. Whatever comes out of the task force process is likely to follow that outline.

## Sources

- [Senate HSGAC nomination hearing, Kirsten Davies for National Cyber Director (CMMC discussion at roughly 14:51–16:37 and 30:04–33:17)](https://www.youtube.com/watch?v=KwhtujEwkH4)
- [DefenseScoop: DOD halts cybersecurity requirements for CMMC Phase 2](https://defensescoop.com/2026/07/13/dod-halts-cmmc-cybersecurity-requirements-phase-2/)
- [Federal News Network: Pentagon suspends CMMC phase two requirements, launches review](https://federalnewsnetwork.com/cybersecurity/2026/07/pentagon-suspends-cmmc-phase-two-requirements-launches-review-of-program/)
- [SC Media: CMMC Phase 2 suspended](https://www.scworld.com/perspective/cmmc-phase-2-suspended-what-defense-contractors-need-to-know)
- [Secureframe: CMMC News 2026](https://secureframe.com/hub/cmmc/news-updates-2026)
- [BPM: CMMC Phase II Is on Pause](https://www.bpm.com/insights/cmmc-phase-ii-pause/)
- [Inside Government Contracts: CMMC Reform Task Force updates, September 2026](https://www.insidegovernmentcontracts.com/2026/09/cmmc-reform-task-force-updates-september-2026/)
- [Federal News Network: RFI offers path forward for DoD with CMMC](https://federalnewsnetwork.com/defense-main/2026/10/rfi-offers-path-forward-for-dod-with-cmmc/)
- [Haynes Boone / Law360: DOD’s cyber certification pause may heighten FCA risks](https://www.haynesboone.com/getcontentasset/0b62de55-5718-46f9-aa67-2c9b9b7ab0ff/141d77fc-2e06-49eb-b14c-2ff58f5ce730/law360-dod-s-cyber-certification-pause-may-heighten-fca-risks.pdf)
- [EDUCAUSE Responds to CMMC Program Review](https://er.educause.edu/articles/2026/9/educause-responds-to-cmmc-program-review)

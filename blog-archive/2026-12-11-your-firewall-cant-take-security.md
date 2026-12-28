---
title: "Your Firewall Can’t Take Security Awareness Training"
subtitle: "Have exploits passed phishing as the main way in for attackers?"
date: 2026-12-11
author: Andy Lombardo
source: https://www.edtechirl.com/p/your-firewall-cant-take-security
---

# Your Firewall Can’t Take Security Awareness Training

*Have exploits passed phishing as the main way in for attackers?*

[![](images/f0d883d0-c392-406f-8ca8-dc3ab1dc2c46_1672x941.png)](images/f0d883d0-c392-406f-8ca8-dc3ab1dc2c46_1672x941.png)

For about fifteen years, the answer to “how do attackers get in?” has been the same, and I’ve said it from a lot of stages: it’s the people. Somebody clicks the link, somebody types their password into a fake Microsoft page, somebody approves the MFA push at 2 a.m. because their phone wouldn’t stop buzzing. We built whole programs around that answer. Phishing simulations. Annual training. Gamified learning.

Then this week happened.

On the December Patch Tuesday (December 8), Microsoft shipped a fix for CVE-2026-142748, a flaw in classic ASP.NET on IIS that researchers nicknamed NemesIIS. Microsoft’s advisory said nobody had been seen exploiting it yet ([Cisco Talos](https://blog.talosintelligence.com/cve-2026-142748-nemesiis-exploitation/)). Palo Alto’s Unit 42 saw exploitation attempts within hours, and public proof-of-concept code was already out ([Unit 42](https://origin-unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/)). By Wednesday, CISA had added it to the Known Exploited Vulnerabilities catalog, and Huntress was reporting exploitation across hundreds of IIS servers in its telemetry ([Censys](https://censys.com/advisory/cve-2026-142748)).

Here’s what the attack needed from a human: nothing. One unauthenticated web request against a default IIS install with ASP.NET turned on ([CISA](https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching)). No email, no fake login page, no 2 a.m. MFA prompt. Attackers ran whoami, went looking for machine keys and connection strings, and dropped web shells. Just a server doing exactly what it was told, by the wrong person.

So here’s a question I’ve been chewing on: is the “it’s the people” answer going stale?

## The numbers flipped

This year, two of the most-cited breach datasets in our industry landed on the same conclusion.

The [2026 Verizon Data Breach Investigations Report](https://www.verizon.com/about/news/breach-industry-wide-dbir-finds) found that exploitation of vulnerabilities was the entry point for 31% of breaches, which Verizon says is the first time in the report’s 19-year history that it passed stolen credentials as the top way in. That’s up from 20% the year before, while credential abuse fell to 13% and phishing held at 16% ([SC Media](https://www.scworld.com/news/verizon-dbir-2026-vulnerability-exploits-top-initial-access-as-patching-coverage-falls)). That’s more than 22,000 confirmed breaches, not a vendor survey of 300 people.

Mandiant’s [M-Trends 2026](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026), built from its 2025 incident response work, put exploits at 32% of intrusions, the top initial infection vector for the sixth year in a row. Good old email phishing? It dropped to 6% of Mandiant’s cases, down from 14% the year before ([Wursta’s M-Trends summary](https://wursta.com/ebooks/2026-public-sector-trends-m-trends-and-beyond/)).

And for those of us in education, it’s not better. Verizon’s [public sector snapshot](https://www.verizon.com/business/resources/reports/2026-dbir-public-sector-snapshot.pdf) shows exploitation at 34% of Educational Services breaches, ahead of phishing at 22% and credential abuse at 8%. Within hacking-related education breaches, exploitation showed up 77% of the time.

So, tipping point? On initial access, in the forensic data, yes. The robots have passed the humans.

But I don’t think that’s the whole story, and I don’t think it’s the story we should be telling our superintendents and CTOs.

## Are Zero-Days the Problem?

When people hear “technical flaws are winning,” they picture zero-days: nation-state hackers burning a secret exploit nobody’s ever seen. Those are real, and they’re growing. Google’s Threat Intelligence Group tracked [90 zero-days exploited in the wild in 2025](https://cloud.google.com/blog/topics/threat-intelligence/2025-zero-day-review), and a record 48% of them hit enterprise technology. About half of those enterprise bugs were in security and networking products. Yes, the stuff we buy to protect us.

But 90 is not the number that keeps me up at night. This one is: VulnCheck counted [884 vulnerabilities with first-time exploitation evidence in 2025](https://www.vulncheck.com/blog/state-of-exploitation-2026). Most of those were not zero-days. They were known, published, often patched flaws that attackers got to before we did.

And we are getting there slower. Verizon looked at CISA’s Known Exploited Vulnerabilities list across more than 13,000 organizations and found only 26% of those flaws were fully remediated, down from 38% the year before, with the median time to full remediation stretching from 32 to 43 days ([Orizon’s DBIR breakdown](https://orizon.one/blog/verizon-dbir-2026)). Meanwhile, Mandiant found the median handoff from the group that breaks in to the group that monetizes the access dropped to 22 seconds ([SecurityWeek](https://www.securityweek.com/m-trends-2026-initial-access-handoff-shrinks-from-hours-to-22-seconds/)).

Forty-three days versus 22 seconds. I’ve lost patching races before, but this is a new bar.

NemesIIS is a good example of the race. It wasn’t really a zero-day. The patch was out before most of the attacks started. But “before” meant a few hours, and a public exploit was out on the same day. If your change process needs a CAB meeting, a test window, and a weekend, you were exposed from the start. And patching only shuts the door. If someone already got in and took the ASP.NET machine keys, they can still forge login cookies and run code on a fully patched server until you rotate those keys.

## Enter the robots

Here’s the part of the NemesIIS story that should change how we think about this. A lot of the attacks weren’t run by people at keyboards. They were run by AI agents.

ARTEX is an open-source AI penetration testing framework, published on GitHub in July 2026 with a Chinese-language interface. You give it a target, and a planner agent breaks the job into steps. Worker agents run real tools in a real shell, write what they find back to a shared map of the target, and the planner picks the next move. Microsoft says that, depending on the setup and the target’s defenses, it can go from reconnaissance to persistent, privileged access in a matter of minutes ([Microsoft Threat Intelligence](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/)). By November, Microsoft had already seen state-sponsored and financially motivated groups, including Salt Typhoon, building it into their tooling. The FBI’s December 5 alert calls ARTEX one example of “a broader shift toward” largely automated cyberattacks ([FBI IC3](https://www.ic3.gov/PSA/2026/PSA261205)).

Then NemesIIS dropped, and the robots showed up for it. Sophos confirmed ARTEX was being used to exploit NemesIIS, with its telemetry showing ARTEX running several attack chains, including activity well past the initial break-in ([Sophos](https://www.sophos.com/en-us/blog/nemesiis-exploitation-targets-asp-net-machine-keys)). GreyNoise saw ARTEX running on hosts that were sending exploit attempts, and Binary Defense reported more than 4,000 ARTEX nodes doing mass exploitation ([Binary Defense](https://binarydefense.com/resources/blog/nemesiis-cve-2026-142748-remote-code-execution-in-classic-asp-net-on-iis)). Bitdefender put timestamps on it. The first exploitation it saw came at 08:44 UTC on December 9. The first ARTEX-style deployment, an antivirus killer plus a remote access tool, came about four and a half hours later. It then reached 66 organizations in roughly 18 hours, running the same script on every server. On one server, a single script disabled security tools, installed remote access, set up six ways to survive a reboot, and called home, all in 87 seconds ([Bitdefender](https://businessinsights.bitdefender.com/nemesiis-ai-agents-join-edge-exploitation-playbook-in-four-hours)).

Eighty-seven seconds. My change-request template takes longer than that to fill out.

Two quick caveats, though. First, an “ARTEX” label in a script doesn’t prove the framework itself was used. Field Effect points out that anyone could put that string in a script ([Field Effect](https://fieldeffect.com/blog/mass-exploitation-nemesiis-cve-2026-142748)). Second, and this is something worth stressing in the all the noise about automated attacks, Microsoft says ARTEX doesn’t introduce new attack techniques. It uses the same off-the-shelf tools and tricks pentesters have used for years ([Microsoft](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/)). That second caveat actually matters for my argument. AI didn’t invent a new way in. It made the old ways much faster, and it never gets bored or takes a lunch break. The AI angle runs on the defensive side too: Searchlight Cyber, which found NemesIIS, did it with help from AI models ([Sophos](https://www.sophos.com/en-us/blog/nemesiis-exploitation-targets-asp-net-machine-keys)).

And note what Microsoft lists as ARTEX’s favorite activities: network reconnaissance, web application exploitation, and credential attacks. It isn’t picking between the software door and the people door. It tries both, at machine speed.

So yes, technical flaws are now the leading way in. But mostly not because attackers found something nobody knew about. It’s because they found something we knew about and hadn’t gotten to yet.

## Here’s the part where I argue with myself

If I stopped there, this would be a nice tidy “patch your stuff” column. Then I read the [Sophos State of Ransomware in Education 2026](https://www.sophos.com/en-us/blog/state-of-ransomware-in-education-2026) report, which says almost the exact opposite. Across schools and universities hit by ransomware, identity-based techniques (malicious email, phishing, compromised credentials, brute force) started 85% of attacks. Malicious email was the top root cause in K12 at 31%, and exploited vulnerabilities fell to 12% ([Sophos report PDF](https://assets.sophos.com/X24WTUEQ/at/xr37b9jfpz2j3jgf5w9ss9rh/sophos-state-ransomware-in-education-report-2026.pdf)).

Same year. Same sector. Opposite headline.

Some of that is method. Verizon and Mandiant are working from investigated incidents, while Sophos is surveying IT leaders about their own ransomware events. Some of it is scope: ransomware is one slice of breaches, not all of them. And some of it is that “human error” never actually went anywhere. Verizon still found the human element in [62% of breaches](https://www.verizon.com/about/news/breach-industry-wide-dbir-finds), and credential abuse still shows up at some point in 39% of breaches, even if it isn’t always the first move ([Orizon](https://orizon.one/blog/verizon-dbir-2026)). Part of the drop in “credential abuse” as an entry point is also bookkeeping: Verizon started tracking pretexting separately this year, and without that change credential abuse would have been 16%, not 13%.

The phishing didn’t stop, either. It changed phones. Verizon found voice and text lures succeed about [40% more often](https://www.verizon.com/about/news/breach-industry-wide-dbir-finds) than email in simulations, and Mandiant’s number two initial vector in 2025 was voice phishing at 11%, up from about 1% the year before ([Wursta](https://wursta.com/ebooks/2026-public-sector-trends-m-trends-and-beyond/)). Our users got better at spotting sketchy emails. So the attackers called them.

## My take: it’s a false choice

Here’s where I’ve landed. Asking whether technical flaws have “surpassed” human error assumes those are two different things. I don’t think they are anymore.

An unpatched VPN appliance 43 days after the advisory isn’t a purely technical failure. It’s a staffing decision, a maintenance-window decision, a “we’ll get to it after testing season” decision, and sometimes a “that box is end-of-life and there’s no money to replace it” decision. VulnCheck found [42.5% of exploited network edge vulnerabilities in 2025](https://wwv.vulncheck.com/hubfs/Research/Exploring-Network-Edge-Devices-VulnCheck-State-of-Exploitation-2026.pdf) hit devices that were end-of-life or likely end-of-life. That’s not a zero-day. That’s a budget line.

Attackers don’t care about our categories. They walk through whichever door is unlocked. For years the unlocked door was the inbox, so we put our money and our training hours there, and honestly, it helped. Now the unlocked door is more often the firewall, the webserver, or the ERP. In 2025, a zero-day in Oracle E-Business Suite hit more than 100 organizations, heavily concentrated in education ([AI Security Watch’s DBIR summary](https://aisecuritywatch.com/2026-verizon-dbir-report/)). Nobody clicked anything.

And it’s going to get faster. NemesIIS and ARTEX are a preview, not a peak. Verizon says AI is already shrinking the time to exploit known vulnerabilities from months to hours, and Sophos expects exploits to climb again as organizations struggle to keep up with patches for flaws found by AI ([Sophos](https://assets.sophos.com/X24WTUEQ/at/xr37b9jfpz2j3jgf5w9ss9rh/sophos-state-ransomware-in-education-report-2026.pdf)). If you think your patch queue is long now, wait until the machines are filing the bug reports.

So, did we hit the tipping point? For initial access, I think we did. But the lesson isn’t “stop worrying about people.” It’s that patching, asset inventory, and edge-device lifecycle are now just as much “human” problems as phishing ever was. Your firewall can’t take security awareness training. Somebody has to decide to fix it.

## Questions to take back to your team

- Do we know every internet-facing device and application we own, including the one a vendor installed in 2019 and nobody’s touched since?
- What’s our actual time to patch a Known Exploited Vulnerability on an internet-facing system? Not the policy. The real number.
- Which of our edge devices are end-of-life or close to it, and is replacing them in next year’s budget?
- Does our phishing training include phone calls and texts, or are we still only testing email?
- If an appliance gets compromised with nobody clicking anything, would we see it? (Most of these devices can’t run EDR. Google said as much.)
- For NemesIIS specifically: do we know every IIS server running classic ASP.NET, including the ones hiding inside WSUS, Exchange, RD Web Access, or a vendor’s web portal? And if any were exposed before patching, have we rotated their keys?
- If an AI agent can go from first contact to remote access in 87 seconds, what in our environment responds automatically? Or does it wait for a person to read an alert on Monday?
- When we report risk to leadership, are we still telling a 2015 story?

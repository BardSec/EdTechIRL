---
title: "Firewall Analyzer: What Is Actually In Your Firewall?"
subtitle: "An offline tool for finding the rules that conflict, overlap, or let too much through"
date: 2026-12-23
author: Andy Lombardo
source: https://www.edtechirl.com/p/firewall-analyzer-what-is-actually
---

# Firewall Analyzer: What Is Actually In Your Firewall?

*An offline tool for finding the rules that conflict, overlap, or let too much through*

[![](images/0eb5561e-c69c-49f5-84c5-8abf68f8780b_1448x1086.png)](images/0eb5561e-c69c-49f5-84c5-8abf68f8780b_1448x1086.png)

Every district firewall has a past. Somewhere in the rule list there’s a policy named something like “TEMP-vendor-test” that was created during a 2019 bus routing pilot, and it is still there. There’s a rule your predecessor added for a reason they took with them when they left. There’s a rule that allows “any” to “any” that everyone agrees should probably go, but nobody wants to be the one who removes it the week before state testing.

That’s not a knock on anyone. In K12, the firewall is rarely anyone’s full-time job. It’s one more hat in a very tall stack of hats, right between the phone system and the SIS rollover. Rules get added when something breaks and a teacher needs it working by second period. Rules almost never get removed, because removing one feels risky and adding one fixes the ticket. Do that for five or six years and you end up with a rule base that works, mostly, but that nobody can fully explain.

And if you’ve ever tried to audit it by scrolling through a few hundred policies in the web console, you know how that goes. You get about forty rules in before your eyes glaze over and you start wondering whether rule 112 and rule 287 are the same thing with different names. (They usually are.)

My solution? At this point it shouldn’t be surprising that I made a tool.

## What it is

Firewall Analyzer (<https://github.com/BardSec/firewall-analyzer>) is a free desktop app for macOS and Windows that reads an exported firewall config and tells you what’s going on inside it. You open the file, it figures out which vendor it came from, and it lays out the problems: rules that conflict with each other, rules that can never match, rules that duplicate other rules, and rules that let far more through than they should.

It’s built for K12 network admins, which is to say it’s built for people who have to manage a firewall without having the luxury of managing only a firewall.

The most important part: it’s entirely offline. Nothing gets sent anywhere. That matters more than it sounds, because a firewall config is one of the most sensitive files in your district. It’s a map of your network, your internal address ranges, your VPN setup, and often hashed admin credentials and pre-shared keys. That’s not something you should be pasting into a website, and it’s definitely not something you should be pasting into a chatbot.

## What it finds

**Overview.** The first thing you see is a summary: how many rules you have, how they break down by action (allow, deny, and so on), and a list of the top issues sorted by severity, from Critical down to Info. If you only have ten minutes, start here.

[![](images/151f60df-be61-4cdd-bef9-15726c0c68b4_1440x928.png)](images/151f60df-be61-4cdd-bef9-15726c0c68b4_1440x928.png)

**Conflicts.** These are rules that match overlapping traffic but do different things. One rule allows it, another denies it. Which one wins depends on the order, and “it depends on the order” is not a great answer when someone asks whether the cameras VLAN can reach the internet.

**Shadowed rules.** A shadowed rule can never match, because an earlier rule already catches all of its traffic. It looks like it’s doing something. It isn’t. These are sneaky, because the person who added the rule probably tested it, saw the traffic work (thanks to the earlier rule), and moved on. Shadowed rules are also where a lot of “I blocked that, why is it still getting through?” mysteries come from.

[![](images/5b9daa11-88ba-4e2f-946f-ad57a0ec008d_1450x877.png)](images/5b9daa11-88ba-4e2f-946f-ad57a0ec008d_1450x877.png)

**Redundant rules.** Exact duplicates, or rules already fully covered by an earlier rule with the same action. These aren’t dangerous on their own, but they make the rule base longer and harder to read, and every extra rule is another thing the next person has to understand.

[![](images/1cb584a5-b3bd-49fc-b36f-2383f6b8e8f7_698x642.png)](images/1cb584a5-b3bd-49fc-b36f-2383f6b8e8f7_698x642.png)

**Permissive rules.** This is the “let’s talk about it” list. It flags allow-all rules, rules with any source and any destination plus any service, very broad address ranges (/8 or larger), rules that allow all services, and allow rules with logging turned off. That last one deserves a moment of attention. An allow rule with no logging means that if something bad goes through it, you won’t have a record of it when you need one most.

[![](images/7181bfc7-3ee3-478e-81a1-772bd5958e85_1440x928.png)](images/7181bfc7-3ee3-478e-81a1-772bd5958e85_1440x928.png)

[![](images/d1e2300f-64b4-4a8c-bc40-5f8977831991_700x579.png)](images/d1e2300f-64b4-4a8c-bc40-5f8977831991_700x579.png)

**All Rules.** The full rule table, normalized into a consistent format regardless of which vendor it came from. Helpful when you just want to look at everything in one place without fighting the vendor’s console.

**What-If.** This is my favorite part. What-If clones your rule set so you can make changes, like deleting that ancient temp rule or tightening an “any,” then re-run the analysis and see a diff of what changed in the findings. You can test the cleanup before you touch the real firewall. It’s the closest thing to an undo button that firewall changes get.

[![](images/266a215f-5a59-4d8b-8a15-10d08104661d_1159x817.png)](images/266a215f-5a59-4d8b-8a15-10d08104661d_1159x817.png)

**Export JSON.** You can save the results to a file. Useful for keeping a before-and-after record, attaching to a change request, or handing to an auditor who asks how you review your firewall rules (they will ask).

## Supported firewalls

The app detects the vendor from the file contents, so you don’t have to tell it what you’re opening. Right now it supports:

• Fortinet FortiGate (FortiOS text config)

• Palo Alto Networks (PAN-OS XML)

• pfSense (config.xml)

Cisco ASA, Cisco Meraki, MikroTik RouterOS, and SonicWall are planned. There’s a sample FortiGate config included in the repo if you want to kick the tires before you export your own.

## What it doesn’t do

It doesn’t connect to your firewall. It doesn’t log in, pull anything live, or push changes. You export the config, you open the file, and the app reads it. Any changes you decide to make, you make yourself on the firewall, the same way you always have.

It doesn’t send anything over the network. No telemetry, no accounts, no cloud.

And it doesn’t replace your judgment. A rule flagged as “permissive” might be permissive on purpose. Maybe that broad range is your guest network and you’ve made peace with it. The tool’s job is to put the questions in front of you. Answering them is still your job.

## Rough edges

This is version 1.0, so a few honest caveats:

• Three vendors so far. If you’re on SonicWall or Meraki, which plenty of districts are, you’ll have to wait for those parsers.

• Real-world configs are messy. Object groups, nested address groups, and vendor-specific features don’t always normalize perfectly. If something looks off, compare it against the firewall before acting on it.

• The findings are only as good as the export. If you export a partial config, you’ll get a partial analysis.

## Why this matters for schools

Most districts don’t have a dedicated firewall engineer, and nobody’s budget has a line item for “spend a week reading old rules.” But the firewall is still one of the main things standing between your student data and the rest of the internet. Insurance questionnaires ask about it. Auditors ask about it. And when something goes wrong, “we had an allow-any rule from 2019 that nobody remembered” is not the sentence you want in the incident report.

A periodic review doesn’t have to be a big project. Export the config, open it, look at the Critical and High findings, and pick a few to clean up. Use What-If to make sure the cleanup doesn’t break anything. Export the results so you have a record. Do that once a semester and the rule base gets a little better each time instead of a little worse.

It’s also a nice thing to do for whoever has the job after you. Someday someone will inherit your firewall. Be the predecessor who left fewer mysteries.

## Try it

On a Mac, the easiest way to install it is with Homebrew:

```
brew tap bardsec/tap
```

```
brew install --cask firewall-analyzer
```

You can also grab the macOS DMG or the Windows ZIP from the GitHub releases page (<https://github.com/BardSec/firewall-analyzer/releases>). The source is on GitHub (<https://github.com/BardSec/firewall-analyzer>) if you want to see how it works or run it yourself. It’s Python and Qt, and the detectors live in their own folder if you want to see exactly how it decides a rule is shadowed.

If you’d like to see your firewall vendor supported next, or you find a rule it gets wrong, open an issue on GitHub. And if you like this, I’ve built a few other free tools for K12 tech folks, including sharkmap (<https://sharkmap.bardsec.com>) for nmap and Wireshark syntax and netcon (<https://netcon.bardsec.com>) for figuring out what a web page is actually connecting to.

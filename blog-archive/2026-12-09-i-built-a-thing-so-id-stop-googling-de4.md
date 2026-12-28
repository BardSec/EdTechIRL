---
title: "I Built a Thing So I’d Stop Googling nmap Flags"
subtitle: "sharkmap is a free, browser-only builder for nmap commands, Wireshark filters, and Suricata rules"
date: 2026-12-09
author: Andy Lombardo
source: https://www.edtechirl.com/p/i-built-a-thing-so-id-stop-googling-de4
---

# I Built a Thing So I’d Stop Googling nmap Flags

*sharkmap is a free, browser-only builder for nmap commands, Wireshark filters, and Suricata rules*

[![sharkmap_card.png](images/7e170e27-0b0d-497b-b04c-732ab528a337_1672x941.png "sharkmap_card.png")](images/7e170e27-0b0d-497b-b04c-732ab528a337_1672x941.png)

I have used nmap for years and I still can’t tell you, without looking, whether I want `-sS` or `-sT`. Wireshark is worse. I know exactly what I want to see (”show me the DNS lookups from that one Chromebook”), but the filter syntax leaves my head the second I close the app. Is it `ip.addr == 10.0.0.5` or `ip.src`? Does `contains` care about capitalization? (It does.) And capture filters use a completely different language from display filters, because of course they do.

So every time, I end up in a browser tab, searching, copying a filter from a forum post from 2014, and fixing it by hand while the problem I was trying to troubleshoot keeps happening.

In K12, you don’t get to be a specialist. Most districts don’t have a network team or a security team. They have one person, or part of one person, who handles the firewall, the Wi-Fi, the student information system, and the printer in the front office that drops off the network every Tuesday for reasons nobody can explain. Security is one hat in a very tall stack of hats.

That means you might open Wireshark twice a semester. You might run nmap once in August to see what showed up on the network over the summer, and then not touch it again until something weird happens in March. That isn’t enough reps to keep the syntax in your head. A full-time security analyst lives in these tools every day.

If you’re not in the tools frequently, you don’t need to memorize nmap. You just need the right command, right now, and an explanation of what it’s about to do, so you can get back to the other nineteen things on your list.

My solution? I built sharkmap.

[![](images/77d3ba29-6c21-43c0-a814-0199b134faca_2664x1462.png)](images/77d3ba29-6c21-43c0-a814-0199b134faca_2664x1462.png)

## What it does

sharkmap writes the command or filter for you. You still run it yourself. It never scans, captures, or contacts anything. It’s split into a handful of tabs.

**Catalog.** This is where I’d start. It has 56 ready-made recipes: find the live hosts on a subnet, check whether SMB signing is required, list the TLS ciphers a server accepts, spot ARP spoofing, look for DNS tunneling, catch cleartext passwords, and set up a ring-buffer capture that won’t fill your disk. Type a target once and every recipe fills it in. Click one and it opens in the matching builder so you can adjust it.

[![](images/81111279-8f77-46c4-8386-3804c85bf0b7_2626x1352.png)](images/81111279-8f77-46c4-8386-3804c85bf0b7_2626x1352.png)

**nmap builder.** Pick your targets, the scan type, ports, service and OS detection, scripts, timing, and output format. The command updates as you click, and every flag gets a plain-English explanation. It also warns you about things that tend to cause trouble: a public address in your target list, a range so big you’ll be waiting until spring break, UDP scans that are slow on purpose, scripts that are intrusive, and timing settings that will get noticed. It adds `sudo` only when the scan actually needs it.

[![](images/0f45b53d-e77e-4dd6-b56e-e9402d229af8_2660x1146.png)](images/0f45b53d-e77e-4dd6-b56e-e9402d229af8_2660x1146.png)

**Wireshark display filter builder.** Build filters out of rows of field, operator, and value, joined by “all” or “any.” There are about 110 fields grouped by protocol, and it handles the quoting, escaping, and ranges that usually trip me up. It also writes the matching `tshark` command, including a field export to CSV, TSV, or JSON. That’s handy when someone asks for “a spreadsheet of every website that laptop talked to.”

[![](images/174c0d2f-d405-4d56-8c14-13d50eb7998b_2620x1446.png)](images/174c0d2f-d405-4d56-8c14-13d50eb7998b_2620x1446.png)

**Capture filter builder.** Capture filters (the ones you set before you start capturing) use a different syntax called BPF. sharkmap builds those too, along with ready-to-run `tcpdump`, `tshark`, and `dumpcap` commands.

[![](images/9dcdee75-052f-4657-91a8-be0664627564_2630x1268.png)](images/9dcdee75-052f-4657-91a8-be0664627564_2630x1268.png)

**IOC hunt.** This is my favorite part, and if you’ve read my KQL Workbench post, it’ll look familiar. When a state agency, an ISAC, or a vendor sends a threat alert, it’s usually a messy email full of IP addresses, domains, and file hashes, many of them “defanged” like `hxxp://bad[.]site`. Paste the whole thing in. sharkmap pulls out the indicators with pattern matching (not AI) and shows them as chips you can remove. Then it writes a Wireshark display filter, a capture filter, and Suricata rules you can drop into an IDS.

**Results.** Drop in nmap’s XML output and you get tables of hosts, open ports, versions, and OS guesses, merged across files, with a CSV export. Each open service gets its own Wireshark filter, and there’s a button to rescan in the nmap builder.

**Pcap reader.** Drop in a packet capture (up to 200 MB) and you get a summary: top talkers, conversations, DNS names, the websites devices connected to, HTTP requests, ARP conflicts, and sources that look like they’re scanning. Every row comes with a filter you can copy into Wireshark to dig in. This is the “I have a capture, now what?” button I always wanted. Think of this as a lite version of my previous [PCAP Detective tool I made](https://github.com/BardSec/pcap-detective).

**Tools.** A subnet calculator, a connectivity test builder (the right `ping`, `nc`, `openssl`, `curl`, or `Test-NetConnection` command for macOS, Linux, or Windows), and a port reference built from IANA’s registry, with my own notes on about 75 common ports and why each one matters.

## What it doesn’t do

This part matters as much as the features.

- **It doesn’t scan anything.** sharkmap writes text, and you copy it into your terminal or Wireshark. It has no network access to misuse.
- **It doesn’t send anything anywhere.** The whole thing runs in your browser. Its security settings block the page from making any network requests at all, and there are automated tests that check for that. The pcap you dropped in, the threat alert you pasted, and the nmap results from your network all stay on your machine. There are no cookies, no analytics, and no accounts.
- **It doesn’t remember you on shared computers.** Drafts disappear when you close the tab. Share links keep the settings in the part of the URL that browsers never send to a server.
- **It isn’t AI.** No model guesses at your filter. The output is predictable and testable. Boring, in the best possible way.

## A word about permission

The home page says “only scan what you’re allowed to,” and I mean it. Scanning a network you don’t own or manage, including your ISP, a vendor’s hosted service, or the network at the coffee shop, can get you in real trouble. Even inside your own district, it’s worth telling someone before you run a big scan. A noisy nmap run looks a lot like an attack to a firewall or a managed security provider, and “it was just me” is a much better conversation to have before the alert than after it.

## Why this matters for schools

When something breaks in a school, it breaks in front of people. The online test won’t load, a classroom display won’t cast, or the phones in one building go quiet. The person troubleshooting usually has a few minutes and a line of teachers waiting for an answer.

Packet captures and port scans are some of the best tools for finding out what’s actually happening, and they’re also the ones people skip because the syntax gets in the way. When you only reach for a tool every few months, every use feels like the first time, and “I’ll just reboot it and see” wins. sharkmap is built for that person: the generalist who knows what question to ask but hasn’t typed a capture filter since last spring. The explanations next to every flag aren’t there for experts. They’re there so you can trust the command you’re about to run, even if you haven’t run one like it in a while.

If the commands and filters are a click away, with an explanation, people will use them more often. And when the next threat alert lands in your inbox, checking it against your own traffic becomes a five-minute job instead of a someday job.

## Try it

sharkmap is free and doesn’t need an account: [sharkmap.bardsec.com](https://sharkmap.bardsec.com). The source is on GitHub at [github.com/BardSec/sharkmap](https://github.com/BardSec/sharkmap) if you want to see how it works or check my claims. It sits next to my other free browser-only tools, [KQL Workbench](https://kqlworkbench.bardsec.com/), [Wazuh Workbench](https://wazuhworkbench.bardsec.com/), and [dorkface](https://dork.bardsec.com/).

If you find a bug, have a recipe you think every district should have, or catch a filter I got wrong, let me know.

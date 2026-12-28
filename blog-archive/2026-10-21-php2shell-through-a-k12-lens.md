---
title: "PHP2Shell Through a K12 Lens"
date: 2026-10-21
author: Andy Lombardo
source: https://www.edtechirl.com/p/php2shell-through-a-k12-lens
---

# PHP2Shell Through a K12 Lens

If this hasn’t hit your feed yet, you may want to give it a look. This one isn’t “just another vulnerability” to be numbed to, especially if you self-host applications. I’ve thrown this together as I’ve been working on this on my own, so it isn’t as polished as my normal posts. If you have better or more up to date info, please feel free to comment.

[Writeup from the researchers who discovered it](https://www.wiz.io/blog/php2shell-php-rce)

[Detailed AI-generated PHP2Shell runbook here](https://drive.google.com/file/d/1zX9--mUtd8SY0KmTHKdDGiLK0AXHfahF/view?usp=sharing)

[Here is an AI-generated PHP2Shell Inventory Checklist courtesy of Claude](https://drive.google.com/file/d/1droSLU0NTSthgYmKWHbQCawlQN6yAF79/view?usp=sharing)

If you’re not sure where to start and you don’t already have a method for vulnerability scanning, these are some self-hosted tools common in K12 that could be impacted:

- FOG imaging servers
- Snipe-IT
- osTicket
- Moodle
- Nextcloud
- Cacti
- Pi-hole
- If you have teachers or clubs running their own webpages on WordPress, many run PHP 7.x

If you can’t afford Tenable/Nessus for vulnerability scanning, Greenbone/OpenVAS is an option. Detections are already included in their Enterprise offering (about $2500/yr), but I haven’t seen it advertised on the Community edition yet, but it’s worth checking.

Also, watch for vendor advisories for web admin pages on you on-prem appliances over the next few weeks.

***Beyond that, consider this runbook:***
1. Inventory your web-facing things that run PHP. Check your school and district website.
2. Patch PHP as discovered. If you can’t patch yet, put a WAF between it and the internet. If you’re new to WAF, look at Cloudflare and have a conversation with your gen-AI tool of choice. **Cloudflare says it has deployed emergency rules for this on every plan, including free. Add the domain and turn on proxying (the orange cloud) for that DNS record.**
3. Upgrade or retire anything on PHP 8.1 or older
4. Ask hosted vendors to confirm they’ve patched. especially anything covered by a DPA (or things that should have a DPA that don’t)
5. Patch internal-only PHP tools like Snipe, FOG, moodle, etc.
6. Check for signs of an attack... look for bursts of HTTP 500 errors, memory limit errors following file upload-style requests, oversized PHPSESSID cookies, and PHP processes restarting unusually often. **Updated info from the comments** (Thank, Jose!):

> Amazon's threat intelligence team wrote on 21 October that one of its MadPot honeypots saw a PHP2Shell exploit attempt dated 17 October, four days before the patch. Their advice is to "investigate from at least starting on October 17th", not from the advisory date, so a district log review should start there. The same post gives one string to search for: "Look for POST requests with the PHP_SESSION_UPLOAD_PROGRESS string in form uploads." It also lists six IP addresses, but says they include shared anonymization infrastructure and should be investigated rather than blocked. And Amazon says it cannot tell whether any of those attempts would have worked on a real system.

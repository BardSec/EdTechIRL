---
title: "netcon: Who Is This Web Page Talking To?"
subtitle: "A free, browser-only look at every domain a site contacts, what it sends them, and why your content filter is mad about it"
date: 2026-12-16
author: Andy Lombardo
source: https://www.edtechirl.com/p/netcon-who-is-this-web-page-talking
---

# netcon: Who Is This Web Page Talking To?

*A free, browser-only look at every domain a site contacts, what it sends them, and why your content filter is mad about it*

[![netcon-logo-wide.png](images/dedaa38c-f223-456d-b412-5965c1de00e3_1672x941.png "netcon-logo-wide.png")](images/dedaa38c-f223-456d-b412-5965c1de00e3_1672x941.png)

Load a web page and it looks like one thing. A login screen, a reading app, a lunch menu. Behind that page, your browser might be quietly talking to a few dozen other companies. Analytics. Ad networks. Session recording. A CDN or three. Some domain nobody on your team has ever heard of.

Most of the time, nobody looks. Then one of two things happens.

The first: a vendor sends over their “please allow these domains” list, and it’s 47 lines long, half of them wildcards. Is all of that necessary? What are those? Who knows. Paste it into the filter and hope for the best.

The second: a teacher submits a ticket that says “the site won’t load.” Is it the content filter? The firewall? Chrome policy? SSL inspection? The site itself? Time to open DevTools, squint at a wall of red requests, and start guessing.

I’ve done both of those more times than I’d like to admit. My solution? I made a tool.

It’s called [netcon](https://netcon.bardsec.com). It shows what network connections a web page makes: every domain it talks to, which ones are third parties, what kind of service each one is, what data goes out to them, and which cookies get set. It’s built for district tech staff checking vendor products and their own websites. It’s a companion to [KQL Workbench](https://kqlworkbench.bardsec.com/), [Wazuh Workbench](https://wazuhworkbench.bardsec.com/) and [dorkface](https://dork.bardsec.com/), and built the same way.

[![](images/1a3cc450-9c4a-4402-bfec-dda182f43d82_2648x1246.png)](images/1a3cc450-9c4a-4402-bfec-dda182f43d82_2648x1246.png)

## Start with a HAR file

A HAR file is a recording of everything a page loaded while you watched it. Every browser can make one from its developer tools, and netcon has instructions for Chrome, Edge, Firefox and Safari right on the page. Record the page, drop the .har file in, and you get the full picture.

That picture starts with a summary and a set of plain-English findings. Things like:

- Session recording tools (the ones that can replay what a user did on the page)
- Ad tracking
- Data being sent to third parties
- Third-party cookies and cookies missing the Secure flag
- Mixed content, bounce-tracking redirects, WebSockets
- Domains netcon doesn’t recognize

Below that are panels for domains, individual requests (headers, query parameters, bodies, cookies), data sent out, cookies, scripts, and redirects. The scripts panel shows which script loaded what, so when a page pulls in a tracker by way of a tag manager by way of a “chat widget,” you can follow the chain. (That one needs a Chrome or Edge recording.)

[![](images/2659cf98-e519-4efc-b49e-adaa956c3942_2618x1466.png)](images/2659cf98-e519-4efc-b49e-adaa956c3942_2618x1466.png)

If your district has more than one domain, you can mark extra domains as first party so your own stuff doesn’t show up as a third party.

netcon knows about 323 services, and I wrote that catalog for this tool rather than copying a tracker list. It leans heavily toward school and ed-tech platforms, because that’s what we actually see. It also has a content filter and proxy category, which brings us to the part I’m most excited about.

## “The site won’t load”

The Blocked & failed panel lists every request that failed, was refused, or landed on a block page, along with a likely cause and a plain-English explanation.

Some examples of what it translates:

- ERR_BLOCKED_BY_CLIENT usually means a filter or ad-blocking extension.
- ERR_BLOCKED_BY_ADMINISTRATOR means a Chrome policy.
- ERR_NAME_NOT_RESOLVED often points to a DNS filter.
- Connection resets suggest a firewall.
- ERR_CERT errors usually mean SSL inspection.
- CSP and ORB errors mean the site’s own rules blocked it.

It also recognizes Cisco Umbrella’s block-page IPs, GoGuardian’s DNS block page, and redirects that look like a block page.

That last group of errors matters. When the site itself is responsible for a failure, netcon marks it “allowlisting won’t fix.” That’s a sentence I wish I’d had in front of me years ago, before I added a domain to the allowlist, then another, then another, and the thing still didn’t work.

When something filterable fails, the HAR view opens on this panel first, since that’s probably why you’re there.

## Build the allowlist

Once you know what failed, the allowlist builder turns it into something you can paste into your filter. You choose the scope (only what failed, everything the page used, or all of it) and the format: exact hostnames, registered domains, or domain plus a wildcard.

Trackers and ads get their own optional list, so you can decide whether that analytics domain really needs to be allowed for students. The filter’s own block page is never included, because allowlisting your block page is a special kind of Tuesday. Copy it, or download it as a .txt or CSV.

## Compare, look up, or just paste the source

A few other tabs round it out.

**Compare** puts two HAR files side by side. Record the page before and after sign-in, or on a staff device and a student device, and see which services show up in only one, both, or work in one recording but fail in the other. That last group is sorted to the top, since it’s usually the answer to “why does it work for me but not for them?”

**Lookup** is for when all you have is a list. Paste the vendor’s “please allow” list or some lines from your filter log, and netcon tells you what each domain is from the catalog, with tracker, ad and block-page flags.

**Page source** is the quick version. Paste a page’s HTML and netcon finds the scripts, stylesheets, iframes, images, forms, tracking pixels and so on it references. It flags tag managers, tracking pixels and scripts loaded without integrity checks. Nothing on the page is run or loaded. It’s only a partial view, since plenty of connections happen after the page starts running, but sometimes partial is enough.

## About that HAR file

Here’s the catch with HAR files: they can contain secrets. Session cookies, auth tokens, email addresses, and anything typed into a form. If you record yourself signing in to a vendor portal, that recording has your sign-in in it.

So netcon is careful about it. You get a warning before loading a HAR. Cookies, auth headers, tokens, keys, emails, student and personal field names, and every request-body value are masked by default. Instead of the value, you see its length and a short fingerprint, so you can still tell when two masked values match. You can reveal one value at a time, or turn on “Show sensitive values on screen” if you really need to.

Nothing is saved in your browser, and nothing is sent to a server. Reload the page and it’s gone.

That’s also why the exports exist. You can save a PDF report, download CSVs of domains, requests, cookies and comparisons, or export a Sanitized HAR with secrets masked and response bodies removed. That last one is a much safer thing to attach to a vendor support ticket than the raw file. PDFs and CSVs stay masked unless you specifically choose to include sensitive values.

## Nothing leaves the page

This one is a little ironic. netcon itself makes no network connections.

Everything happens in your browser. The page’s security policy blocks it from making network requests at all, so your HAR file has nowhere to go. No uploads, no accounts, no cookies, no analytics. If you run netcon against itself, it should be a very short report.

## Rough edges

A few honest limitations:

- A HAR is one recording. Another visitor, another region or a different cookie-consent choice can produce different results.
- Browser extensions can show up in the recording, and cached responses can hide requests. Disable the cache while recording.
- Chrome and Edge’s sanitized HAR export leaves out cookies entirely.
- Masking is pattern-based. It catches a lot, but it can’t recognize every secret.
- The catalog matches domains, not paths.
- Block causes are educated guesses. A HAR can’t show DNS answers or your filter’s category decision, and Firefox and Safari record most blocks as “no response” with no reason.
- Securly and Lightspeed don’t publish their block-page hostnames, so netcon can only catch those with its general “this looks like a block page” check.

It isn’t a privacy review or a security assessment. It’s a faster way to see what a page is doing, so you can ask better questions of your vendors and your own websites.

Try it at [netcon.bardsec.com](https://netcon.bardsec.com). Start with your district’s homepage. You might be surprised who’s been invited.

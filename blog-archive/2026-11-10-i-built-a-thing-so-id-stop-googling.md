---
title: "I Built a Thing So I’d Stop Googling KQL"
subtitle: "KQL Workbench is a free, in-browser query builder for K12 teams using Microsoft Sentinel"
date: 2026-11-10
author: Andy Lombardo
source: https://www.edtechirl.com/p/i-built-a-thing-so-id-stop-googling
---

# I Built a Thing So I’d Stop Googling KQL

*KQL Workbench is a free, in-browser query builder for K12 teams using Microsoft Sentinel*

[![](images/1aaf1bff-431a-4c98-ba70-5d4d7db48bfe_2670x1376.png)](images/1aaf1bff-431a-4c98-ba70-5d4d7db48bfe_2670x1376.png)

Every time I open Microsoft Sentinel, the same thing happens. I know what I want to ask: “Who failed to sign in a bunch of times this morning?” But I can’t remember the exact syntax. Was it  ResultType != 0  or  != “0” ? Is the column  UserPrincipalName  or  UPN ? Then I’m opening a new tab, searching, copying something from a 2021 blog post, and fixing it by hand.

Most school districts don’t have a security operations center. They have one person, or more likely part of one person, who also handles the firewall, the copiers, and the email from the superintendent’s office asking why the interactive display in the conference room is “doing the thing again.” That person doesn’t have time to become fluent in Kusto Query Language (KQL). They just need answers out of their logs.

So I built KQL Workbench.

# **What it does**

KQL Workbench writes Sentinel queries for you. You still run them yourself. It has three main parts.

### **The visual builder**

You pick a table, a time range, filters, and the columns you want. You can also add a summary step, like “count by user, in one-hour buckets.” The KQL updates live as you click. Common tables like  SigninLogs  come with one-click quick-start setups, and there’s an Undo button for when you click one by accident. (I have done this many times.)

The builder also handles the small things that cause trouble without telling you. Logs keep whatever capitalization the source system used, so a filter like  UserPrincipalName == “jsmith@district.org”  can match nothing and look like it worked. The builder defaults user, email, and device filters to a case-insensitive match. File paths get written so backslashes don’t break anything. These are the mistakes I kept making, now handled by code instead of by me at 4:45 on a Friday.

### **Starter queries**

It comes with a set of ready-to-run hunts: failed sign-ins, password spray, sign-ins from outside the US, inbox-rule changes, role assignments, device process activity, open incidents, and phishing emails that were delivered. These are the questions a school team should be able to answer quickly, and now there’s a starting point for each one.

### **IOC hunt**

This is my favorite part. When a state agency, an ISAC, or a vendor sends a threat alert, it’s usually a messy email full of IP addresses, domains, and file hashes. Many are “defanged,” written like  hxxp://bad\[.\]site  so nobody clicks them by accident. Paste the whole thing in, mess and all. KQL Workbench pulls out the indicators of compromise (IOCs) with pattern matching, not AI. They show up as chips you can remove, and you get one query per indicator type that checks every table where that type of data appears. “Are we affected?” goes from an afternoon to about two minutes.

# **What it doesn’t do**

This part matters as much as the features.

### **It never connects to Sentinel**

It writes text, and you copy that text into Sentinel or Log Analytics yourself. It doesn’t touch your tenant or your logs, and it has no permissions to misuse.

### **It doesn’t send anything anywhere**

The public page runs entirely in your browser. Its security settings block it from making any network requests, and there are automated tests that check for that. Whatever you paste into the IOC hunt stays on your machine.

### **It doesn’t remember you on shared computers**

Your draft disappears when you close the tab, and a “Forget saved draft” button clears it sooner. If you’ve ever worked from a library computer or a borrowed teacher laptop, you know why I cared about this.

### **It isn’t AI**

No model guesses at your query. The output is predictable and testable. Sometimes it’s boring, and in this case that’s a good thing.

# **Why this matters for schools**

Districts have spent the last few years turning on logging, and that’s real progress. But logs nobody looks at are just a storage bill. Collecting logs isn’t the hard part for most school teams. The hard part is turning a question into a query fast enough that someone actually asks it.

If the person on call can check for password spray, or check last week’s threat alert against their own sign-in data, without learning a new language first, they’ll do it more often. That’s the whole goal.

# **Try it**

The public version is free and doesn’t require an account: **kqlworkbench.bardsec.com**. It includes the builder, the starter queries, and IOC hunt. Open it, click a quick-start, and see what it writes.

If you find a bug, have a starter query you think every district should have, or catch a KQL mistake I didn’t, let me know.

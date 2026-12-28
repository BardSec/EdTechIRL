---
title: "Dorkface: A Tool to See What Your Website Has Been Giving Away"
subtitle: "A little Google dorking, a little metadata snooping, and an admittedly ridiculous name."
date: 2026-11-24
author: Andy Lombardo
source: https://www.edtechirl.com/p/dorkface-a-tool-to-see-what-your
---

# Dorkface: A Tool to See What Your Website Has Been Giving Away

*A little Google dorking, a little metadata snooping, and an admittedly ridiculous name.*

[![](images/0672c4c7-399d-4130-b105-1c503acf6558_1672x941.png)](images/0672c4c7-399d-4130-b105-1c503acf6558_1672x941.png)

Putting a document on your website is easy. Knowing what else you published along with it? That part is a little less obvious.

The idea for this tool came from a pentest engagement I was involved with where the tester found publicly accessible documents with metadata that unintentionally revealed information about their creators. The files were available for anyone to download, but the extra information tucked inside them wasn’t something the people publishing them had intended to share.

It stuck with me. We tend to review what a document says, not necessarily what the file says about the person who made it.

So I made [Dorkface](https://dork.bardsec.com), a browser-based tool for finding publicly indexed files on your organization’s website and checking downloaded copies for metadata you might not want to publish.

## **What the dork?**

“Google dorking” sounds weirder than it really is. It’s using Google’s search operators to narrow down results. For example:

 site:example.com filetype:xlsx (salary OR payroll)

That tells Google to look for Excel spreadsheets on a particular domain that mention salary or payroll. Nothing is being hacked. You’re asking Google what it already knows about a website.

Dorkface gives you a starting point for checking your own organization’s public footprint without having to remember all the syntax. It’s a companion to my [KQL Workbench](https://kqlworkbench.bardsec.com/) and [Wazuh Workbench](https://wazuhworkbench.bardsec.com/), with the same general idea: make something useful a little less tedious to help you learn.

## **Type your domain. Start looking.**

The catalog includes 28 ready-made searches covering spreadsheets, potentially sensitive documents, configuration files, backups, login pages, directory listings, and documents worth checking for metadata. Enter your domain once, pick a search, and open it in Google. Each entry explains what it looks for and what to do if something turns up.

There’s also a builder for making your own queries. You can narrow things down by file type, words in the title or URL, exact phrases, dates, and more. The query updates as you go, with plain-English explanations of the pieces.

Finding a result doesn’t automatically mean something is wrong. A public salary schedule might be there intentionally. An old spreadsheet containing information that definitely should not be public is a different conversation. The point is to check rather than assume.

## **The file might have more to say**

The metadata checker is the other piece of this. Download files from your website, drop them into Dorkface, and see what extra information is tucked inside.

Depending on the file, that can include author and editor names, internal file paths, server names, comments and tracked-change authors, hidden worksheet names, software versions, or GPS coordinates in photos.

Not every file contains all of that, and metadata isn’t automatically a security incident. But a document can look perfectly ordinary while still volunteering details you didn’t realize you were publishing.

Dorkface then groups findings across files, and you can export the results to CSV or save a report as a PDF, and everything happens inside your browser.

## **No uploading required**

The tool runs entirely in your browser. Files you check aren’t uploaded, metadata results aren’t stored, and there are no accounts, cookies, or analytics.

When you click a Google search link, the query goes to Google. Dorkface builds the search; Google handles the searching. Saved searches stay in your browser until you delete them, while search history clears when the tab closes.

This isn’t a complete security assessment, and a quiet results page isn’t proof that nothing is exposed. It’s a starting point for seeing what’s already discoverable, and whether your public files are saying more than you intended. It can also be a handy way to help you learn Google Dorking.

You can try it at [dork.bardsec.com](https://dork.bardsec.com), or look through the code on [GitHub](https://github.com/BardSec/dorkface-app).

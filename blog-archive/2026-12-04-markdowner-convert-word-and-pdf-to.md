---
title: "Markdowner: Convert Word and PDF to Markdown Without Uploading Anything"
subtitle: "A free, browser-only converter for the files you probably shouldn’t be pasting into random websites"
date: 2026-12-04
author: Andy Lombardo
source: https://www.edtechirl.com/p/markdowner-convert-word-and-pdf-to
---

# Markdowner: Convert Word and PDF to Markdown Without Uploading Anything

*A free, browser-only converter for the files you probably shouldn’t be pasting into random websites*

[![](images/17d16c15-1885-4289-a828-9d9987b94b5b_2260x1402.png)](images/17d16c15-1885-4289-a828-9d9987b94b5b_2260x1402.png)

Sometimes, a surprising amount of my day involves moving text between formats. A Word doc needs to become Markdown so I can drop it into a wiki, a README, or an AI chat. A PDF needs to become *anything* I can actually edit. Sometimes I’m trying to feed 50 PDFs to an LLM to serve as context for a project, and the bot panics, but if I give it the same data in an MD file it processes like a champ. From the other direction, an AI chat’s answer needs to become something I can paste into an email without it showing up littered with `**asterisks**` and `###` like I’m sending a ransom note written in code.

There are plenty of free converters online for all of this. The problem is how most of them work: you upload your file to someone else’s server, they convert it, and you get the result back. For a recipe or a conference flyer, who cares. For an IEP meeting summary, a discipline report, or a spreadsheet of student names someone exported to PDF, that’s a very different conversation. And in a school district, it’s a conversation that tends to happen *after* the file has already been uploaded.

My solution? I built **[Markdowner](https://md.bardsec.com)**, a free web page that converts Word and PDF files to Markdown or plain text, reads text out of scanned documents and screenshots, and turns Markdown back into plain text, rich text, or HTML. The trick is that all of it happens in your browser. Your files are never uploaded, because there’s nowhere for them to go. There’s no server, no storage, and no account.

## What it does

Markdowner has three tabs, and each one handles a different direction of the “I need this text in a different shape” problem.

**Convert (Word and PDF to Markdown or text).** Drag and drop a .docx or PDF, use the file picker, or just paste. You get Markdown or plain text back with Preview, Copy, and Download buttons.

- **Word files** keep their headings (including Title and Subtitle styles), bold and italic, links, bulleted and numbered lists, and tables, which become Markdown tables. Images get dropped, but if an image has alt text, you’ll see `[Image: your alt text]` in its place. (Yet another reason to write alt text. You’re welcome, accessibility coordinators.)
- **PDFs** get their text extracted, with headings guessed from font size and lists guessed from bullet and number characters. I say “guessed” on purpose. PDFs don’t actually store structure; they store “put these letters at these coordinates.” Markdowner makes educated guesses, and they’re usually pretty good.

**Paste from Word or Google Docs.** This is the feature I use the most, and the one that took the longest to get right. You can copy formatted text straight out of Word, Google Docs, or a web page and paste it in to get Markdown back.

Here’s a fun fact I learned the hard way: when you copy a bulleted list from desktop Word, the clipboard doesn’t actually contain a list. It contains a stack of ordinary paragraphs, each with a typed bullet character and some Microsoft-specific styling that only Word understands. Markdowner rebuilds those into real nested lists, cleans out the Office markup, and keeps your tables. Google Docs hides bold and italic in inline styles instead, so Markdowner reads those too.

**OCR (scanned PDFs and images).** Got a scanned PDF, a photo of a handout, or a screenshot of an error message someone sent you instead of the actual text? The OCR tab reads the text out of it. Scanned PDFs get rendered page by page at about 300 DPI, you get progress for each page with a Cancel button, and Markdowner tells you how confident the OCR engine is in its reading. If confidence drops below 70%, it warns you to double-check the output. If you drop a PDF on the Convert tab and it turns out to be a scan with no actual text, Markdowner offers to run OCR on it with one click.

You can also paste a screenshot directly and it goes straight to OCR.

**From Markdown (AI answers to something useful).** This tab exists because of AI chat tools. When you click the Copy button on an AI chat’s answer, you usually get Markdown, and Markdown pasted into Outlook looks terrible. Paste it into this tab and get back:

- **Plain text**, with the Markdown symbols stripped out. Bullets become •, numbered lists and indentation stay intact, checklists become ☐ and ☑, tables become lined-up columns, and links keep their URL in parentheses.
- **Rich text**, which you can copy and paste into Word, Outlook, or Google Docs with headings, tables, and formatting intact.
- **HTML**, either as a clean snippet to copy or as a standalone .html page to download.

It converts as you type, so you can watch the asterisks disappear in real time. It’s oddly satisfying.

## Why “nothing gets uploaded” matters

I want to be careful here, because “your data is safe with us” is the most overused sentence on the internet. So here’s what’s actually going on under the hood.

Markdowner is a static website. There’s no backend server to send your files to. The conversion libraries (for Word, PDF, OCR, and Markdown) are all bundled with the site itself, so your browser downloads them from md.bardsec.com and then does all the work locally on your computer.

On top of that, the site sends a Content Security Policy that tells your browser to block any connection to any other website. Even if something in the page *tried* to send your document somewhere else, the browser would refuse. The only requests the page makes are to itself, to load its own library files. There are no cookies, no analytics, and no third-party scripts. I even had to turn off the analytics beacon that Cloudflare automatically adds to my other sites.

If you’re the skeptical type (and if you work in K-12 security, I hope you are), you can check this yourself. Open your browser’s developer tools, go to the Network tab, and convert a file. You’ll see the page load its own files and nothing else.

That said, Markdowner only protects you while the text is *in* Markdowner. If you convert a document full of student information to Markdown so you can paste it into a chatbot, the chatbot part is still an upload, and your district’s data privacy policy and student data agreements still apply. Markdowner keeps the conversion step private. It can’t make the next step private for you.

## Rough edges

Markdowner is a one-person, scratch-my-own-itch project, so here’s what it doesn’t do well (yet):

- **OCR is English-only and plain-text-only.** It also struggles with handwriting, blurry phone photos, and multi-column layouts. A clean scan works great. A photo of a whiteboard taken from across the room... less so.
- **Old .doc files aren’t supported.** If you’ve got Word 97–2003 files lying around (and in a school district, you absolutely do), open them in Word and re-save them as .docx first.
- **Complex PDFs can come out scrambled.** Multi-column layouts and tables in PDFs can end up out of order or flattened into plain text. Again, PDFs don’t know what a “column” is.
- **Password-protected PDFs don’t work.**
- **Raw HTML inside Markdown is shown as text**, not rendered, and images in Markdown become links to the image instead of the image itself. Both are on purpose, for security reasons. The page isn’t allowed to load images from other sites, and it refuses to render random HTML that came from who knows where.

## How to use it

There’s nothing to install. Go to [md.bardsec.com](https://md.bardsec.com) and drop a file in. It works in any modern browser, and it follows your device’s light or dark mode setting.

If it looks familiar, that’s because it shares a design with two of my other free tools, [KQL Workbench](https://kqlworkbench.bardsec.com/) and [Wazuh Workbench](https://wazuhworkbench.bardsec.com/).

Markdowner started because I got tired of uploading files to sketchy converter sites and then feeling bad about it. It’s turned into one of those tabs I just leave open all day. If you’re constantly shuffling text between Word, PDFs, AI chats, and email, it might earn a spot in your bookmarks too. And if you find a file it chokes on, let me know. I’d love to make it better.

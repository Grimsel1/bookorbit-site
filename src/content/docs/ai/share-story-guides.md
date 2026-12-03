---
title: "Sharing Story Guides"
description: "Use one story guide on every copy of a book, export guides to files, and import guides from another BookOrbit server."
---

Say a friend runs BookOrbit too, and has paid their AI provider to build a story guide for a long fantasy novel you are about to start. You own the same book. Building the guide again would cost about the same again, for a guide that says the same things.

Instead, your friend exports the guide to a file and you import it. BookOrbit checks that it fits your copy of the book, puts everything in the right place, and the guide is there. No AI is involved, so importing costs nothing and works on a server that has no AI provider at all.

Exporting and importing arrive with the next BookOrbit release, and are done in the web app. Imported guides show in the iPhone app without an app update. [Story Guides](/ai/story-guides) explains what a guide is and how to build one.

## Before you start

- **You have the permission.** **Build story guides** (`library_generate_story_guide`) covers exporting and importing too.
- **You have the book.** A guide file holds no text of the book. It is of use only next to a copy of the same book, in EPUB, KEPUB, MOBI or AZW format.
- **You trust whoever made it.** See [Trust and spoilers](#trust-and-spoilers).

## Your own copies share a guide by themselves

If you keep a book as an EPUB and as a MOBI, or have two editions of it, one guide is enough. BookOrbit compares the texts. When at least 95% of the book is the same, the guide shows on the other copy a little later, and its card says where it came from, for example "From another file of this book (EPUB)".

A copy that differs more, such as one with a chapter missing, gets an offer on its **Story guide** card instead. **Use it** takes the guide and leaves out what belongs to the missing part. **Not for this copy** turns it down.

Updating or rebuilding the guide refreshes it on every copy. Deleting it removes it from every copy, and the dialog says how many there are and lets you delete it from this copy alone.

## Export a guide

1. Open the book and choose **Export** from the menu of its **Story guide** card.
2. Leave **Include the fixes made for everyone** on to send the corrections along: hidden names, removed lines and the like. Switch it off to send the guide as it was built.
3. Select **Download**. You get a `.storyguide` file.

### What is in the file

| In the file | Not in the file |
|-------------|-----------------|
| The guide: names, descriptions, ties, chapter summaries | Any text of the book, beyond names and chapter titles |
| The book's title, authors, ISBNs, series and language | Your name, your server's address, or anyone's reading progress |
| Which AI models built it, and on which day | What it cost |
| Corrections made for everyone, if you include them | Who made them, and any reader's personal corrections |
| Numbers that mark places in the book, so that they can be found in another copy | |

The format is open and [documented](https://github.com/bookorbit/bookorbit/blob/main/docs/STORY_GUIDE_FILE.md), so other apps can read these files too.

### Export many at once

Select books in a list and choose **Export story guides** to get one ZIP with a file for each guide. Administrators also have **Export all** under **Jobs > Story guides**, which is a simple way to back them up. A guide whose book can no longer be read may be left out; the ZIP then holds a `skipped.txt` that names it.

## Import a guide

1. Open the book. Choose **Import** on its **Story guide** card: a button where there is no guide yet, and in the card's menu where there is one.
2. Drop the file or choose it.
3. Wait a few seconds while BookOrbit compares it with the book.

A guide that fits is added at once, and everyone who reads the book can use it. If your copy has only part of the book, BookOrbit says which chapters are missing and asks first.

The card then says when the guide was imported. It has no **Update**: an imported guide can only be rebuilt, which is a full build at full price.

### When the book already has a guide

Nothing is replaced without asking. The two guides are shown side by side: when they were built, with which models, how many people, places and ties each holds and, once you have read some of the book, how each one describes the people you have met.

Choose **Use the imported one** or **Keep the current one**. The guide that was replaced is kept for 30 days. Until then, **Put it back** in the card's menu changes back.

## Import many at once

**Jobs > Imported guides** takes any number of `.storyguide` files, or a ZIP of them. You do not say which file belongs to which book; each one finds its own.

Keep the tab open until all files are sent. After that you can leave the page: the server carries on, also after a restart, and a notification tells you when it is done. **Stop** ends it and keeps what was added.

The page sorts them into four groups:

| Group | What it holds |
|-------|---------------|
| **Needs you** | Books that already have a guide, or where the guide fits only part of your copy. **Choose one by one** takes you through them, one book after another. **Use all imported** and **Keep all current** decide for all of them. |
| **Waiting for the book** | Guides for books you do not have yet, or that BookOrbit did not recognise. |
| **Can't be used** | Files that were refused, each with the reason. |
| **Done** | Guides that were added, with **Put back** where one was replaced. |

### Guides that wait

A guide for a book you do not have is not lost. It waits, and is added when the book arrives in your library, usually within a few minutes of the scan.

To find the book, BookOrbit goes by its ISBN, by its title and author, and by its text once the book has been read for another reason. A book you do have can be missed when it is called something else in your library, for example "Resident Evil 0 - Zero Hour" instead of "Zero Hour". Select **Pick a book** on the waiting guide and choose it yourself. The guide is still compared with the text first, so nothing happens if it is the wrong book.

## Trust and spoilers

BookOrbit can tell that a guide fits a book. It cannot tell that what the guide says is true or well written: that is up to the AI that built it and the person who sent it. An imported guide is shown to everyone on your server who reads that book, so import from people you trust.

BookOrbit does check for one kind of spoiler. A line that names somebody before the book does is left out, and a guide with many such lines is refused. A line that gives something away without naming anybody new cannot be caught. If you come across one, put the earlier guide back or delete the imported one.

## When a file is refused

| What you see | What to do |
|--------------|------------|
| **This guide is for another book** | If the right book is in your library, its title is shown and **Import it there** moves the guide. Otherwise choose **Keep it until the book arrives**. |
| **This guide doesn't fit this copy** | It was made for an edition with a different text, for example an abridged one. Look for a guide for your edition. |
| **This copy holds more than one book** | Guides are for single books and cannot be used for a box set. |
| **A build is running for this book** | Try again when it has finished, or cancel the build. |
| **This guide gives too much away** | Too many of its lines name people too early. Ask for another one. |
| **This guide is in a language that isn't supported** | Story guides work for English and Spanish books. |
| **This file is damaged** | Ask for the file again. It may not have been copied in full. |
| **This isn't a story guide** | Choose a file that was exported from a story guide. |
| **This file needs a newer BookOrbit** | Update your server, then import it again. |
| **This book's file couldn't be read** | Check that the book opens, and that the drive it is on is connected. |

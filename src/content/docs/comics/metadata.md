---
title: "Comic Metadata"
description: "Where a comic's details come from, how to fetch them from ComicVine, and what BookOrbit writes back into your files."
---

Two issues of the same comic sit next to each other. One shows its title, its writer and the day it came out. The other shows its file name and nothing more. Nothing is wrong with either. The first file was tagged by a program before it reached you, and the second was not.

This page explains where the details come from, how to fill in what is missing, and how to keep what you have put right.

## Where the details come from

| Source | What it gives |
|--------|---------------|
| **Tags inside the file** | Whatever the program that tagged it knew. This comes first. |
| **The folder and file name** | The series, the number and the kind. [Volumes, Chapters & Issues](/comics/numbering#how-a-path-is-read) shows how they are read. |
| **ComicVine and other sources** | Title, description, cover, credits and more, when you ask for them |
| **You** | Anything, in **Edit Metadata** |

A comic without any tags is called after its file name.

:::caution
What you type in is not protected until you lock it. If another program changes the file, the next scan reads its tags again and puts them in place of yours. Select the lock beside a field to keep it.
:::

## What is read from a ComicInfo.xml

Most tagged comics carry their details in a file called `ComicInfo.xml`, packed in with the pages. ComicTagger, Mylar and many download tools write one. It has to lie at the top of the archive; one inside a folder is not read.

| Tag | What it becomes |
|-----|-----------------|
| `Title`, `Summary`, `Publisher`, `LanguageISO` | Title, description, publisher, language |
| `Series`, `Number`, `Count` | The series, the number, and how many there are |
| `Year`, `Month`, `Day` | The date, or only the year if one of the others is missing |
| `Writer` | The authors |
| `Penciller`, `Inker`, `Colorist`, `Letterer`, `CoverArtist` | [Comic Details](#edit-the-credits) |
| `Characters`, `Teams`, `Locations`, `StoryArc` | [Comic Details](#edit-the-credits) |
| `Genre`, `Tags` | Genres and tags |
| `Web` | The comic's ID on ComicVine, which makes later searches exact |

Three tags do less than their names suggest:

- **`Volume` does not sort anything.** It ends up in **Comic Details**. Many programs write the year a series began into it, and nobody wants volume 2016. Which start an issue belongs to comes from its folder, as [When a series starts again at #1](/comics/numbering#when-a-series-starts-again-at-1) explains.
- **`Manga` does not turn the pages around.** Set the [reading direction](/comics/reading#set-it-up-for-what-you-read) yourself.
- **`AgeRating` does not hide a comic from anyone.** To keep comics from someone, use a library they cannot open, or restrict their account by tag or genre. [Users](/users) covers both.

Other tags are ignored. They stay in the file.

If you tag your files after BookOrbit has read them, select **Scan** on the library. It picks up every file that changed. For a single comic, open **Edit Metadata** and select **Load from file**.

## Fetch details from ComicVine

[ComicVine](https://comicvine.gamespot.com) is a database of western comics. BookOrbit can fetch from it, but not until you have done two things.

1. **Switch it on.** Get a free API key from ComicVine. In BookOrbit, open **Settings > Metadata > Providers**, find **ComicVine** on the **Built-in** tab, enter the key and turn it on.
2. **Add it to the field rules.** Open **Settings > Metadata > Field Rules** and add ComicVine to the fields it should fill, such as title, description, authors, series and cover. Without this, only the search you start by hand uses it.

<img src="/images/comics/comicvine-provider.webp" alt="ComicVine in the list of providers, with a box for the API key and a note that the key is free" class="img-lg img-bordered" />

Field rules can differ between libraries, so you can put ComicVine first for your comics and leave it out for your novels. [Metadata](/metadata#field-rules) explains them.

**For one comic**, open **Edit Metadata** and select **Search**. It works best when the series and the number are already filled in. Pick the right issue from the list, check what would change, and save.

**For many**, select them in the library and choose **Refresh metadata**. This takes the best match by itself.

ComicVine gives the title, description, cover, date, publisher, writers and all the credits, the series and the number. It does not give genres, a language or a page count, and it does not set the **Kind**.

### If nothing is found

| What is going on | What to do |
|------------------|------------|
| ComicVine is on, but a refresh changes nothing | It is missing from the field rules. |
| Several series have the same name and an issue with that number | Put the year the series began in its name, such as `Batman (2016)`. |
| The comic has no series or no number | Fix [the folder or the file name](/comics/library-setup) first, then try again. |
| It stops working after a lot of comics | ComicVine allows a limited number of requests an hour. BookOrbit waits and goes on later. |

If the automatic match fails for one issue, use **Search** and pick it yourself. BookOrbit remembers the match, so later refreshes find the same issue.

## Details for manga

None of the sources built into BookOrbit is made for manga. There is a ready-made one to add: **MangaBaka** covers manga, manhwa, manhua and light novels. It runs as a small container beside BookOrbit. **Settings > Metadata > Providers** lists it on the **External** tab, and the [provider guide](https://github.com/bookorbit/bookorbit/blob/main/docs/METADATA_PROVIDERS.md) goes through the steps.

It finds a volume by the number in the book's title, so a title like `Berserk Vol. 3` helps.

## Edit the credits

On a CBZ, CBR or CB7, **Edit Metadata** has a section called **Comic Details**:

<img src="/images/comics/comic-details.webp" alt="The Comic Details section with issue number, volume, story arcs, pencillers, inkers, colorists, letterers, cover artists, characters, teams and locations" class="img-md img-bordered" />

The writer is not here, because writers are the book's authors. **Issue Number** and **Volume** describe the printed comic. They do not change the order of the series.

These credits are kept with the book and written back to the file, but little else uses them so far. The book page does not show them. The only one you can filter by is **Story Arc**, in a library or a [Smart Scope](/smart-scopes). To find comics by artist or character, add those as tags as well.

## Change the cover

The cover is the first page of the file. To use another picture, open **Edit Metadata** and choose an image, give its address, or select **Find cover online**. You cannot pick a different page from the file. Lock the cover afterwards if you use **Refresh metadata** often.

## Write your changes into the files

Your edits live in BookOrbit. If you also read the files with other programs, BookOrbit can write the details into each file's `ComicInfo.xml`.

This is off by default. Open **Edit library** from the library's `...` menu, go to **File updates** and turn on two things: **Write metadata to files**, and **Comic archives (CBX)** in the list below it.

<img src="/images/comics/file-updates-comics.webp" alt="The File updates section with Write metadata to files and Comic archives (CBX) turned on, and a size limit of 500 MB" class="img-lg img-bordered" />

| Question | Answer |
|----------|--------|
| Which files? | CBZ and CB7. A CBR is never changed. |
| How large? | Up to 500 MB, unless you change the limit. Larger files are skipped. |
| When? | When you save a book's details. For the comics you already have, choose **Sync metadata to files** in the library's `...` menu. |
| What is left out? | The cover, the **Kind**, and how many books the series has |

:::caution
In BookOrbit v3.11.0, writing to a comic also removes a few tags that BookOrbit does not fill in itself, such as a page count, a rating or a barcode from another program. The next release keeps them. If those tags matter to you, wait for it before you turn this on.
:::

## Let BookOrbit name the files

When you upload comics or file them from the [Library Dock](/book-dock), BookOrbit gives them a place and a name. The pattern it starts with is made for ebooks: a folder per author, then the series. For a library with **Series folders**, give the library a pattern of its own, so that the files it adds look like the ones you already have.

Open **Settings > File Naming**, add an override for your comic library and enter one of these:

| You add | Pattern | Result |
|---------|---------|--------|
| **Issues** | `<{series}/><{series} Issue {seriesIndex}\|{title}>< ({year})>` | `Saga/Saga Issue 07 (2012).cbz` |
| **Volumes** | `<{series}/><{series} v{seriesIndex}\|{title}>` | `Berserk/Berserk v03.cbz` |

Write `Issue`, not `#`: patterns cannot contain that sign. Use one library for issues and another for volumes, because a pattern cannot tell them apart.

From the next release, `{volume}` stands for the volume that an issue or a chapter belongs to. It is left out where there is none:

| You add | Pattern | Result |
|---------|---------|--------|
| **Issues with several starts** | `<{series}/><Volume {volume}/><{series} Issue {seriesIndex}\|{title}>< ({year})>` | `Daredevil/Volume 02/Daredevil Issue 01 (1998).cbz` |
| **Volumes, and chapters that belong to one** | `<{series}/><{series} v{volume} c{seriesIndex}\|{series} v{seriesIndex}\|{title}>` | `Berserk/Berserk v03 c12.cbz` |

Do not use the last one for chapters without a volume. Chapter 364 would be filed as volume 364.

A new pattern does not touch files that are already there. To rename those, turn on **Rename files after metadata changes** for the library, then use **Tools > Bulk Rename**, which shows every new name before anything moves.

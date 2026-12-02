---
title: "Comic Fixes & Limits"
description: "What to do when a series is in the wrong place, pages are missing or a comic will not open, and what BookOrbit cannot do with comics yet."
---

Most trouble with comics comes from a folder name, and most of it is gone after a rename and a scan. Find what you see in the headings below.

Renaming is safe. BookOrbit recognises the file under its new name, so your place and your notes stay with it. Only a title, series or number that you typed in is replaced, unless you locked it. [Rename, then scan](/comics/library-setup#rename-then-scan) describes the steps.

## Series and details

### A whole series shows up as one book

The library was created with **Folder as Book**, which makes one book of every folder. This cannot be changed later. Create the library again with **Series folders**; [Setting Up a Comic Library](/comics/library-setup#choose-series-folders) says what is lost and what is kept.

### Comics have no series, or all of them are in one called "Comics"

BookOrbit names a series after the folder a file lies in. Files at the top of the library have no such folder, and several series in one folder become one. Give every series a folder of its own.

If the folders are right and the series are still missing, the library may have **File as Book** without **Folders are series**. [Use it on a library you already have](/comics/library-setup#use-it-on-a-library-you-already-have) has the three steps.

### One series appears twice

| What you find | What to do |
|---------------|------------|
| The folders have different names, such as `Batman` and `Batman (2016)` | Use the same name, if it is one series. |
| A volume folder repeats the series, such as `Akira/Akira Vol. 01` | Rename it to `Vol. 01`. |
| A folder for collected books lies inside, such as `Akira/Omnibus` | Move its files up. |
| Some files are tagged with another name | See the next heading. |

### The wrong series name keeps coming back

The name is in the tags inside the file, and those come before the folder. Correct the tags with the program that wrote them, or let the folders win: in the library's **Metadata** section, move **Regex** above **Tags in the book file**. For a single book, type the right name in **Edit Metadata** and lock the row.

### Books are in the wrong order

| What you see | Why | What to do |
|--------------|-----|------------|
| Every #1 comes before the first #2 | The series starts again at #1, and the folders do not say so clearly. | [Name the folders](/comics/numbering#when-a-series-starts-again-at-1) `Name v1 (1987)`, `Name v2 (2001)`. |
| Volumes and chapters are mixed | The file names have plain numbers. | Put `v` or `c` [in front of the number](/comics/numbering#volume-chapter-issue-or-none). |
| A special comes before #1 | BookOrbit v3.11.0 does that in a series of issues. | [Move it](/comics/numbering#specials-annuals-and-0), or wait for the next release. |
| An annual sits next to issue 2 | `Annual 002` was read as number 2. | Put it in an `Annuals` folder. |

### It says books are missing that are not, or misses real gaps

BookOrbit goes by the numbers it read. If it calls for a chapter you own, open that book and check its number first. [Gaps](/comics/numbering#gaps) lists the cases where it stays quiet, such as a series with a #0. If a total is too high, correct it in the **of** box.

### Details you typed in are gone

The file was renamed, or another program changed it, and BookOrbit read it again. Lock the fields you want to keep. [Where the details come from](/comics/metadata#where-the-details-come-from) explains the order.

### ComicVine finds nothing

It searches by series and number, so those have to be right first. [If nothing is found](/comics/metadata#if-nothing-is-found) goes through the other reasons.

## Reading

### Manga pages go the wrong way

Open the reader's settings and set **Reading direction** to **R to L**. To make this the start for every comic, set it under **Settings > Reader > Comics**.

### Two pages never appear, or the pairs are wrong

Two pages need **Paged** mode and a window at least 900 pixels wide. If a double page is split over two screens, set **Spread alignment** to **Shifted**. [Show two pages side by side](/comics/reading#show-two-pages-side-by-side) has pictures.

### A webtoon is a thin line in the middle

**Fit mode** is on **Page Fit**, which shrinks each tall picture to the height of the window. Choose **Page Width**.

### Pages are missing or out of order

| What you see | Why | What to do |
|--------------|-----|------------|
| Some pages are missing | They are in a format the reader does not show. It shows JPG, PNG, WebP, GIF, BMP and AVIF, but not JPEG XL, TIFF or HEIC. | Convert them and pack the comic again. |
| Chapters are shuffled together in a CB7 | In a CB7, pages are ordered by file name before folder. | Pack it as CBZ, or give the pages names that run on. |
| The comic is empty | It is an archive with other archives inside. | Unpack the outer one. |

### A comic does not open

The reader says **Could not open this document** or **This page could not be loaded** when the file is damaged or protected with a password. BookOrbit cannot ask for a password. Try the file in another program. If it opens there, pack the pages again as CBZ.

### The cover is missing

The cover is the first page. There is none if that page is an AVIF picture, or if you uploaded a CBR or CB7 larger than 128 MB, because those are not opened during an upload. For a large one, open the book and select **Regenerate Cover**. For AVIF, choose a cover by hand in **Edit Metadata**.

## Adding files

### A file is not imported

BookOrbit imports CBZ, CBR and CB7. CBT files, plain ZIP and RAR files, and folders of loose pictures are left out. A ZIP of pages only needs its ending changed to `.cbz`.

If the ending is right, look at **Import** in the library's **Scanning** section. With **Only these**, every format that is not ticked is skipped.

### An upload is refused

| Message | What to do |
|---------|------------|
| **File contents do not match the .cbz format** | Usually the file is a RAR with the wrong ending. Change it to `.cbr`. |
| **This library does not allow .cbr files** | Tick the format under **Import** in the library's settings. |
| **File exceeds the ... limit** | The limit is 4,096 MB, or lower if an administrator set it so. Files copied straight into the library folder have no limit. |
| **Rejected as too large before it reached BookOrbit** | The limit is in your reverse proxy. Raise it there. |

### The Library Dock says an issue is already in the library

It compares titles and authors, not issue numbers. Two issues of the same comic by the same writer look alike if they have the same title. Select **Keep both**.

## Other devices

### Comics do not appear on a Kobo

A Kobo gets EPUB files from BookOrbit. CBZ, CBR and CB7 are left out, without a message, even if the collection they are in is set to sync. With [KOReader](/koreader) installed on the Kobo, you can read CBZ and CBR.

### KOReader says "No supported format"

The book is a CB7, which KOReader does not open. Pack it as CBZ.

## Not possible today

To save you the search, these do not exist in BookOrbit at the moment:

- a switch that marks a library or a series as manga, or a reading direction for a whole series
- setting the reading direction from the file
- reading lists, such as CBL files, and story arcs in reading order
- showing which chapters a collected volume contains
- age ratings
- browsing by artist, character or team
- picking another page of the file as the cover
- highlights and bookmarks in comics, and page notes in the phone apps
- story guides, read-aloud and text-to-speech for comics
- converting comics for a Kobo
- streaming single pages over OPDS

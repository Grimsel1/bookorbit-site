---
title: "Volumes, Chapters & Issues"
description: "How BookOrbit orders a series that mixes volumes, chapters and issues, what it calls a gap, and how to correct a number."
---

A manga often sits on disk in two shapes: the older part as collected volumes, the newest part as loose chapters. A western comic starts again at #1 every few years. Both are normal, and both break a simple 1, 2, 3. Chapter 4 is not the book after volume 3, and the third #1 in a folder is not a duplicate.

BookOrbit handles this by keeping up to three things about each book's place in a series, where most books need only the last one:

- its **kind**: a volume, a chapter, an issue, or nothing in particular
- the **volume it belongs to**, for a chapter or an issue
- its **number**

It reads all three from the folder and file name, so a tidy folder needs no work here. This page explains what it reads, so you can tell why a series is in the order it is.

## How a path is read

<img src="/images/comics/path-anatomy.webp" alt="Two example paths with their parts labelled: Little Nemo v2 (1906), number 003, is shown as v2 #3, and Pepper & Carrot c030 is shown as chapter 30" class="img-lg img-bordered" />

This works in a library with **Series folders** or **Folders are series** turned on. [Setting Up a Comic Library](/comics/library-setup) covers that part, including which folder names the series.

## Volume, chapter, issue or none

The letters or sign in front of the number decide the kind:

| Kind | Written as | Shown as |
|------|------------|----------|
| **Volume** | `v01`, `Vol. 1`, `Volume 1`, `T01`, `Tome 1`, `第1巻`, `1권` | Vol. 1 |
| **Chapter** | `c084`, `Ch. 84`, `Chapter 84`, `第84話`, `84화` | Ch. 84 |
| **Issue** | `#12`, `Issue 12`, `No. 12` | #12 |
| **None** | `012`, `Book 12`, `Part 12` | #12 |

**None** is not a mistake. If a series holds only issues, or only volumes, plain numbers put it in order and nothing else is needed. The kind matters once a series mixes them. Books without a kind are then sorted with the volumes, and the Series page counts them as volumes.

Some names carry two numbers. `One Piece v03 c012` is chapter 12, and BookOrbit remembers that it belongs to volume 3. `Saga v2 008` is issue 8 of volume 2.

## The order of a series

Volumes come first, then chapters or issues:

<img src="/images/comics/series-volumes-chapters.webp" alt="The Pepper & Carrot series page with volumes 1 to 4 followed by chapters 30 to 35, and the All, Volumes and Chapters tabs above them" class="img-lg img-bordered" />

The tabs above the books appear only in a series that has both, and show one kind at a time.

In full, the order is:

1. Volumes and books without a kind, by number.
2. Chapters and issues that belong to a volume: all of volume 1, then all of volume 2.
3. Chapters and issues that belong to no volume, by number.
4. Books with neither a kind nor a number, such as [specials](#specials-annuals-and-0).

The series page always shows this order. In a library, you have to ask for it: open the sort menu, choose **Series**, then select **Then by…** and choose **Series #**. With **Series** alone, the books of one series are in no particular order.

Decimals keep their place, so chapter 10.5 sits between 10 and 11. Zeros in front do not matter: `1`, `01` and `001` are the same number. Put them in anyway if you use other programs, because many sort by name.

:::tip
Give every chapter its volume, or give it to none of them. With `Akira v02 c010` beside `Akira c001`, chapter 10 comes first, because chapters that name a volume are read before those that do not.
:::

### What opens next

**Next in series** in the reader, and **Up Next in Series** on the dashboard, follow this order but stay with the kind you are reading. After volume 4 comes volume 5. If you have no volume 5, BookOrbit does not jump to chapter 30, because it cannot know which chapters volume 4 contained.

Issues go on from one start to the next: after the last issue of volume 1 comes #1 of volume 2. After your last volume, chapter or issue, the reader offers the specials. The dashboard leaves those out, because they have no number.

## When a series starts again at #1

Comics restart. The folder holds a #1 from 1905 and another from 1906, and without help BookOrbit would show every #1 before the first #2. There are two good ways to arrange this.

**As one series**, with a folder for each start inside it:

```
Little Nemo/
  Little Nemo v1 (1905)/
    Little Nemo 001 (1905).cbz          v1 #1
    Little Nemo 002 (1905).cbz          v1 #2
  Little Nemo v2 (1906)/
    Little Nemo 001 (1906).cbz          v2 #1
```

<img src="/images/comics/series-two-runs.webp" alt="The Little Nemo series page with v1 #1 to v1 #6 followed by v2 #1 to v2 #4 and a Christmas special" class="img-lg img-bordered" />

**As separate series**, with the year in the folder name:

```
Little Nemo (1905)/
  Little Nemo 001 (1905).cbz            #1
Little Nemo (1906)/
  Little Nemo 001 (1906).cbz            #1
```

Choose the first if you read straight through, because the reader then carries you from one start to the next. Choose the second if you think of them as different comics, or if your files already come this way. Mylar names folders like this.

For the first way, the folder name has to give the volume in a form BookOrbit can be sure about:

| Folder inside the series | File | Read as |
|--------------------------|------|---------|
| `Little Nemo v2 (1906)` | `Little Nemo 001` | v2 #1 |
| `Volume 2 (1906)` | `Little Nemo 001` | v2 #1 |
| `Volume 2` | `Little Nemo #1` | v2 #1 |
| `Volume 2` | `Little Nemo 001` | #1, no volume |
| `1906` | `Little Nemo 001` | #1, no volume |

The fourth row is the one that surprises people. A folder called `Volume 2` with a plain number inside is also how many people store volume 2 of a manga. The year in the folder, or the `#` in the file name, settles it.

## Specials, annuals and #0

Put specials in a folder called `Specials`, `Annuals`, `Extras`, `Bonus` or `One-Shots` inside the series folder. They join the series without a number and never take an issue's place.

An annual lying among the issues does take one: `Batman Annual 002` is read as number 2 and lands beside issue 2.

A special without a number comes last in its series, after the last volume, chapter or issue. To put one somewhere else, open **Edit Metadata**, set its **Kind** to **Issue** and say where it belongs:

| Vol. | # | Where the special goes |
|------|---|------------------------|
| `1` | empty | After the last issue of volume 1 |
| `1` | `4.5` | Between issues 4 and 5 of volume 1 |

Lock the row afterwards, so the folder does not change it back. [Correct a number by hand](#correct-a-number-by-hand) shows the fields.

:::note
BookOrbit v3.11.0 still shows such a special **first** in a series of issues, before v1 #1. It moves to the end with the next release. Until then, set its **Kind** to **Issue** and leave **Vol.** and **#** empty, and it comes last.
:::

A `000` or `#0` is an ordinary number and comes before 1. It also switches off the search for gaps in that line of numbers, as the next part explains.

## Gaps

BookOrbit points out numbers that seem to be missing. The series page lists them as **Possible gaps**:

<img src="/images/comics/possible-gaps.webp" alt="Possible gaps on the Little Nemo series page, naming issue 5 of volume 1" class="img-lg img-bordered" />

On the **Series** page, missing books are named in red under the covers, and the bar above them shows where the hole is. To see only series with gaps, open **Status** and choose **Gaps**.

<img src="/images/comics/series-card-gaps.webp" alt="A series card with a bar of ten books with a red segment in fifth place, and the text missing v1 #5" class="img-sm img-bordered" />

In a [Smart Scope](/smart-scopes), the rule **Series Status** with **has gaps** finds the books of those series.

A gap is a hole between two numbers you have. If you own chapters 30, 31, 32, 34 and 35, chapter 33 is missing. Chapters 1 to 29 are not, because BookOrbit cannot tell a hole from a place you chose to start.

Volumes, chapters, and each restart of an issue count are checked separately, so a series with volumes 1 to 4 and chapters 30 to 35 is not missing 25 books.

BookOrbit stays quiet when it would have to guess:

- The series has only one numbered book.
- The lowest number is 0.
- The only holes are decimals, such as a missing 10.5.

### Tell it how many there are

If BookOrbit knows how many volumes a series has, it also names the ones before your first and after your last. It takes that total from three places:

- the `Count` tag in a `ComicInfo.xml`
- a metadata provider, when you fetch details
- you, in the **of** box beside the series number in **Edit Metadata**

When sources disagree, the larger number is used. If a total is too high, type the right one.

The total belongs to the series, so you enter it on one book, and everyone on the server sees the result.

A total is left out when it cannot be right or cannot be applied:

- It counts volumes and books without a kind. Chapters and issues ignore it.
- Every one of those books needs a whole number. An unnumbered special among the volumes switches the total off.
- No book may be numbered above the total.

## Correct a number by hand

Open the book, select **Edit Metadata** and look for the **Series** row:

<img src="/images/comics/editor-series-row.webp" alt="The Series row in Edit Metadata with the series Little Nemo, the kind Issue, volume 2, number 1 and an empty of box" class="img-md img-bordered" />

From left to right, under the series name:

| Box | What to enter |
|-----|---------------|
| **Kind** | Volume, Chapter, Issue or None |
| **Vol.** | The volume a chapter or issue belongs to. Shown only for those two. |
| **#** | The book's own number |
| **of** | How many volumes the series has, if you know |

Then select the lock at the end of the row. Without it, your correction lasts until the file is renamed, another program changes it, or someone uses **Apply rules to existing books**. One lock covers the whole row.

Three things to know before you start on a long series:

- **Renaming is quicker.** The editor for several books at once has no **Kind**. If forty chapters came out as volumes, put a `c` in front of the numbers in the file names and scan.
- **Issue number** and **Volume** under **Comic Details** are something else. They describe the printed comic and do not change the order.
- **A tagged file can disagree with its name.** If its `ComicInfo.xml` gives a different number, that number is used, and the kind in the file name is dropped along with the number it came from.

:::note
Kinds, volumes for issues, and gaps in chapters and issues need BookOrbit v3.11.0 or later. Books that were in the library before that update were given their kind when it was installed.
:::

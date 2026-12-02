---
title: "Setting Up a Comic Library"
description: "Pick the layout that keeps one book per issue, name folders and files so every series comes out right, and fix a library that did not."
---

Say you have a folder of comics sorted the way most people sort them: one folder per series, one file per issue. BookOrbit can read that as it stands. Each file becomes a book, each folder becomes a series, and the number in the file name puts the book in its place.

It has to be told once, though, when you create the library. The choice it suggests first is made for ebooks and audiobooks, and it turns a folder with sixty issues into one book with sixty files.

## Choose Series folders

When you create the library, the **Scanning** section asks **How files become books**. For comics and manga, pick **Series folders**.

<img src="/images/comics/scanning-series-folders.webp" alt="How files become books in the New library sheet, with Folder as Book marked Recommended, File as Book, and Series folders selected" class="img-lg img-bordered" />

Here is what each choice makes of a folder called `Little Nemo` that holds six issues:

| Choice | What you get |
|--------|--------------|
| **Folder as Book** | One book called after the first file, holding all six |
| **File as Book** | Six books, in a series only if the files name one themselves |
| **Series folders** | Six books, in order, in the series Little Nemo |

**Folder as Book** carries the **Recommended** label because it suits an ebook with its cover and its audiobook in one folder. This is what it does to a comic series:

<img src="/images/comics/whole-series-one-book.webp" alt="A library with a whole comic series shown as a single book, made with Folder as Book" class="img-lg img-bordered" />

:::caution
This is the one setting you cannot change later. A folder can belong to only one library, so starting over means deleting the library and creating it again. That removes its reading progress, bookmarks and notes. Your files stay where they are. Look at the first few series before anyone starts reading.
:::

## Create the library

You need permission to manage libraries. [Creating a Library](/creating-a-library) explains every section of the sheet; these are the ones that matter for comics.

1. Open **Settings > Libraries** and select **Add library**.
2. Under **Library**, enter a name and pick an icon. Leave the grid shape on **Tall cells**.
3. Under **Folders**, add the folder that holds your series folders, such as `/books/Comics`. Do not add a single series folder, because files at the top of a library belong to no series.
4. Under **Scanning**, pick **Series folders**. **Folders are series** appears below it, already on.
5. Still under **Scanning**, go to **Import**, choose **Only these** and tick **CBZ**, **CBR** and **CB7**. This step is optional. It keeps stray PDFs and text files out, so skip it if some of your comics are PDFs.
6. Under **Access**, choose who may see the library. Until you do, only superusers can.
7. Select **Create library**. The first scan starts right away.

:::tip
With a large collection, try it on a copy of two or three series first. Nobody has read anything yet, so a test library can be deleted without losing a thing.
:::

## Arrange the folders

The library in this guide looks like this. The right side shows what BookOrbit makes of each file.

```
Comics/
  Little Nemo/
    Little Nemo v1 (1905)/
      Little Nemo 001 (1905).cbz        Little Nemo, v1 #1
      Little Nemo 002 (1905).cbz        Little Nemo, v1 #2
    Little Nemo v2 (1906)/
      Little Nemo 001 (1906).cbz        Little Nemo, v2 #1
  Pepper & Carrot/
    Pepper & Carrot v01.cbz             Pepper & Carrot, Vol. 1
    Pepper & Carrot v02.cbz             Pepper & Carrot, Vol. 2
    Pepper & Carrot c030.cbz            Pepper & Carrot, Ch. 30
```

Most collections need less than that. A folder per series with numbered files in it is enough:

```
Comics/
  Saga/
    Saga 001.cbz
    Saga 002.cbz
```

### The folder names the series

BookOrbit uses the folder the file sits in. Anything above it is ignored, so folders for publishers, genres or languages are fine: `Comics/Image/Saga/Saga 001.cbz` belongs to Saga.

| Folder name | What happens |
|-------------|--------------|
| `Batman (2011)` and `Batman (2016)` | Two series. A year in parentheses stays in the name. |
| `One Piece [Digital]`, `One Piece {Viz}`, `[Group] One Piece` | One series, One Piece. Square and curly brackets are left out. |
| `Volume 05 (2005)`, `Part 1`, `Season 2`, `1986` | Skipped. The folder above names the series. |
| `Specials`, `Annuals`, `Extras`, `Bonus`, `One-Shots` | The files join the series above, without a number. |

When a series starts again at #1, you can keep each start as its own series or keep them together as one. [Volumes, Chapters & Issues](/comics/numbering#when-a-series-starts-again-at-1) shows both.

### The file name gives the number

Write the number at the end, or in front of a dash. `Saga 001`, `Saga #1`, `Saga v01`, `Saga c001` and `001 - Title` all work, and so do `Saga 001 (2012) (Digital)` and `Saga 001 (of 54)`.

How you write it also says whether the file is a volume, a chapter or an issue. That decides the order in a series that holds more than one of them. The [full list of markers](/comics/numbering#volume-chapter-issue-or-none) is on the next page.

### Tags inside the file come first

Many comics carry a `ComicInfo.xml` file with their details, written by a tagging program such as ComicTagger or Mylar. BookOrbit reads it, and where it names a series or a number, that is used instead of the folder and file name.

There is one exception, and it is the case people meet most: a file tagged `Batman` inside the folder `Batman (2016)` joins Batman (2016), since the folder says the same thing more precisely.

To let folders win every time, open the library's **Metadata** section and move **Regex** above **Tags in the book file**.

## Check the first scan

Open **Series** in the sidebar. Every folder should be there, with the number of books you expect.

<img src="/images/comics/series-list.webp" alt="The Series page with Little Nemo and Pepper & Carrot, each showing its covers, how many books it holds and what is missing" class="img-lg img-bordered" />

| What you see | What to change |
|--------------|----------------|
| A series called `Comics` or after a publisher | Several series lie loose in that folder. Give each its own folder. |
| A series called `Omnibus` or `Collector's Edition` | That folder sits inside a series folder and was taken as a series itself. Move its files up, or rename it to what you want the series to be called. |
| A series called `Akira Vol. 01` | A volume folder that repeats the series name. Rename it to `Vol. 01`, or move the file up. |
| Two books at the same place | Often an annual lying beside the issues. Move it into an `Annuals` folder inside the series folder. |
| Two series mixed into one | Two folders have the same name, such as `Marvel/Batman` and `DC/Batman`. Add the year: `Batman (2016)`. |
| A book without a series | The file lies at the top of the library. Put it in a folder. |
| Missing books | BookOrbit opens CBZ, CBR and CB7. CBT files and folders of loose images are not imported; pack them as CBZ. |

### Rename, then scan

The way to fix a series is to fix its folder. Rename or move files as you like, then select **Scan** on the library. BookOrbit recognises the same file under its new name, so the book keeps its reading progress and notes, and takes the series and number from the new path.

The new path also replaces a title, series or number that you typed in yourself. To keep those, select the lock beside the field in **Edit Metadata** before you rename.

### Test a name first

If you are not sure what a name will turn into, ask before you rename four hundred files. In the library's **Metadata** section, select **Configure** next to **Regex**, type a path into the preview and read the result.

<img src="/images/library-file-structure/folders-are-series-preview.webp" alt="Regex preview for a manga chapter path, matching the series Spice and Wolf with series number 11" class="img-lg img-bordered" />

## Use it on a library you already have

Open **Settings > Libraries**, then **Edit library** from the library's `...` menu. Under **Scanning**, the sheet shows how files become books.

**If it says File as Book**, you can have series folders without starting over:

<img src="/images/library-file-structure/series-folders-existing-library.webp" alt="Scanning section of an existing File as Book library with the Series card and Folders are series turned on" class="img-lg img-bordered" />

1. Turn on **Folders are series** and select **Save changes**.
2. Open **Edit library** again and go to **Metadata**.
3. Select **Apply rules to existing books**.

<img src="/images/library-file-structure/apply-rules-existing-books.webp" alt="Book details come from list with the Apply rules to existing books button and a summary of the books processed" class="img-lg img-bordered" />

Step 3 is needed because a scan only reads files that changed. It updates the series, the number and whether a book is a volume, chapter or issue. Titles, descriptions and everything else stay, and so do locked fields. A series number you set by hand without locking it is replaced.

**If it says Folder as Book**, the folders cannot name series there. The library has to be deleted and created again with **Series folders**; the caution at the top of this page says what that costs.

## Come from Komga, Kavita or Mylar

Point BookOrbit at the same folders. **Series folders** is the layout Komga and Kavita use, and Mylar's `Series (Year)` folders work too. BookOrbit does not change your files unless you turn that on under **File updates**, so another program can go on reading the same folders.

The files and the `ComicInfo.xml` inside them carry over. What the other program keeps in its own database does not: reading progress, collections, reading lists and ratings.

## One folder per issue

You may have read that each comic needs its own folder. It does not. **Folder as Book** needs that layout, and it has a use: a cover image or an OPF file can lie beside the issue and be picked up.

```
Comics/
  The Sandman/
    The Sandman 001/
      The Sandman 001.cbz
      cover.jpg
    The Sandman 002/
      The Sandman 002.cbz
```

The price is that the folders no longer name the series. Issues belong to one only if their `ComicInfo.xml` says so, or if you set it in **Edit Metadata**.

:::note
**Series folders** and **Apply rules to existing books** need BookOrbit v3.6.0 or later. Telling volumes, chapters and issues apart needs v3.11.0.
:::

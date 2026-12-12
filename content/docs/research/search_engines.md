---
title: 12. Search the Modern Web and Search Engines
weight: 50
---


# 12. Search the Modern Web and Search Engines

Many references to Quake modifications still survive on the modern web. Old websites have been copied, files have been mirrored, personal pages have been resurrected and historical discussions have been republished.

General-purpose search engines can help locate these resources using the information gathered during your earlier research.

Every discovery provides new search terms. A developer's name might lead to a personal website, while a recovered filename might reveal another copy of a missing release or a previously unknown distribution location.

## Search Multiple Search Engines

Different search engines use different indexes and ranking systems. A search that produces no useful results on Google may reveal valuable material on another engine.

Start with several general-purpose search engines:

- [Google](https://www.google.com/)\
    `https://www.google.com/`
- [Yandex](https://yandex.com/)\
    `https://yandex.com/`
- [DuckDuckGo](https://duckduckgo.com/)\
    `https://duckduckgo.com/`

Try important search terms across several engines rather than relying on a single set of results.

## Search the Modification and Related Names

Begin with the names recorded in `research/history.md` and `research/notes.txt`. Search the modification's official name, alternative spellings, abbreviations, earlier titles and development team names.

Also search for related project names, development teams and known aliases. A modification might have been renamed during development or distributed under a different name by a third-party website.

### Search developer names

Search developer names and aliases to locate personal websites, related projects and files distributed under different usernames.

Try combinations such as:

```
"Developer Name" Quake
"Developer Name" Action Quake
"developer_username" Quake mod
"developer_username" download
```

Results may reveal project pages, interviews, community profiles, old download directories and alternative mirrors.

Search for personal website domains and email addresses discovered in earlier research.

Treat identity matches carefully. A similar name or username does not automatically establish that two references concern the same person.

## Search Every Known Filename

By this stage, your research may have uncovered dozens or hundreds of filenames from historical announcements, Usenet discussions and recovered releases. Search engines provide another opportunity to locate references to these files or surviving copies.

Search each known archive filename, including alternatives discovered in historical references. Also search distinctive filenames found inside recovered releases.

Do not assume that a file is still available simply because you have found its name in an old announcement. Search engines might reveal another website hosting a copy, a file listing on a mirror or a reference to a different distribution location.

### Search exact filenames

Search filenames both with and without quotation marks. Quoted searches can reduce irrelevant results, while unquoted searches may reveal matches when punctuation or filename formatting differs.

Also try searching without quotation marks, particularly if the filename contains punctuation or if search engines interpret it differently.

Try variations when necessary:

```
"action15.zip"
action15.zip
"action_15.zip"
"actionquake15.zip"
```

### Search filenames inside recovered releases

Search distinctive filenames from inside recovered archives, including readmes, maps, configuration files and models.

For example:

```
"shadowarena_readme.txt"
"arena_final.bsp"
"shadow_player.mdl"
```

These searches can find copies of a release that were renamed or extracted before being distributed.

## Search Distinctive Readme Content

Search for distinctive phrases from recovered readmes, credits, installation instructions and changelogs.

As with searching the contents of CD-ROM collections, distinctive phrases from readmes can reveal copies of a modification that are difficult to identify by filename.

For web searches, try quoted phrases from installation instructions, changelogs or developer credits. You can also combine a distinctive phrase with a developer's name or restrict the search to a promising website using the `site:` operator.

This may reveal reproduced documentation, historical project pages and download locations that are not found by searching the modification's name alone.

Try shorter phrases if an exact search produces no results. The text may have been reformatted, copied with different punctuation or split across multiple lines.

## Search Known Historical URLs

Search historical URLs collected during earlier research. Even when the original destination is unavailable, other indexed pages may still reference it.

For example:

```
"http://example.com/quake/action/"
"ftp://ftp.example.com/pub/quake/action15.zip"
"example.com/~developer/actionquake"
```

This can reveal:

- Websites that linked to the original project.
- Mirror pages.
- Old directory listings.
- Forum discussions.
- Archived documentation.
- References to downloadable files.

Search domain names separately from complete URLs to discover other projects, directories and references associated with the same host.

### Search known mirrors and distribution locations

If you discover a mirror or download site, search for its name and domain alongside the modification name and known filenames.

For example:

```
"action15.zip" mirror
"Action Quake 2" downloads
"Action Quake 2" FTP
site:example.com "action15.zip"
```

The `site:` search operator restricts results to a particular domain. This is useful when you want to search a known website for a particular project or filename.

You can also search for known directory paths and filenames together.

These searches may reveal other copies of a release or additional files that were distributed alongside it.

## Explore Search Results Thoroughly

Explore beyond the first page of search results. Obscure personal homepages, fan sites and seemingly unrelated discussions may contain important historical references.

In particular:

- Open results that mention the project or its developers.
- Follow links to related websites.
- Inspect download pages and file listings.
- Follow links to other modifications and community resources.
- Look for references to old FTP servers.
- Investigate pages that appear to be personal archives.
- Search within promising websites for additional references.

When a result looks relevant, inspect the actual page. A search snippet can omit important information or display text from an unrelated part of the page.

### Follow links on relevant pages

Follow links from promising pages to other modifications, developer websites, download directories, FTP servers and historical community resources.

An old page with broken images and a basic HTML layout may contain more useful historical information than a polished modern website.

### Search within discovered websites

Use the `site:` operator to search promising websites for additional references to the modification, its developers and known filenames.

For example:

```
site:example.com "Action Quake 2"
site:example.com "action15.zip"
site:example.com "Developer Name"
```

This leads to an important limitation of general-purpose search engines.

## Understand What Search Engines Do Not Find

Search engines do not index the entire web. Historical websites, file archives and publicly accessible downloads may exist without appearing in search results.

### Some websites deliberately exclude themselves

Website owners can instruct search engines not to index their pages.

This can be done using mechanisms such as `robots.txt` and `noindex` directives.

A website might therefore be accessible to anyone who knows its address, while remaining absent from search results.

Some old websites that have been resurrected or copied may also retain exclusion settings from their original hosting environment.

Do not assume that a site does not exist simply because a search engine cannot find it.

### File archives are often not indexed

Publicly accessible file collections are not necessarily indexed. An Amazon S3 bucket, cloud storage account or unlinked web directory may contain thousands of ZIP files without providing crawlable webpages that search engines can discover.

This is especially relevant when investigating:

- Quake archives hosted on Amazon S3.
- Files stored on other cloud providers.
- Old FTP mirrors.
- Unlinked download directories.
- Personal backup collections.
- Large collections of ZIP files.
- Historical file repositories with limited web interfaces.

### Resurrected historical websites may not be indexed

Some historical websites, including old GeoCities pages and personal Quake sites, have been reconstructed on modern domains. These collections may contain original readmes, download links and project histories.

However, search engines may not index them because they have few incoming links, retain restrictive indexing settings or were only recently published. If you discover such a collection through a forum or archive catalogue, explore it directly.

### Manually explore discovered websites

When you discover a relevant website, browse its navigation, project indexes, download directories, sitemap files and links to other archives. These may reveal pages and files absent from search results.

A site might have an index page listing dozens of modifications, while individual project pages are not indexed at all.

You may need to browse the site and follow its internal links to discover the relevant content.

If you find a directory listing, inspect its files and subdirectories. A page containing only a list of ZIP files might be exactly what you need.

## Discover File Archives Using Known Filenames

One of the more productive techniques I've discovered for locating previously unknown Quake file collections is to search for files that I already have.

Many historical FTP archives, university mirrors and personal file collections are still accessible on the modern web. Some provide little more than automatically generated HTML directory listings containing filenames, file sizes and timestamps.

General-purpose search engines do not necessarily index all of these directories or their downloadable files. Even dedicated FTP search engines have incomplete coverage.

However, if we can find one directory listing containing a known Quake file, we may have discovered an entire collection of Quake material that we have not investigated before.

### Search for directory listings

Many web servers generate directory listings with a page title beginning with `Index of`, followed by the directory path.

We can use this when searching Google.

For example, try:

```
"index of" "quake106.zip"
```

The `quake106.zip` file is a widely distributed release of Quake 1 shareware. It was copied to many different FTP servers, software collections and download sites.

We are not necessarily interested in recovering another copy of this file.

Instead, we are interested in discovering the collections in which it appears.

Other useful filenames might include official Quake updates, dedicated server releases and popular modifications that were widely distributed at the time.

For example:

```
"index of" "q2-3.20-x86-full.exe"
"index of" "q2-3.20-x86-full-ctf.exe"
```

A useful filename is one that is distinctive, recognisable and likely to have been copied to many different servers.

### Try alternative search operators

Different web servers generate directory listings in different formats. Some use `Index of` in the page title, while others use different headings or terminology.

Try variations of the search.

For example:

```
intitle:"index of" "quake106.zip"
"parent directory" "quake106.zip"
inurl:ftp "quake106.zip"
inurl:mirror "quake106.zip"
```

These searches target different characteristics of publicly accessible file collections:

- `intitle:"index of"` targets pages with the phrase `Index of` in their title.
- `"parent directory"` targets listings that contain a link to the parent directory.
- `inurl:ftp` targets URLs containing `ftp`, which may identify historical FTP servers and their web interfaces.
- `inurl:mirror` targets URLs containing `mirror`, which may identify copies of other file archives.

You can also combine these search terms.

For example:

```
intitle:"index of" inurl:ftp "quake106.zip"
intitle:"index of" "parent directory" "quake106.zip"
```

Do not make the searches too restrictive. A server might contain thousands of useful Quake files without using any of these terms in its directory listings.

Try several combinations and repeat promising searches using other search engines.

### Exclude archives you already know about

After performing several searches, you will probably start seeing the same file archives and mirrors repeatedly.

You can exclude these websites using the `-site:` operator.

For example:

```
"index of" "quake106.zip" -site:gamers.org
```

Or exclude several familiar archives:

```
"index of" "quake106.zip" -site:gamers.org -site:quaddicted.com
```

This can help uncover smaller, less prominent collections that might otherwise be buried among search results from the better-known Quake archives.

As you discover and investigate new collections, add them to the exclusions and repeat the search.

### Search for known directory names

You can also search for distinctive directory names associated with historical Quake file archives.

For example:

```
intitle:"index of" "idgames2"
intitle:"index of" "idstuff"
intitle:"index of" "planetquake"
intitle:"index of" "telefragged"
```

Or search for these names within URLs:

```
inurl:idgames2 "index of"
inurl:planetquake "index of"
inurl:ftp.cdrom.com "index of"
```

Historical mirrors sometimes preserve the original directory names or even the hostname of the server they mirrored as part of their own directory structure.

Recognising these patterns can help identify copies of historical archives without knowing the filenames they contain.

### Use different files to discover different collections

The choice of filename can have a significant effect on the collections you discover.

An official Quake release might lead to a large university FTP mirror or a general collection of historical PC games.

A popular multiplayer modification might lead to a clan website, a collection of files maintained for a multiplayer server or a regional Quake community.

A popular map pack might lead to an independently maintained collection of maps.

Try a selection of filenames from different categories:

- Official game releases and updates.
- Popular multiplayer modifications.
- Dedicated server releases.
- Popular maps and map packs.
- Bots and utilities.
- Files associated with particular Quake communities.

These files were not necessarily distributed through the same channels.

Searching for a selection of well-known files across Quake 1, Quake 2 and Quake 3 may reveal collections that would never appear in searches for the particular modification you are researching.

### Investigate the entire collection

When you discover a previously unknown file collection, do not simply download the matching file and move on.

Inspect the directory containing the file, navigate to its parent directory and investigate neighbouring directories.

You might discover:

- Earlier releases of popular modifications.
- Rare patches and server-side updates.
- Files used by clans, leagues and tournaments.
- Maps developed for particular multiplayer communities.
- Copies of historical FTP archives.
- Files from websites that have long since disappeared.

Also look for readme files, archive indexes and references to other mirrors.

Do not assume that a collection contains nothing new simply because some of its files are familiar. A mirror might have been created at a particular point in time, or its maintainer might have added files from other sources.

I've found this technique particularly useful for discovering smaller collections of files associated with multiplayer Quake communities. These collections can contain material that was never distributed through the major Quake file archives.

### Keep a record of discovered file collections

Even if a newly discovered collection does not contain the file you are currently looking for, record its URL.

It may be useful when researching another modification.

I use this technique to discover additional file collections that I can crawl and index as part of my Quake Archive Search project, which I describe in the interlude following [Chapter 16: Build Tools to Automate Research](buid_custom_tools.md).

You do not need to build your own search engine. A simple text file containing the URLs of discovered file archives is a useful research resource in its own right.

Over time, you can accumulate a collection of places to search whenever you begin a new archival project.

**Sometimes the best way to find files you don't have is to search for files you already have.**

## Build a Systematic Search Process

By this stage, you should have accumulated a substantial collection of search terms, including project names, developer aliases, release filenames, distinctive readme content, historical URLs and known mirrors.

Organise these terms into a search checklist in `research/notes.txt` or a separate document

For each important search term, try multiple search engines and record useful discoveries.

For example:

| Search term    | Google   | Yandex   | DuckDuckGo | Result             |
| -------------- | -------- | -------- | ---------- | ------------------ |
| Action Quake 2 | Searched | Searched | Searched   | Project references |
| action15.zip   | Searched | Searched | Searched   | Possible mirror    |
| Developer Name | Searched | Searched | Searched   | Personal website   |
| aq2_readme.txt | Searched | Searched | Searched   | CD listing         |

The table is illustrative. You do not need to record every unsuccessful search. The goal is to make sure important terms are not forgotten and that you do not repeatedly perform the same searches without making progress.

### Add new discoveries to your search terms

Research should be iterative.

Each discovery can reveal additional search terms. A developer's website might identify an unknown release, its filename might lead to a mirror, and that mirror might reveal related projects worth investigating.

Repeat your searches as new information becomes available rather than treating web searching as a one-time activity.

### Record useful discoveries

Record useful search results in the appropriate archival documents, including release evidence in `history.md`, research leads in `notes.txt`, and missing files or historical URLs in the wishlist files.

## Summary

Modern search engines provide another way to discover historical Quake websites, surviving files and references that escaped earlier research.

Search across multiple engines using project names, developer aliases, filenames, readme content and historical URLs. Follow promising results and investigate their associated websites.

Search for directory listings containing widely distributed Quake files to discover previously unknown file collections and FTP mirrors. Record these locations for use in future archival projects.

Remember that many historical collections are not indexed. Search engines are useful discovery tools, but direct investigation of websites, FTP servers and file archives remains essential.

**Outcome:** You can systematically search the modern web using information accumulated during earlier research and discover additional file collections worth investigating.

In [Chapter 13: Search FTP Archives and File Indexes](search_ftp_archives.md), we will investigate FTP archives and old download directories that modern search engines may not index.


# shokunin clone lists & metadata

This repository hosts the clone lists, metadata, MIA, and RetroAchievements data
files consumed by [shokunin](https://github.com/nmindz/shokunin), along with
`config/internal-config.json`. shokunin reads these files to group title variants,
resolve languages and local names, and perform One Game, One ROM (1G1R) filtering of
Redump and No-Intro DAT files.

## Contributions

### Clone lists

Contributions are welcome. Before submitting a pull request, read the clone list
specification in [`scripts/clone-list-schema.json`](scripts/clone-list-schema.json),
which documents every key and how it affects filtering.

### MIA and RetroAchievements files

MIA and RetroAchievements files are pulled from external servers on a weekly basis and
should not be manually updated. If the upstream sources stop updating, so will these
files.

### Metadata files

Metadata files are auto-generated from the Redump and No-Intro databases and shouldn't
be manually updated. The metadata is regenerated periodically.

If there's an error in the metadata and you're certain it isn't simply out of date,
don't submit a PR. Instead, report the issue to the relevant group:

#### No-Intro

1. Go to [Dat-o-matic](https://datomatic.no-intro.org/).

1. Select the system the title is on.

1. Search for the archive name of the title with the issue.

1. Click on the title's name to open its page.

1. Click **New ticket**, fill out the form, and submit it.

#### Redump

Go to Redump's [**Fixes & additions** forum](http://forum.redump.org/forum/15/fixes-additions/)
and request the issue be fixed.

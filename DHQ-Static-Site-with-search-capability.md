[Note — This page is not a set of fleshed-out instructions for beginners, but rather more of a crib sheet for myself that has been somewhat expanded in the hopes of being useful to others.]

A search feature can be added to the DHQ static site so that a user can search across all articles for a particular string. This feature is currently supported through the [University of Victoria Endings Project StaticSearch tool](https://endings.uvic.ca/staticSearch/docs/) (hereafter “UVEPSS”) tool.

This capability has been added to the main Ant configuration file `build.xml` [described elsewhere](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Static-Site-Generation). For basic instructions on installing or running ant, see that page.

# How UVEPSS works

UVEPSS (which some would call UVPESS) is a software package that reads in a set of well-formed HTML5 files, and generates a full-text index into them, and an HTML search page that can be used for searching them. The index is entirely in JSON; thus it provides a search interface to a website without any dependency on a server-side database.

At its very core, UVEPSS reads the HTML5 files, and for each word it encounters (after ignoring various parts of the file, ignoring stop words, and performing stemming on the remaining words) writes into a JSON file whose filename is the word that was found a JSON object that records where that word was found. So, e.g., the words “swallow”, “swallows”, “swallow’s”, and “swallowed” currently occur 34 times in DHQ articles. Thus UVEPSS creates a file `swallow.json` that has 34 entries, each pointing to one occurrence.

# Getting UVEPSS to work for (static) DHQ

To build a static DHQ with search capability you can follow these steps.

1. Check out the `jawalsh_uvepss_01` branch.
1. (Note: The `build.xml` is somewhat different than the one in the static_site_generation branch. For details on its targets, just enter `ant` alone — the default target is "help". You can also enter `ant -projecthelp` for brief summary target descriptions.)
1. The expectation is that whatever version of UVEPSS you want to use will be at common/lib/staticSearch/. However, there is currently nothing there (because I often test with various versions of UVEPSS), but the latest stable release is at common/lib/staticSearch-1.4.7/. So follow this TEMPORARY procedure, or the equivalent on Windows:
   * `cd common/lib/`
   * `ln -s staticSearch-1.4.7 staticSearch`
   * `cd -`
1. Then issue either `time ant -lib common/lib/saxon generateSearchable` or `time ant -lib common/lib/saxon generateSearchableToGo` (the difference being the latter creates a ZIP file of the output directory for you; if you do not have an immediate need for the ZIP, you probably do not want to do this, as it is a bit time consuming). Warning: if it works properly, this will take awhile. (It takes 10–11 minutes on my desktop.) The output directory is ~5.5 GiB.
1. As for static site generation without search capability, the output will be in `../dhq-static/`.
1. The search page is at `../dhq-static/dhq/vol/search.html`. It currently uses the `uvepss/ssSearch.css` CSS file, which is just a copy of the `dhq-journal/common/lib/staticSearch/css/ssSearch.css` file.
1. Note: Searching will not work if you just try to open the local static search page in a browser, it has to served via a web server. The server should consider the dhq-static/ directory as the root. Open the file [SITE]/dhq/index.html from your web browser. The search bar in the upper R should work.
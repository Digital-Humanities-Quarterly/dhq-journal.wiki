A search feature can be added to the DHQ static site so that a user can search across all articles for a particular string. This feature is currently supported through the [University of Victoria Endings Project StaticSearch tool](https://endings.uvic.ca/staticSearch/docs/) (hereafter “UVEPSS”) tool.

This capability has been added to the main Ant configuration file `build.xml` [described elsewhere](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Static-Site-Generation). For basic instructions on installing or running ant, see that page.

This page is not a set of fleshed-out instructions for beginners, but rather more of a crib sheet for myself that has been slightly expanded in the hopes of being useful to others.

To build a static DHQ with search capability you can follow these steps.

1. Check out the `sydb_uvepss_03` branch.
1. (Note: The `build.xml` is somewhat different than the one in the static_site_generation branch. For details on its targets, just enter `ant` alone — the default target is "help". You can also enter `ant -projecthelp` for brief summary target descriptions.)
1. The expectation is that whatever version of UVEPSS you want to use will be at common/lib/staticSearch/. However, there is currently nothing there (because I often test with various versions of UVEPSS), but the latest stable release is at common/lib/staticSearch-1.4.5/. So follow this TEMPORARY procedure, or the equivalent on Windows:
   * `cd common/lib/`
   * `ln -s staticSearch-1.4.5 staticSearch`
   * `cd -`
1. Then issue either `time ant -lib common/lib/saxon generateSearchable` or `time ant -lib common/lib/saxon generateSearchableToGo` (the difference being the latter creates a ZIP file of the output directory for you; if you do not have an immediate need for the ZIP, you probably do not want to do this, as it is a bit time consuming). Warning: if it works properly, this will take awhile. (It takes 10–11 minutes on my desktop.) The output directory is ~5.5 GiB.
1. As for normal static site generation, the output will be in `../dhq-static`.
1. The search page is at `../dhq-static/dhq/vol/search_DHQ_articles.html`. It currently uses the `uvepss/ssSearch.css` CSS file, which is just a copy of the ./common/lib/staticSearch/css/ssSearch.css file.
   * Note for CSS writer (i.e., @jawalsh): Do **not** edit either of the two CSS files listed above, they will just get overwritten when the output is re-generated or a new version of UVEPSS is installed. Instead create a new file in ./data/uvepss/. We can then adjust the build.xml to copy over that file, and (if needed) change the path to the CSS file in ./common/xslt/uvepss_post_process_search_page.xslt.
1. Note: You can not just open the search_DHQ_articles.html file in a browser, it has to served via a web server.
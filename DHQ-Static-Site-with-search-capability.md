[Note — This page is not a set of fleshed-out instructions for beginners, but rather more of a crib sheet for myself that has been somewhat expanded in the hopes of being useful to others.]

A search feature can be added to the DHQ static site so that a user can search across all articles for a particular string. This feature is currently supported through the [University of Victoria Endings Project StaticSearch tool](https://endings.uvic.ca/staticSearch/docs/) (hereafter “UVEPSS”) tool.

This capability has been added to the main Ant configuration file `build.xml` [described elsewhere](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Static-Site-Generation). For basic instructions on installing or running ant, see that page.

# How UVEPSS works

UVEPSS (which some would call UVPESS) is a software package that reads in a set of well-formed HTML5 files, and generates a full-text index into them, and an HTML search page that can be used for searching them. The index is entirely in JSON; thus it provides a search interface to a website without any dependency on a server-side database.

At its very core, UVEPSS reads the HTML5 files, and for each word it encounters (after ignoring various parts of the file, ignoring stop words, and performing stemming on the remaining words) writes into a JSON file whose filename is the word that was found a JSON object that records where that word was found. So, e.g., the words “swallow”, “swallows”, “swallow’s”, and “swallowed” currently occur 34 times in DHQ articles. Thus UVEPSS creates a file `swallow.json` that has 34 entries, each pointing to one occurrence.

# Our UVEPSS
We run version 1.4.9 of UVEPSS, with minor modifications as described below. The staticSearch-1.4.9.tgz download was unpacked into common/lib/staticSearch-1.4.9/, and then renamed to just common/lib/staticSearch/. Then the following minor changes were made:
* In file js/ssUtilities.js change the value of
    `ss.captions.get('en').strScore`
  from "Score:" to " hits:". (Note that starts with U+00A0.)
* In file xsl/captions.xsl change the values of the various "en"
  mappings from being capitalized to being all lower case, e.g.:
~~~
                'ssDoSearch': 'search',
                'ssSearching': 'Searching...',
                'ssLoading': 'Loading...',
                'ssClear': 'clear',
                'ssPoweredBy': 'Powered by',
                'ssStartTyping': 'start typing...',
                'ssSearchIn': 'search only in',
                'ssScriptRequired': 'This page requires JavaScript.'
~~~

# Getting UVEPSS to work for (static) DHQ

To build a static DHQ with search capability you can follow these steps.

1. Check out the `jawalsh_uvepss_01` branch.
1. (Note: The `build.xml` is somewhat different than the one in the static_site_generation branch. For details on its targets, just enter `ant` alone — the default target is "help". You can also enter `ant -projecthelp` for brief summary target descriptions.)
1. Then issue either `time ant -lib common/lib/saxon generateSearchable` or `time ant -lib common/lib/saxon generateSearchableToGo` (the difference being the latter creates a ZIP file of the output directory for you; if you do not have an immediate need for the ZIP, you probably do not want to do this, as it is a bit time consuming). Warning: if it works properly, this will take awhile. (It takes 10–11 minutes on my desktop.) The output directory is ~5.5 GiB.
1. As for static site generation without search capability, the output will be in `../dhq-static/`.
1. The search page is at `../dhq-static/dhq/vol/search.html`.
1. Note: Searching will not work if you just try to open the local static search page in a browser, it has to served via a web server. The server should consider the dhq-static/ directory as the root. Open the file [SITE]/dhq/index.html from your web browser. The search bar in the upper R should work.

## The nitty-gritty: what the generateSearchable target does

1. Does a "generateSite". This creates or re-populates the sibling directory ../dhq-static/. The main important layout of this directory is
as shown in [1] below, where each of those numbered directories within vol/ contains 1–4 “issue” directories named 1/, 2/, 3/, or 4/. Each of those “issue” directories contains, for each article in said issue:
   1. a copy of the XML file (why?)
   1. a directory named the same as the XML file except without the “.xml”, which itself contains
      1. the article in HTML (.html file)
      1. a “preview” version of the article in HTML (.xhtml file)
      1. a PDF version of the article
      1. a resources/ subdirectory which may contain some combination of images, audio files, XSLT, etc., possibly divided up into subdirectories.
1. (Note that generation of the static site itself (the step above) is pretty quick — takes ~½ minute on my desktop.)
1. Copies the data/uvepss/ directory to ../dhq-static/dhq/data/uvepss/.
1. Renames those .html (and .xml) files in the ../dhq-static/dhq/vol/ hierarchy that are known to be ill-formed XML from “.html” to  “.html.NOT”.
   1. This is done so that staticSearch does not try to index them (which would crash badly, because they are ill-formed).
   1. The list of ill-formed files is hard-coded into the build.xml file. This is not ideal, but generating it dynamically in ant would be a pain, and I am optimistically hopeful the list does not change often at all; better yet, that it gets smaller over time, not bigger.
1. Runs ./common/xslt/template_static_pages.xsl on ../dhq-static/dhq/data/uvepss/search.html to create a dhq-flavored search page at ../dhq-static/dhq/vol/search.html for later processing.
1. Runs ./common/xslt/list_preview_files.xslt to generate a list of the “preview” files.
1. Deletes all the files on that list.
   * Note: As of this writing, there is still a lot of debugging code around this, and it appears the file “../dhq-static/dhq/vol/16/3/000636/losh .xhtml” is not being erased, likely because of the space in the filename.
1. Runs the UVEPSS build process.
1. Renames the “.html.NOT” files back to just “.html”.
1. Runs common/xslt/uvepss_post_process_search_page.xslt on the ../dhq-static/vol/search.html file. (The original is left as search_orig.html.)

# below
[1] 
~~~
  dhq-static/
    dhq/
      vol/
        1/
        2/
        3/
        ...
        16/
        17/
        18/
~~~

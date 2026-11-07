This document provides an introduction to using the DHQ markup language. Because DHQ is a customization of TEI, most of the elements in DHQ markup are fully documented as part of the TEI Guidelines. This guide is intended to provide an overview of the DHQ document structure and information about good practice; it also documents the DHQ-specific elements and usages that may depart from standard TEI usage.

This documentation is meant to function as the human-readable explanation of DHQ's markup language. To get a more comprehensive sense of how to encode the various elements outlined below, and to see how they are styled for publication, take a look at article 000000.xml in the article directory.

Other useful materials:
* [Anatomy of a DHQ Article](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/Anatomy-of-a-DHQ-Article): gives an overview of the features we encode and what elements to use
* [Encoding checklist](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/Encoding-Checklist): provides a checklist to help you know when you're done encoding

***
## Specialized Encoding Situations
Quick links: [Encode Article Keywords](#encoding-article-keywords) | [Make Revisions to a Published Article](#post-publication-major-revisions) | [Code Notebooks and Data Sets](#code-notebooks-and-data-sets) | [Live Code](#live-code) | [Use Special Characters](#special-characters)
***
## Elements Description
| Category | Elements |
| :--: | :-- |
| [Structural](#structural) | text, body, div (division), head, epigraph, floatingText, note, dhq:example |
| [Poetry and Drama](#poetry-and-drama) | lg (line group), l (line), sp (speaker), stage |
| [Word Use](#word-use) | said, term, q, word, emphasis, name |
| [Appearance](#appearance) | hi (style highlighting) |
| [Language](#language) | foreign |
| [Citation Components](#citation-components) | title, quote, cit (citation), dhq:citRef|
| [Citation Mechanics](#citation-mechanics) | bibl (bibliographic entry), ptr (pointer), ref (reference)|
| [Images and Media](#images-and-media) | figure, dhq:caption, figDesc (alt-text), graphic, media |
| [Lists](#lists) | list, item, label |
| [Tables](#tables) | table, row, cell |
| [XML](#xml) | gi (element name), att (attribute, val (value) |
| [Code Samples](#code-samples) | code (long example), eg (brief example), CDATA |
| [Math](#math) | formula, LaTeX and MathML |

***
DHQauthor markup is fairly intuitive, particularly if you are already familiar with the TEI Guidelines. A simple DHQ document consists of a `<teiHeader>` containing document metadata, followed by a `<text>` that contains the content of the article. The text can be subdivided into sections represented as `<div>` elements, and each of these is composed of components such as paragraphs, lists, figures, and the like. Within paragraph-level components, there are smaller elements available to encode names, emphasis, quotations, bibliographic references, foreign-language words, terminology, and other aspects of the verbal texture. At the end of the article there are sections for encoding works cited. As a shortcut, we provide a [template](http://www.digitalhumanities.org/dhq/submissions/dhq_author_template.xml) with all required metadata elements and guidance on encoding.

### Structural

#### Text `<text>` 
The main content of a DHQ article is contained within the `<text>` element. Within `<text>`, there are three major components. The `<front>` contains a teaser and abstract, both of which are supplied by the author (either upon submission or after the article has been accepted for publication). The `<body>` element contains the article proper, including any appendices. The `<back>` element contains the bibliography of works cited, encoded as `<listBibl>`.

#### Body `<body>` 
In a short article with no internal subdivisions, the body element may simply contain paragraphs and paragraph-level things. In longer articles containing multiple sections, the individual sections are encoded with `<div>`. The `<div>` element should not be used if there are no internal subdivisions.

#### Divisions `<div>` 
The `<div>` element is used to represent subdivisions of the text. This element may nest inside itself as necessary to represent nesting subdivisions. A division should begin with a `<head>` and includes one or more paragraphs and other paragraph-level structures (e.g. quotes, lists, figures, examples), or further subdivisions. DHQ does not use any `@type` or `@n` attributes on `<div>`. It is also unnecessary to assign IDs to `<div>` elements unless they are the target of a cross-reference.

DHQ's rules for `<div>`:
* Every `<div>` must contain a `<head>`. If the division does not have a heading (like an untitled introduction, for example) use an empty head element: `<head/>`.
* Divisions may include *Epigraphs* (short quotation with accompanying citation) following the division heading.
* *Appendices* should be encoded with `<div type="appendix>`, with an in-text heading of "Appendix".
* *Acknowledgements* should be encoded as the final `<div>` within `<body>`, with a `@type="appendix"` and an in-text heading of "Acknowledgements".
* A `<div>` may contain a mix of `<p>` elements and additional sub`<div>` elements, but only if all the `<p>`s precede the `<div>`s, otherwise each `<p>` must be nested within a `<div>`. See this example:
```
Acceptable encoding:
<div>
  <p>text</p>
  <div>
    <p>more text</p>
    <p>even more text</p>
  </div>
</div>

Not allowed:
<div>
  <p>text</p>
  <div>
    <p>more text</p>
    <p>even more text</p>
  </div>
  <p>later text</p>
</div>
```

#### Headings `<head>` 
The `<head>` element is used for all headings (of articles, sections, tables, figures, examples, etc.). The `<text>` and `<div>` elements will typically start with a `<head>` element. In the case of `<text>` this is the title of the article. In the case of `<div>` it is the heading for the section. The `<head>` element may contain basic inline elements (see below). While the `<head>` element is optional, in a long article it is good practice to include headings for the divisions. Headings should not consist simply of a number, but should give the reader some idea of where the argument is going.

#### Epigraphs `<epigraph>` 
The  `<epigraph>` element is used to encode short quoted passages at the start of a division. Epigraphs may appear at the top of a `<text>` or `<div>`, following the `<head>`. Epigraphs will typically contain a `<cit>` element, which consists of a quotation (encoded with `<quote>`) followed by a citation (typically encoded with `<ptr>` or `<ref>`, but see below for special cases). A graphic or example may be used in place of `<cit>`.

```<epigraph>
   <cit>
      <quote rend="block"></quote>
      <bibl></bibl>
   </cit>
</epigraph>
```
#### Embedded Texts `<floatingText>` 
To embed a complete separate text within a DHQ article (for instance, a letter, a game, a poem that does not originate outside the text), use the `<floatingText>` element. Its structure is essentially the same as that of `<text>`. The `<floatingText>` element may go anywhere within `<body>` or `<div>`.

#### Notes `<note>` 
Notes in DHQ articles are encoded with the `<note>` element, which is placed at the location of the note anchor in the original manuscript. When the article is transformed, the note will be moved to the end of the document, and a note anchor will be generated that provides a link to the note.

#### Structured Example `<dhq:example>` 
The `<dhq:example>` element is used for any kind of structured examples, including sample code and non-code examples, that includes a caption/heading or requires some internal markup beyond `<hi>`. and do not require exact preservation of white space (for instance, a sample text that will be discussed in the article). This is a DHQ-specific element; it contains an optional `<head>` followed by the sample text (which may be encoded with `<floatingText>`, `<eg>`, or with other structural elements such as `<p>`, `<sp>`, etc. as needed). *This description requires updating to reflect usage of `<dhq:caption>` as of August 2024*

[↑ Back to Elements Description](#elements-description)
***
### Poetry and Drama

#### Line Groups `<lg>` 
Verse is encoded using the `<lg>` element, which represents a "line group" of one or more poetic lines (or a similar poetic grouping).

#### Lines `<l>` 
Within `<lg>`, individual lines of poetry are encoded with `<l>`. A "line" in this context does not make significant semantic claims to being verse, but simply represents a line of text that operates as a unit that cannot be arbitrarily broken or relineated. To represent indentation of individual lines, use `@rend="indent-1"` (where the 1 could be any integer). 

#### Speaker `<sp>` 
Within dramatic dialogue, individual speeches or utterances are encoded using the `<sp>` element. This element may contain one or more `<p>`, `<lg>`, or `<stage>` elements in any order.

#### Stage `<stage>` 
The `<stage>` element is used to represent stage directions.

[↑ Back to Elements Description](#elements-description)
***
### Word Use  

#### Said `<said>` 
Instances of dialogue, direct speech or thought ("How interesting!" he thought to himself) should be represented with `<said>`. However, most cases of direct speech in DHQ articles will also be quotations, and should be encoded simply with `<quote>` rather than with `<quote>` and  `<said>`. The use of `<said>` should be confined to cases where direct speech is being uttered within the context of the article (e.g. It's as if one were to say "Hello!" without really meaning it...)

#### Technical Terms `<term>` 
The `<term>` element is used for technical terms, and is displayed with italics (if an author's manuscript has included words which function as technical terms, but has distinguished them via scare quotes, we regularize this to be italics). Any time an author has distinguished a technical term in their manuscript by rendition, we use `<term>` to distinguish it in print. This means that encoders should only mark technical terms when the piece's author did, we do not mark every instance of the term if the original author did not. In the future this element may serve as the basis for a DHQ glossary. Authors wishing to encode terms are free to do so.

#### Emphasis `<emph>` 
The `<emph>` element is used to encode words and phrases that are intended to be rhetorically emphatic. It will typically display in italics.

#### Q `<q>` 
The `<q>` element is used to represent words or phrases (other than technical terms, quotations and direct speech) that should be presented in quotation marks. It is best thought of as scare quotes, but it encompasses the following:

* expressing ironic distance: the "benevolent" motivations in this case were starkly illustrated...
* title-like words/phrases that aren't actually the title of a work

The `<q>` element should only be used in cases where neither `<quote>`, `<said>`,  or  `<term>` is appropriate.

#### Mentioned Words `<word>`
The `<word>` element is used when an author is talking about a specific word, phrase, or group of words. Consider this example:
> ...and so in our project, _satirically_, _earnestly_, and _playfully_ are modes of expression...

Each of the italicized words above should be wrapped in a `<word>` element since the author is talking _about_ the words "satirically," "earnestly," and "playfully," rather than using them in a normal pattern of speech. The example above would be encoded like this:
```
...and so in our project, <word>satirically</word>, <word>earnestly</word>, and <word>playfully</word> are modes of expression...
```

We regularize this type of usage to be in italics for the journal, even if the author's original manuscript sets it off with a different reditional distinction (e.g., scare quotes, bolding, underlining, etc.). `<word>` differs from `<term>` below in that it is typically not a technical usage, and it differs from `<emph>` in that it does not serve as a form of rhetorical emphasis. In addition to talking about words or phrases like in the first example, `<word>` can also be useful when authors refer to snippets of their own text within their article itself, since this isn't a quotation. Here's an example where "ils" would be wrapped in a `<word>` element:
> ...in the above passage _ils_ represents a confusing addition to the poetic line, since the French plural is used, despite the poem's subject being singular...

#### Proper Names `<name>` 
**This element is currently deprecated. We have used it in the past and any existing instances are being retained, but we do not actively encode it.** The `<name>` element has been used in the past to encode names in the text: typically the names of persons, but also place names and the names of organizations as well. At present this element is not processed in any special way, but in the future we may provide a more detailed rationale for encoding certain types of names (e.g. the names of significant figures in digital humanities) to support analysis. Authors wishing to encode names are free to do so.

[↑ Back to Elements Description](#elements-description)
***

### Appearance

#### Style Highlighting `<hi>` 
The `<hi>` element is a fall-back element used to apply necessary formatting that is not driven by one of the more semantically distinctive elements provided in the schema. For instance, it might be used to represent superscripts or subscripts, or to highlight a portion of a code sample to bring it to the reader's attention. Its `@rend` attribute takes the following values:

* bold
* italic
* monospace
* quotes
* smcaps
* subscript
* superscript
* underline

No other values have any processing attached to them at this time. For unusual styling that is not supported by our regular rendition, we can use @style with CSS, e.g.:

`<hi style="color:red;">`

[↑ Back to Elements Description](#elements-description)
***
### Language
#### Foreign `<foreign>` 

The `<foreign>` element is used to encode words and phrases that are in a language other than that of the surrounding text when it is not possible to encode this using a more semantically appropriate element. If any element other than `<foreign>` can be used with an `@xml:lang` attribute, that is preferable. That being said, `<foreign>` also carries an `@xml:lang` attribute which should always be used to indicate what language its contents are in. The values for the `@xml:lang` attribute are “language tags,” usually only two letters long, as follows:

| Language | Tag |
| :-- | :--: |
| unknown language | x-unk1 ¹ |
| non-language (such as emoticons) | zxx |
| Arabic | ar |
| Armenian | hy |
| Basque | eu |
| Bulgarian | bg |
| Catalan | ca |
| Chinese | zh |
| Czech | cs |
| Danish | da |
| Dutch | nl |
| Finnish | fi |
| French | fr |
| German | de |
| Greek (modern) | el |
| Greek (ancient) | grc |
| Haitian Creole | ht |
| Hebrew | iw |
| Hindi | hi |
| Hungarian | hu |
| Icelandic | is |
| Italian | it |
| Japanese | ja |
| Korean | ko |
| Latin | la |
| Norwegian | no |
| Polish | pl |
| Portuguese | pt |
| Romanian | ro |
| Russian | ru |
| Sanskrit | sa |
| Spanish | es |
| Tibetan | bo |
| Welsh | cy |

¹ Use only in cases where we genuinely cannot identify the language. If there is a second, obviously different, unidentifiable language in the same file use `x-unk2`, etc.

[More information about how these language tags function](https://www.w3.org/International/articles/language-tags/), and about how to find one which isn't listed here, is available. You can also see the [comprehensive language tag registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry), wherein the most relevant values are  those on the "Subtag:" records.

[↑ Back to Elements Description](#elements-description)
***

### Citation Components

#### Titles `<title>` 
The `<title>` element is used to encode the titles of works discussed or cited in a DHQ article. Within the `<bibl>` element it represents the title of the work being cited. In running prose, it should be used for any title mentioned.

The `@rend` attribute on title may take one of three values:

* italic (for books, journals, and other standalone works such as works of e-literature, works of art, etc.)
* quotes (for journal articles, individual chapters or sections of larger works)
* none (for conferences, interviews, book series, and other titles that require no formatting)

For foreign-language titles, the `<title>` element should carry an `@xml:lang` attribute indicating what language the title is in. If the title is followed by a transliteration (for instance, a Chinese-language title in both roman alphabet and Chinese characters), each title should be enclosed in a separate `<title>` element.

#### Quotations `<quote>` 
The `<quote>` element is used for quotations of material from outside the text (e.g. other articles, books, aphorisms, etc.).

* The `@rend` attribute takes values &quot;inline&quot; and &quot;block&quot;; inline quotations will be formatted with quotation marks; block quotations will be set off as blocks.
* The `@source` attribute carries a pointer to the associated `<bibl>` in the bibliography.
* When accompanied by a bibliographic citation (encoded as `<ptr>` or `<ref>`), a quote should be enclosed within a `<cit>` element to associate the quote and the citation.

#### Complete Citations `<cit>` 

The `<cit>` element is used to represent complete citation: a quotation and the source from which it is taken. It groups together a `<quote>` element and some form of bibliographic reference. In principle, this element could be used wherever a `<quote>` and a `<ptr>` are paired. However, that creates more encoding work than DHQ can handle at present. Currently we limit our use of `<cit>` to block quotations, where it ensures that the `<ptr>` will be grouped visually with the quotation.

* In simple cases, the bibliographic reference should be encoded with `<ptr>`
* If the wording of the reference is distinctive and needs to be preserved, it should be encoded with `<ref>`.
* If the wording of the reference includes material that should not be included in the link, it should be encoded with `<ref>`.

In all cases, the `@target` attribute of `<ref>` or `<ptr>` points to the `@xml:id` of a `<bibl>` element in the `<listBibl>` at the end of the document. In rare cases, a `<ref>` may simply contain a brief citation without pointing to a `<bibl>` (for instance, if the quotation is from a famous speech or other non-bibliographic source), in which case `<ref>` should carry a `@type` attribute with the value `"offline"`.

#### dhq:citRef `<dhq:citRef>` 
`<dhq:citRef>` does not presently (August 2023) validate nor render properly.
~~The `<dhq:citRef>` element is used to handle cases where there is material in the citation that is not appropriate to include within `<ref>` (since the contents of `<ref>` are a link to an item in the article's bibliography). The `<dhq:citRef>` element contains a `<ref>` or `<ptr>` element, plus whatever text content is present:~~

<!--```
<cit>
&lt;quote rend=&quot;block&quot;&gt;the physical world is generally modelled as
a series of discrete locations known as <term>rooms</term>. The totality of rooms in a
given work of IF is often referred to as the <term>map</term>. Such rooms could
correspond to rooms in a building, but they need not and frequently do not[...].
Conceptually, a room is that segment of physical space that is immediately accessible
to the player character.</quote>
<dhq:citRef>&lt;ptr target=&quot;#eve2007&quot; loc=&quot;para. 7&quot;/&gt;(emphasis in original)</dhq:citRef>
</cit>

<cit>
&lt;quote rend=&quot;inline&quot;&gt;Only once in my life have I seen a wonderful medium effectively wiped
out by new technology</quote>
<dhq:citRef>qtd. in &lt;ptr target=&quot;#douglass2007&quot; loc=&quot;21–22&quot;/&gt;</dhq:citRef>
</cit>
```-->

[↑ Back to Elements Description](#elements-description)
***

### Citation Mechanics

#### Bibliographic Items `<bibl>` 
The `<bibl>` element is used to encode individual items in the bibliography for the article. In the future, most bibliographic items will be stored in a comprehensive bibliographic database and their data will be extracted and imported automatically into DHQ articles. However, all items will be represented by a "stub" `<bibl>` element, typically carrying an attribute that will point to the full bibliographic record in the database. Some items may be unsuitable for inclusion in Biblio, either because they are too odd or because they are too article-specific (e.g. "Personal interview with the author, June 2008"). These should receive a full bibliographic entry in the article itself.

The `<bibl>` element carries up to four attributes:

* `@xml:id` which provides a unique identifier so that references in the text can point to their bibliographic item
* `@label` which provides a string that can be automatically printed in the text as a reference (e.g. "Liu 2008")
* `@sortKey` which allows for forcing correct alphabetization with diacritics or lowercase prefixes.
* `@key` whose value is used as a lookup/link to the Biblio database

Below the explanation of all four attributes, is a [table with examples](#Examples) of a multiple fictitious references and the values an encoder could use for each.

##### `@xml:id`
In ideal cases, the value of `@xml:id` should take the form "lastnameYYYY", where YYYY is the four-digit year of publication. If there is more than one item by the same author in the same year, then letters may be used for disambiguation: smith2008a, smith2008b, etc. ID values should always be all lower case and should not contain diacritics or punctuation. This means accent marks, hypens, spaces, etc. should all be dropped for the purposes of the `@xml:id`.

For multi-author items, use the last name of the first author only followed by &quot;_etal&quot; no matter the number of additional authors. If there is no date associated with the reference, then the `@xml:id` may be just the last name or other identifying information. When there is no obvious author (cases like items published by a professional association, a corporate website, or a government document), use whatever short form reference will be easy for you, the encoder, to remember *and* is consistent across other similar items in the bibliography. For example, consider beginning every item written by the Library of Congress with "loc" rather than some also beginning with "library".

##### `@label`
The value of the `@label` attribute should be the label that will be displayed in the text when the item is cited, e.g. Smith 2008. In ideal cases, the label should be the last name(s) of the authors plus the four-digit year of publication, separated by a space, without a comma. The value of `@label` should look like the way an author spells their own last name, *including* diacritics, spaces, hypens, etc.

If there is no date associated with the reference, use &quot;n.d.&quot; in place of the date. For multi-author items, use the Harvard Reference Style convention of abbreviating with "et al" for items with four or more authors. As with `@xml:id`, when authorship cannot be attributed to a clear person or list of people, use your best judgement to be concise while retaining distinguishing information. A good `@label` is brief, but distinctive.

##### `@sortKey`
The value of `@sortKey` is given only when necessary (i.e. if a particular record is not sorting in the correct place in the output). `@sortKey` can be used to approximate the spelling of a name so that it is alphabetized properly in the article's bibliography, rather than sorted by its Unicode character value. For example, a reference where the `@label` is &quot;Jørgensen 2008&quot; should also be given a `@sortKey` attribute whose value is &quot;Jorgensen&quot;. Doing so would correctly place the reference to Jørgensen 2008 alphabetically after James 1999, but before Judge 2011. Using `@sortKey` is also necessary to properly order names like &quot;de Vries&quot; or &quot;van der Wal,&quot; which would be given `@sortKey` values of &quot;Devries&quot; and &quot;Vanderwal&quot; respectively. Capitalization is important in this case, since the sorting happens based upon Unicode character values, which are ordered first by uppercase letters and then by lowercase letters.

##### `@key`
The value of `@key` is typically the same as `@xml:id,` unless the disambiguation characters within the DHQ article are different from those used within Biblio. Regular encoding does not use `@key`.

##### Examples
|Harvard Citation (abbreviated)|`@xml:id`|`@label`|`@sortKey`|
|:--|:--|:--|:--|
|Lee, James (2008) *Discourses on...*|lee2008|Lee 2008|n/a|
|Smith, John and Jones, Diana (1998) "Some thoughts about..."|smith_etal1998|Smith and Jones 1998|n/a|
|Duncan, S., et al (1975) *Stories about...*|duncan_etal1975|Duncan et al 1975|n/a|
|Sinclair-Jackson, Kris (2013) "Results from..."|sinclairjackson2013|Sinclair-Jackson 2013|n/a|
|Gärtner, P. (1956) "On the origins of..."|gartner1956|Gärtner 1956|Gartner|
|*Constitutions of the Association for...*|constitutions|Constitutions n.d.|n/a|
|Alliance of Digital Humanities Organizations (1904) "Documents from before..."|adho1904|ADHO 1904|Adho|
|Newman, A. (2018) "Preliminary results..."|newman2018a|Newman 2018(a)|n/a|
|Newman, A. (2018) "Results after thinking some more..."|newman2018b|Newman 2018(b)|n/a|

#### Pointer `<ptr>` 
The `<ptr>` element is an empty element, used for internal bibliographic references and certain external URIs. Its `@loc` attribute can be used to provide a page number or page range (for printed sources) or a section or paragraph number (for online sources).

The `<ptr>` element is used in three cases:

* For simple internal references to bibliographic items, in cases where the link text can be automatically generated from the `@label` attribute on `<bibl>` and the `@loc` attribute on `<ptr>` (e.g. a for a reference to Smith 2008 on page 8). The `@target` attribute on `<ptr>` contains the `@xml:id` of the targeted `<bibl>`, preceded by a hash mark (#): e.g. `<ptr target="#smith2008"/>`. In cases where the author wants to supply some additional text for the link (e.g. "see Smith's excellent introduction, especially page 19") the `<ref>` element should be used instead of `<ptr>`.
* For simple references to external URIs from within the bibliography. In these cases, the `@target` attribute on ref carries the full URI (including the protocol: "http://", etc.).
* For references to the DHQ "annex", which is where author-supplied code/components that DHQ does not support are stored. We encode these references as `<ptr type="dhq-annex-embed">`. The `@target` attribute is used to point to the relevant code or object to be embedded, which is stored in the annex.

For display purposes, the information encoded with `<ptr>` will be presented either as a URL (in the case of external targets) or as the formatted label of a bibliographic reference (in the case of internal pointers to the bibliography). If there is a value for `@loc,` the display will include that information as well; for instance:

`<ptr target="#jones1999" loc="4"/>` would display as \[[Jones 1999](), 4\].

`<ptr target="http://www.digitalhumanities.org"/>`will be presented as [http://www.digitalhumanities.org]().

For values of `@loc` that are not simple page numbers, a prefix should be included that indicates what kind of reference number is being used (e.g., ¶1 or §7.3 or Folder 9A. DHQ uses the pilcrow and section symbol rather than writing the words out. The value of `@loc` will be displayed exactly as encoded.

#### Reference `<ref>` 
The `<ref>` element is very similar to `<ptr>`, but it must contain content. It is used for several purposes:

* cases where the wording of a bibliographic reference is significant and needs to be preserved. For instance, &quot;McGann 2006, 16 (emphasis in original)&quot;. In these cases, page number information needs to be represented in the content of `<ref>` as well as on `@loc,` so that it is accessible to readers and for processing.
* references to external URIs in the body of the article. In some of these cases, the URI should appear both in the content and in the value of `@target.` In other cases, it may be more appropriate to put the name of the site or page instead of a URI in the content of `<ref>`; see stylistic note below.
* internal cross-references to other sections, notes, etc. in the DHQ article or in other DHQ articles. In these cases, the `@target` attribute should contain the `@xml:id` of the element being pointed to (e.g. `<ref target="#figure01">`Figure 1, below`</ref>`).

The `<ref>` element also carries a `@loc` attribute. Although this is not used for display, it can be used for analysis and to ensure that the page reference is captured in a formal manner. Here's an example of how to encode `<ref>` in this situation:

* **Original text:** ...As Jones argued, the siginificance of quality documnetation is not to be understated...
* **Encoded text:** `...As <ref target="#jones2015" loc="¶5">Jones</ref> argued, the siginificance of quality documnetation is not to be understated...`
* **Rendered text:** ...As [Jones]() argued, the significance of quality documentation is not to be understated...

For references to external URIs, `<ref>` works just like an HTML link; the author provides the text that will be inserted into the anchor of the resulting hyperlink. DHQ house style stipulates that where the URL is unfamiliar or difficult to discover, or where the reference is to a very specific page on a site, the URL should be included as the content of `<ref>` so that it remains visible if the reader prints the DHQ page; for URLs that are very familiar or easy to discover (e.g. the New York Times, major funding agencies, etc.) the name of the site be used instead to reduce clutter on the page.

The `<ref>` element may also be used without a target at all. In this case, no link will be generated. This is appropriate for references that are not to specific published items but to works that have conventionalized citation systems (e.g. Homer and most classical texts, the Bible and other scriptural texts), or that are not available in published form at all (e.g. private communications to the author, keynote lectures, etc.). In these cases, `<ref>` is used with a `@type` attribute whose value is "offline", indicating that there is neither a bibliographic citation nor a URL available.

Where a citation accompanies an epigraph, it may be desirable for aesthetic reasons to give the bibliographic information in a more extended form (i.e. not the abbreviated "Emerson 1971" but the more extensive "Emerson, The American Scholar". In these cases, the desired display text should be encoded as the content of `<ref>`, and the target attribute should point to the `<bibl>` element in the usual way.

[↑ Back to Elements Description](#elements-description)
***

### Images and Media

#### Figure `<figure>` 
Figures are encoded with the `<figure>` element. It contains several child elements:

* an optional `<head>` containing whatever text the author has supplied to describe the figure (a heading with the figure number will be automatically generated and any author-supplied heading will be appended to this)
* a required `<figDesc>` containing a brief description of the figure, to be used when the figure itself cannot be viewed
* a required `<graphic>` element contains a `@url` attribute which points to the relevant image file. The file path is &lt;graphic url=&quot;resources/images/figure01.png&quot;/&gt;
** if encoding a video or audio clip, `<graphic>` can be replaced with `<media>`.

Each `<figure>` element should carry a unique identifier (`@xml:id)` to permit cross-referencing. The value of the identifier should be &quot;figure01&quot;, &quot;figure02&quot;, etc. for ease of proofreading.

If necessary, to control the size of a figure in the article display, the height can be specified on the `<graphic>` element (see below).

Image files should be named figure01.jpg (etc.).

#### Captions `<dhq:caption>` 
*This item needs to be updated to reflect changes in August 2024*
The `<dhq:caption>` element is now deprecated in favor of `<head>`. The following information is provided for historical purposes only. `<dhq:caption>` was a DHQ-specific element used to encode captions (of figures, tables, and examples). ~~It may contain plain text with phrase-level elements, or a series of paragraphs. The content is supplied by the author; if none is supplied, the element is not needed. This element was only used for captions that contain significant internal structure (such as paragraphing).~~

#### Alt-Text `<figDesc>` 
The `<figDesc>` element contains a short description of the accompanying figure, to be used when the image itself cannot be viewed or displayed. DHQ typically supplies the contents of `<figDesc>` but in cases where specialized knowledge is required the author should supply a description. Key points in writing a figure description:

* The figure description should be short: from a short phrase to a sentence in length in most cases
The description should convey the image’s meaning or purpose in the context of an article. It is not an exhaustive description of the image, but rather a description that enables the reader to understand the rhetorical or evidentiary function the image was performing.
* Avoid lengthy descriptions of the visual qualities or materiality of the image, such as color or medium, unless they are key to the function of the image within the article and are not mentioned in either the caption or the accompanying article text.
* Avoid the use of words like “image” or “graphic” in the description, as most screen readers already say when there is an image.
* Do not reuse the text from the image caption, as the repetition is not necessary for visual or audio access to the article.
* For graphs, focus on the meaning or outcomes of the data, rather than what the chart looks like. Consider the following template by Amy Cesal as a beginning point: “[chart type] of [type of data] where [ reason for including chart]”. You may need to deviate from this form to avoid redundancy or provide the most appropriate description for the context.

#### Graphic `<graphic>` 
The `<graphic>` element is an empty element; it carries a `@url` attribute that points to the relevant image file. It should use a relative path and point to the resources directory for the article, as in the example below. If necessary to control the size of the image, use the `@style` attribute and include a CSS height or width property with a value that gives the number of pixels, as in the example below. Use either height or width, not both (which risks distorting the aspect ratio).
```
<graphic url="resources/images/figure01.jpg" style="height: 100px;">
<graphic url="resources/images/figure01.jpg" style="width: 700px;">
```

#### Media `<media>` 
Embedded audio and video materials are encoded using `<media>`. In both cases the `@mimeType` attribute indicates what format the audiovisual resource is in, and the `@url` attribute provides a file path or URL to the resource. 

##### Audio
Audio materials are hosted locally: the audio file itself (MP3 preferred) is stored in the article's resources directory: /resources/audio/filename.mp3. The encoding looks like this:

```
<media mimeType="audio/mpeg" url="resources/audio/harold_short.MP3">
   <desc>[Fallback text content, similar to a figure description]</desc>
</media>
```

##### Video
Video materials are hosted on DHQ's Vimeo channel (preferred) or on YouTube. In the article, a `<figure>` element is used with a `<media>` element pointing to the Vimeo link. The height and width of the video are specified to avoid excess white space, using `@height` and `@width` on the `<media>` element (this is usually needed for Vimeo videos):

```
<figure>
<head>Locating Grid Technologies: Performativity, Place, Space: Challenging the Institutionalized Spaces of e-Science (2cam2). This camera points towards the rear of the Physics INSORS grid node. The camera is placed to the right of the room space.</head>
<figDesc>`A video showing a dance performance</figDesc>
<media mimeType="video/mp4" url="https://player.vimeo.com/video/9561872" width="640" height="360"/>
\</figure>
```
To find the embed link for a Vimeo video, visit the Vimeo page for the video, click "Share", and the copy the link from the `@src` attribute in the `<iFrame>` element, in the "Embed" section of the dialogue.

If the video is hosted on YouTube, the `@height` and `@width` are not necessary. In some situations, the author may want to embed a video in a place where the heading is not desirable. In that case, the `<media>` element can be used on its own. This should be treated as an edge case (since the `<figDesc>` potentially provides important accessibility information).

[↑ Back to Elements Description](#elements-description)
***

### Lists

#### List `<list>` 
The `<list>` element is used to encode lists of all kinds. It must contain one or more `<item>` elements. Its `@type` attribute takes the following values:

* &quot;ordered&quot;: generates numbered labels
* &quot;unordered&quot;: generates bullet labels
* &quot;gloss&quot;: formats the contents of label (`<label>` elements are nested within an `<item>` element)
* &quot;simple&quot;: no labels at all

#### Items `<item>`
`<item>` is a required child element of `<list>`. It can have `<label>` as its own child, if `<list type="gloss">`.

[↑ Back to Elements Description](#elements-description)
***

### Tables

#### Table `<table>`
The `<table>` element is used to encode tables. It contains a series of `<row>` elements, each of which contains one or more `<cell>` elements. It may also contain an optional `<head>`. The `<head>` element must be inserted as the first child of `<table>` in order for it to validate correctly (see below for example).

```
<table>
   <head>Table Name/Description</head>
      <row>
         <cell></cell>
      </row>
</table>
```

#### Row `<row>`
XML understands tables as a series of rows stacked on top of one another where each row is then subdivided into cells. Every table needs at least one `<row>` to function. In XML, rows can have different roles, for DHQ, the default role is "data". To identify a given row as a header row (or to identify a given cell as a label for the row it appears in), use the `@role` attribute, with the value "label":
```
<row role="label">
   <cell role="label">
<row>
```
Rows and cells identified as "label" will be formatted in bold type.

#### Cell `<cell>`
Cells are the smallest structural element of a `<table>` construction.

The `<p>` element is not permitted inside table cells; however, to force a line break (e.g. to have multiple sub-items within a cell) you can force a line break with the `<lb/>` element: `<cell>
Humanities<lb/>Social Sciences<lb/>Natural Sciences</cell>` will generate a cell in a table which looks like this (with extra headers and data alongside):

|Column Head 1|Column Head 2|Column Head 3|
|---|---|---|
|...other data...|Humanities<br>Social Sciences<br>Natural Sciences|...other data...

Because XML does not have a column element, controlling what you might think of as columns is done at the cell-level. There are two ways to adjust the width of cells:
1) adjust all the cells which appear stacked vertically
2) adjust individual cell widths

##### Adjust All Cells
To adjust the width of "columns," in the case that the default widths are unsuitable for some reason (for instance if a column has a very long and wordy heading but the values are short), use the `@style` attribute on the columns in the first `<row>` element and indicate the percentage of the total width that each column should occupy. You will need to specify the widths of all columns, and the percentages must add up to 100%:

```
 <row>
   <cell role="label" style="width: 10%">Folksonomic Metadata</cell>
   <cell role="label" style="width: 10%">Score (Voorbij and Kipp Scale)</cell>
   <cell role="label" style="width: 80%">Notes</cell>
 </row>
```
This example above makes it so that every third cell in each row is 80% of the total table width, no matter how many rows there are.

##### Adjust One Cell
To enable a cell to span across multiple columns, use the `@cols` attribute and the number of columns to be spanned. This will reduce the number of `<cell>` elements in that row; so if a table has (for example) six columns and one of them needs to span three columns, the enclosing `<row>` should have only four `<cell>` elements:

```<row>
   <cell>content</cell>
   <cell cols="3">really big content</cell>
   <cell>content</cell>
   <cell>content</cell>
</row><
```
Cells can also be made to span multiple rows using the `@rows` attribute. If a cell is given a value of 2 for instance, it will subtract one from the number of cells you need in the following row and carry the cell down vertically.

[↑ Back to Elements Description](#elements-description)
***

### XML

#### Generic Identifier `<gi>` 
The `<gi>` element is used to encode the name of an XML element (without attributes). It will typically be formatted in a way that signals this fact: e.g. by enclosing it within angle brackets. For XML tags that include attributes, use `<code>` (and include the angle-bracket delimiters since those will not be supplied automatically).

#### Attribute `<att>` 
The `<att>` element is used to encode the name of an XML attribute. It will typically be formatted in a way that signals this fact: e.g. using the conventional @ prefix.

#### Value `<val>` 
The `<val>` element is used to encode an XML attribute value. It will typically be formatted in a way that signals this fact: e.g. by enclosing it within straight quotation marks.

[↑ Back to Elements Description](#elements-description)
***

### Code Samples

Representing markup and code samples within the context of an XML-encoded article involves several layers:
* a layer of markup is necessary to indicate the semantics of what is being expressed: for instance, to indicate that a given phrase is a code sample, or an attribute value.

* that same layer of markup (as with most DHQ markup) also supports specific formatting behaviors: for instance, code samples are typically displayed using a monospace font, or might need to have their indentation and whitespace preserved exactly, rather than being reflowed when the browser window changes size.

* a additional layer of "escaping" is necessary when the code sample uses special characters that are used in XML encoding, so that the code sample is not parsed or treated as part of the surrounding DHQ XML. That "escaping" can be done by using entity references in place of special characters (for instance, typing &amp;lt; instead of &lt;). For longer code samples, a CDATA section is preferable for legibility: simply enclose the code within these delimiters:`<![CDATA[ code sample goes in here ]]` A CDATA section should always go inside the semantic element (such as `<eg>` or `<code>`), not outside.

The elements below represent different semantic constructs, and also produce specific formatting behaviors. Many of them can also be used in combination with a CDATA section.

#### Code (brief examples) `<code>` 
The `<code>` element is used for short snippets of code (such as XML or programming languages), typically no more than a single line. It is treated as an inline element for display purposes, so it will wrap with the text that surrounds it. By default, its contents will typically be displayed in a fixed-width font. As with the `<eg>` element, if the contents of `<code>` are XML, they will need to be enclosed within a CDATA section or else the individual characters will need to be escaped. This is done by typing `&lt;`tag-content`&gt;`.

#### Code (longer examples) `<eg>` 
The `<eg>` element is used to encode multi-line literal examples, which may be sample code or other material that needs to be presented with its formatting and line breaks intact. The contents of `<eg>` should be enclosed inside a CDATA section, which will protect the formatting and line breaks. The `<eg>` element is treated as a block-level element for display purposes, so it will be set off from the surrounding text and all internal white space and lineation will be preserved. By default its contents will be displayed in a fixed-width font. Within `<eg>`, the `<hi>` element is permitted to allow for highlighting of significant sections, and the `<formula>` element is permitted to allow for the representation of mathematical expressions. (See for instance article 000526.xml.) However, if the code sample is XML (and hence the `<eg>` element contains a CDATA section), the `<hi>` element cannot be nested directly within the CDATA section. Instead, the contents of `<eg>` will need to be broken into sections, working around the `<hi>` elements as needed. Syntax highlighting within a CDATA section is also possible using the `<hi>` element. See the encoding examples article (000000.xml) or article 000699.xml for strategies on adding customized syntax highlighting.

The `@lang` attribute on `<eg>` is required, to designate the language of the code sample, which supports syntax highlighting. We do not provide automated syntax highlighting for all machine languages. If the example is in a language not on our list of supported languages, there are two alternatives:
* nohighlight: this will produce a monospace font without syntax highlighting
* code-general: the syntax highlighter will attempt to guess the appropriate formatting

The distinction between examples and quotations may in some cases be hard to draw; in cases where the example is significant for being quoted from some specific piece of code, the `<eg>` element may be nested inside a `<quote>` element.

An example of a code sample with a CDATA marked section:
```
<eg><![CDATA[First line of the code sample
   Second line of the code sample (indented three spaces)
   Third line of the code sample (indented three spaces)]]>`
</eg>
```
In the output, this code sample would be formatted as follows:
```
First line of the code sample
   Second line of the code sample
   Third line of the code sample
```

[↑ Back to Elements Description](#elements-description)
***

### Math

We encode mathematical expressions using either ~~ASCIIMath,~~ TeX, or MathML. Knowledgeable authors may submit articles that use MathML or TeX, in which case we can use that code directly. 

Currently (starting April 2020) ASCIIMath is deprecated, because the code to support it in MathJax (the display engine) has not yet been updated. The advice below will apply once the updates have been made. For the time being, we should use TeX or MathML instead.

If we are encoding mathematical expression ourselves, we recommend using LaTeX, since it is generally more humanly readable code and has a more gentle learning curve.
<!--If we are encoding mathematical expressions ourselves, we should use ASCIIMath, particularly if the expressions are short and simple. Full documentation for ASCIIMath is here: http://asciimath.org.-->

Full documentation for MathML is here: [https://developer.mozilla.org/en-US/docs/Web/MathML](https://developer.mozilla.org/en-US/docs/Web/MathML) and a good tutorial is here: [http://danielscully.co.uk/projects/mathml-guide/subsuperscripts.php](http://danielscully.co.uk/projects/mathml-guide/subsuperscripts.php). There is also a sample encoded document in the DHQ templates area in Subversion (TEI_MathJax_sample.xml), and another sample (article 999888.xml) which is visible in the internal preview area. Below we cover the basic encoding that surrounds the mathematical expression, and some of the most common components.

#### Formula `<formula>`
Mathematical expressions should be encoded within the `<formula>` element.
`@notation` indicates which notation is being used:
* notation="tex"
* notation="mathml"

`@rend` indicates whether the mathematical expression is to be rendered inline (flowed in with the rest of the text) or as a separate block with whitespace surrounding it:
* rend="inline"
* rend="block"

In the interest of readability, if there is any possibility that an expression would span more than a line of text, its `@rend` should be set to "block."

#### TeX (or LaTeX)
For expressions encoded with TeX, inline expressions must begin with \\\( and end with \\\) (i.e. escaped parentheses). Block-level expressions must begin and end with a double dollar sign ($$). These delimiters are a signal to the JavaScript that processes the display, letting it know which parts of the code are TeX. Note: because the display depends on JavaScript, mathematical expressions will not display until the article is on the server (it will not work on your locally generated proofing copy).

Examples: 

`<formula notation="tex" rend="inline">\(ax^2 + bx + c = 0\)</formula>`

`<formula notation="tex" rend="block">$$ax^2 + bx + c = 0$$</formula>`

You can check the accuracy of the TeX code using a TeX renderer like this one: [http://www.texrendr.com](http://www.texrendr.com). Also, for reference, DHQ has a sample article (999888.xml) with examples of TeX and MathML encoding; you can see the results at the bottom of the internal preview page.

#### MathML 
For expressions encoded with MathML, no special delimiters are needed, but within the `<formula>` element the MathML encoding must be enclosed within a `<m:math>` element.

Example:

`<formula notation="mathml" rend="inline">`
 `<m:math>` `<m:mi>`a`</m:mi>``<m:mo>`=`</m:mo>``<m:mn>`0`</m:mn>``</m:math>`
`</formula>`

To test MathML encoding, paste just the MathML portion into one of these sites:

* [https://jsbin.com/riducokufa/1/edit](https://jsbin.com/riducokufa/1/edit)
* [https://www.ncbi.nlm.nih.gov/pmc/utils/mathtool/](https://www.ncbi.nlm.nih.gov/pmc/utils/mathtool/)

and visually compare the output to the author's final submitted version. A few pointers to remember:

* The MathML namespace needs to be declared on the root element
* The MathML encoding itself needs to EITHER have the MathML namespace on every MathML element, or needs to have a prefix declared (and used on every MathML element), or needs to declare the namespace on every &gt;math&lt; element (in which case the prefix is not needed for the child elements).

<!--#### ASCIIMath (deprecated for the time being) 
For expressions encoded with ASCIIMath, each expression must begin and end with the ` character. This delimiter is a signal to the JavaScript that processes the display, letting it know which parts of the code are ASCIIMath.

Example: `<formula notation="asciimath" rend="inline">``ax^2 + bx + c = 0``</formula>`

ASCIIMath is currently deprecated for DHQ, pending an update to the ASCIIMath code that is included in MathJax.-->
[↑ Back to Elements Description](#elements-description)

---

## Specialized encoding situations 

### Post-Publication Major Revisions 
When a significant revision to an article is required after the article has been published, we create an archived copy of the original version, and use `<dhq:revisionNote>` to describe the change(s) made. (Changes can be made silently to articles while they are in public preview, so this policy chiefly affects articles that have been in publication for more than a few months.)

Minor corrections such as fixing typos can be made silently, but substantive changes that affect the information provided (and might create an impression of inaccuracy in works that cite the article if changed silently) should use the revisionNote approach. To do this:

* save a copy of the article with a numeric suffix: e.g. 000164_01.xml (and change the article ID in the article metadata as well). This is the original version of the article. 
* in the `<publicationStmt>` of the original article, add a `<dhq:revisionNote>` containing a brief description of the change
* in the `<publicationStmt>` of the revised article (e.g. 000164.xml), add a `<dhq:revisionNote>` containing a brief description of the change, and an internal link (using `<ref>`) to the site of the change. To create the link add an xml:id (or use an existing xml:id) on the element most closely associated with the change: for instance, if a bibliographic citation has been added or changed materially, use the xml:id of the `<bibl>`. If a footnote has been added or modified, add an xml:id to the `<note>` element. The `@target` of `<ref>` will point to this id. If the text of a paragraph has been materially changed, put the xml:id on the `<p>` element.

Articles 000164.xml and 999882.xml provide examples of this encoding.

[↑ Back to Top](#start-of-content)
***

### Encoding Multilingual Articles
Multilingual articles are articles that DHQ publishes in more than one language. A multilingual article may have the following components:
* a version the "default" language: this is the language that the author considers to be the primary language for the article, and it is the language that will be shown to the reader by default.
* one or more versions in "alternate" languages: these are languages that the author considers to be alternatives to the default language. 
* one or more abstracts in additional languages, without a full translation ("abstract only")

All multilingual articles must have one "default" language version, plus at least one of the other components. 

Multilingual articles are encoded using the multilingual article template: dhq_translation_template.xml. That template has a specialized structure:
* a single TEI header with metadata for the article as a whole
    * a `<title>` element should be included for each language (containing the article title in that language)
    * a `<dhq:translatorInfo>` element for each human translator should be included
    * if the article is machine-translated, a `<respStmt xml:id="AI_trans_info_[language code]">` should be included that describes the machine translation process
    * a `<language>` element for each language should be included, indicating the extent of that language in the article ("default", "alternate", or "abstract only")

* within the `<text>` element, there is a `<group>` containing a separate `<text>` element for each version of the article
    * each of those nested `<text>` elements must have an @xml:lang attribute indicating the language, a @type attribute indicating whether it is the "default", "alternate" or "abstract only", and a @resp attribute pointing to the author or the human and/or machine translators responsible for the content
    * if there is back matter that is translated, such as an appendix, the version of that material specific to each language should be in `<back>` within the appropriate nested `<text>`

* a shared `<back>` containing the bibliography and any other back matter that is shared across all versions of the article (such as a data set or appendix that is not translated)


### Encoding Article Keywords
When entering article metadata such as author names, author bios, etc., you should also encode the appropriate keywords for the article. Author-defined keywords are found in OJS under **Publication** → **Metadata**. Suggestions for DHQ topic keywords from the author(s) may also be found there, preceded by a \#. Both the author-defined keywords and the DHQ Topic Keywords may also be found in the author's submitted manuscript.

* Author-defined keywords are entered verbatim as child elements of `<keywords scheme="#authorial_keywords">`
    * Each keyword is entered invididually as an `<item>` of a `<list>`
* DHQ topic keywords are entered using the pre-set vocabulary as child elements of `<keywords scheme="#dhq_keywords">`
    * Each keyword is entered invididually as a `<term>` element where `@corresp` is equal to the `@xml:id` of the related keyword `<category>` as [laid out in the Topic Keywords description](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Topic-Keywords).
* Here is an example of encoding both types of keywords:
```
<profileDesc>
	<langUsage>
		<language ident="en" extent="original"/>
		<!--add <language> with appropriate @ident for any additional languages-->
	</langUsage>
	<textClass>
		<keywords scheme="#dhq_keywords">
		<!--Authors may suggest one or more keywords from the DHQ keyword list,
		visible at http://www.digitalhumanities.org/dhq/taxonomy.xml;
		these may be supplemented or modified by DHQ editors-->
			<term corresp="#data_analytics"/>
			<term corresp="#data_visualization"/>
			<term corresp="#corpora"/>
			<term corresp="#nlp"/>
			<term corresp="#project_management"/>
			<term corresp="#project_report"/>
			<term corresp="#tools"/>
		</keywords>
		<keywords scheme="#authorial_keywords">
		<!--Authors may include one or more keywords of their choice-->
			<list type="simple">
				<item>text mining</item>
				<item>digital archives</item>
				<item>topic modeling</item>
				<item>word embeddings</item>
				<item>corpus exploration</item>
				<item>visualizations</item>
			</list>
		</keywords>
	</textClass>
</profileDesc>
```

[↑ Back to Top](#start-of-content)
***

### Code Notebooks and Data Sets 
If an author wants to include a link to a downloadable code notebook and/or data set with their article, the process is:

* put the code notebook(s) into /resources/code within the article directory
* put the data set (as a zip file) into /resources/data within the article directory
* use `<ref>` with `@target` to link to these resources.

If the author has several different code notebooks and wants the reader to just download them all as a group, the code notebooks can also be compressed as a zip file.

[↑ Back to Top](#start-of-content)
***

### Live Code
In situations where the author includes HTML code (or potentially other code) that needs to be executed (and hence needs to be embedded in the TEI markup and passed through for execution to the HTML output) DHQ uses a custom element `<dhq:passThroughCode>`.

#### Pass Through Code `<dhq:passThroughCode>`
This element can contain any well-formed fragment of XHTML code. This element can be treated as analogous to `<dhq:example>` and can go in the same kinds of places: either within or between paragraphs. However, if it needs a DHQ caption/heading it can also go inside a `<dhq:example>` element, with a `<head>` as the first child. The `@lang` attribute (not `@xml:lang)` indicates what formal language, such as XHTML, the code in question is expressed in. The `@rend` attribute indicates whether the code sample should be treated as an inline or block element. Typical uses for this element include:

* embedded iFrames (for instance, to embed maps, visualizations, examples from other sites)
* embedded interactive forms that communicate with other online resources (as illustrated in the example below)

The `<dhq:passThroughCode>` element should 'not' be used to embed videos hosted on YouTube or Vimeo; those should be encoded with `<media>`.

For all embedded iFrames, the following code should be included as the content of the iFrame element:

```
<dhq:passThroughCode lang="xhtml" rend="block">
	<div xmlns="http://www.w3.org/1999/xhtml">
		<iframe class="iframe-class" style="width: 100%; height: 400px;" src="SOURCE URL" frameborder="0" scrolling="no" marginheight="0" marginwidth="0" allowtransparency="true">
		<p>Your browser does not support iframes. Embedded document may be found at
			<a href="SOURCE URL">SOURCE URL OR PLACEHOLDER TEXT</a>
		</p>
		</iframe>
	</div>
</dhq:passThroughCode>
```

[↑ Back to Top](#start-of-content)
***

### Special characters 
Any Unicode character may be included directly in the data for a DHQ file. This includes characters with diacritic marks, arrows and other symbols, and even emoji. If the character can be typed directly, that is ideal. In most circumstances, it should be possible to either copy the character directly from the author's source file, or simply search online for the character. If not, then it can be represented as a numeric character reference, using the Unicode code point for the character being represented. For example, each of the following represent a different way to render an e with an acute accent:

* Typed directly, `é` becomes é
* Unicode (using the decimal notation), `&#233;` becomes &#233;
* Unicode (using the hexadecimal notation), `&#x00E9;` becomes &#x00E9;

**Note:** Accented characters should never be used in `@id` values.

To find the Unicode character codes, consult the most [current list of characters](https://en.wikipedia.org/wiki/List_of_Unicode_characters).

[↑ Back to Top](#start-of-content)
<!--THIS IS THE END OF THE DOCUMENT-->
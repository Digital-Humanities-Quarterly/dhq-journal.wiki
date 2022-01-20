This document provides an introduction to using the DHQ markup language. Because DHQ is a customization of TEI, most of the elements in DHQ markup are fully documented as part of the TEI Guidelines. This guide is intended to provide an overview of the DHQ document structure and information about good practice; it also documents the DHQ-specific elements and usages that may depart from standard TEI usage.

## Checklist for Encoding ##

The following is a checklist of things to look for in the encoded document.

*If converting via OxGarage, you may need to do significant cleanup of the resulting TEI. The following are some possible conversion artifacts that should be addressed, and there may be others not listed here:*

* &lt;p type=&quot;endnote text&quot;&gt; or &lt;p type=&quot;footnote text&quot;&gt; around the content of notes
* convert all &lt;hi rend=&quot;bold&quot;&gt;, etc., to semantic markup
* remove &lt;hi rend=&quot;endnote reference&quot;&gt; (or &quot;annotation reference&quot;, &quot;footnote reference&quot; etc. as appropriate)
* remove @place from &lt;note&gt;
* remove unnecessary attributes from &lt;graphic&gt; (anything except @url)
* remove &lt;desc&gt; inside &lt;figure&gt; once no longer needed

*In addition, the following features should be encoded:*

* All titles should be encoded as &lt;title&gt;; use @rend to distinguish between titles rendered in italics, in quotation marks, or with no rendition
* Any technical terms (or words which are treated as special terms, even if not strictly technical) should be encoded with &lt;term&gt;
* Any foreign-language words should be encoded with &lt;foreign&gt;
* Any words or phrases that have attention drawn to them for other reasons (e.g. ironic distance, words being discussed as words) should be encoded with &lt;q&gt;
* Any words or phrases that are deliberately given rhetorical emphasis should be encoded with &lt;emph&gt;
* Any inline segments of computer code should be encoded with &lt;code&gt;
* Any block-level chunks of computer code should be encoded with &lt;eg&gt;
* Any references to XML elements, attributes, or values should be encoded with &lt;gi&gt;, &lt;att&gt;, or &lt;val&gt;
* Any links to online resources should be encoded with &lt;ref&gt;. The content of &lt;ref&gt; may be a text phrase, in cases where the URL is obvious (for instance, New York Times or Wikipedia) or very long. In cases where the URL is not obvious or where the link is to a specific page, the URL should be given in the content of &lt;ref&gt;. In all cases, the URL should also be given in the content of @target.
* Any inline citations should be encoded with &lt;ptr&gt;. The @target attribute points to the @xml:id of the relevant &lt;bibl&gt; element in the bibliography.
* Any quotations should be encoded with &lt;quote&gt;. The @rend attribute indicates whether the quote is inline or block. If the quote is accompanied by a citation, the quote and the citation are enclosed together within &lt;cit&gt;. The &lt;quote&gt; element should have a @source attribute that points to the appropriate &lt;bibl&gt; element.
* Any footnotes or endnotes should be encoded at the point of attachment with &lt;note&gt;. Any bibliographic references within the notes should be moved into the bibliography; notes should be used only for prose comments. Any note which consists solely of a bibliographic reference can be eliminated.
* Any lists should be encoded with &lt;list&gt; and &lt;item&gt;. By default, lists are considered to be unordered, but the @type attribute can be used to indicate that a list is ordered (i.e. numbered).

*Ask yourself the following questions before requesting a server update:*

* Is your DHQ-TEI document valid?
** Is the entire document structure accurately represented in the nesting of &lt;div&gt; elements?
** Are all headings encoded with &lt;head&gt;?
** Have all italicized words been accurately captured with appropriate elements?
* Is the header metadata complete (i.e. Author Bio, Abstract, Volume, Issue...)
* Did you apply DHQ Transformation Scenario to Preview article's HTML view?
* Did you commit your changes from working copy to repository?
* Did you move the item into the TOC internal preview?

### Oxygen commands ###

* Surround text with tags: Command-e
* Insert new element: &lt;
* Split element: Control-Option-d

## DHQ-TEI Element Descriptions ##

DHQauthor markup is fairly intuitive, particularly if you are already familiar with the TEI Guidelines. A simple DHQ document consists of a &lt;teiHeader&gt; containing document metadata, followed by a &lt;text&gt; that contains the content of the article. The text can be subdivided into sections represented as &lt;div&gt; elements, and each of these is composed of components such as paragraphs, lists, figures, and the like. Within paragraph-level components, there are smaller elements available to encode names, emphasis, quotations, bibliographic references, foreign-language words, terminology, and other aspects of the verbal texture. At the end of the article there are sections for encoding works cited. As a shortcut, we provide a [http://www.digitalhumanities.org/dhq/submissions/dhq_author_template.xml template] with all required metadata elements and guidance on encoding.

### Structural Elements ###
#### &lt;text&gt; ####

The main content of a DHQ article is contained within the &lt;text&gt; element. Within &lt;text&gt;, there are three major components. The &lt;front&gt; contains a teaser and abstract, both of which are supplied by the author (either upon submission or after the article has been accepted for publication). The &lt;body&gt; element contains the article proper, including any appendices. The &lt;back&gt; element contains the bibliography of works cited, encoded as &lt;listBibl&gt;.

#### &lt;body&gt; ####

In a short article with no internal subdivisions, the body element may simply contain paragraphs and paragraph-level things. In longer articles containing multiple sections, the individual sections are encoded with &lt;div&gt;. The &lt;div&gt; element should not be used if there are no internal subdivisions.

* *Appendices* should be encoded with &lt;div&gt;, with a heading of &quot;Appendix&quot;.<br />
* *Acknowledgements* should be encoded as the final &lt;div&gt; within &lt;body&gt;, with a heading of &quot;Acknowledgements&quot;.

#### &lt;floatingText&gt; ####

To embed a complete embedded text within a DHQ article (for instance, a letter, a game, a poem that does not originate outside the text), use the &lt;floatingText&gt; element. Its structure is essentially the same as that of &lt;text&gt;. The &lt;floatingText&gt; element may go anywhere within &lt;body&gt; or &lt;div&gt;.

#### &lt;div&gt; ####

The &lt;div&gt; element is used to represent subdivisions of the text. This element may nest inside itself as necessary to represent nesting subdivisions. A division should begin with a &lt;head&gt; and includes one or more paragraphs and other paragraph-level structures (e.g. quotes, lists, figures, examples), or further subdivisions. DHQ does not use any @type or @n attributes on &lt;div&gt;. It is also unnecessary to assign IDs to &lt;div&gt; elements unless they are the target of a cross-reference.

Division headings should not consist simply of a number, but should give the reader some idea of the section's topical focus and where the argument is going.

Divisions may also include *epigraphs* (short quotation with accompanying citation) following the division heading.

* *Appendices* should be encoded with &lt;div&gt;, with a heading of &quot;Appendix&quot;.<br />
* *Acknowledgements* should be encoded as the final &lt;div&gt; within &lt;body&gt;, with a heading of &quot;Acknowledgements&quot;.

#### &lt;head&gt; ####

The &lt;head&gt; element is used for all headings (of articles, sections, tables, figures, examples, etc.). The &lt;text&gt; and &lt;div&gt; elements will typically start with a &lt;head&gt; element. In the case of &lt;text&gt; this is the title of the article. In the case of &lt;div&gt; it is the heading for the section. The &lt;head&gt; element may contain basic inline elements (see below). While the &lt;head&gt; element is optional, in a long article it is good practice to include headings for the divisions. Headings should not consist simply of a number, but should give the reader some idea of where the argument is going.

#### &lt;epigraph&gt; ####

The  &lt;epigraph&gt; element is used to encode short quoted passages at the start of a division. Epigraphs may appear at the top of a &lt;text&gt; or &lt;div&gt;, following the &lt;head&gt;. Epigraphs will typically contain a &lt;cit&gt; element, which consists of a quotation (encoded with &lt;quote&gt;) followed by a citation (typically encoded with &lt;ptr&gt; or &lt;ref&gt;, but see below for special cases). A graphic or example may be used in place of &lt;cit&gt;.

<div class="code panel" style="border-width: 1px;">

<div class="codeContent panelContent">

<pre class="code-java">&lt;epigraph&gt;
   &lt;cit&gt;
      &lt;quote rend=&quot;block&quot;&gt;&lt;/quote&gt;
      &lt;bibl&gt;&lt;/bibl&gt;
   &lt;/cit&gt;
&lt;/epigraph&gt;
</pre>

</div>

</div>

### Poetry and Drama ###

#### &lt;lg&gt; ####

Verse is encoded using the &lt;lg&gt; element, which represents a &quot;line group&quot; of one or more poetic lines.

#### &lt;l&gt; ####

Within &lt;lg&gt;, individual lines of poetry are encoded with &lt;l&gt;. A &quot;line&quot; in this context does not make significant semantic claims to being verse, but simply represents a line of text that operates as a unit that cannot be arbitrarily broken or relineated.

#### &lt;sp&gt; ####

Within dramatic dialogue, individual speeches or utterances are encoded using the &lt;sp&gt; element. This element may contain one or more &lt;p&gt;, &lt;lg&gt;, or &lt;stage&gt; elements in any order.

#### &lt;stage&gt; ####

The &lt;stage&gt; element is used to represent stage directions.

### Phrase-level Elements ###

#### &lt;said&gt; ####

Direct speech or thought should be represented with &lt;said&gt;. However, most cases of direct speech in DHQ articles will also be quotations, and should be encoded simply with &lt;quote&gt; rather than with &lt;quote&gt; and  &lt;said&gt;. The use of &lt;said&gt; should be confined to cases where direct speech is being uttered within the context of the article (e.g. It's as if one were to say &quot;Hello!&quot; without really meaning it...)

#### &lt;emph&gt; ####

The &lt;emph&gt; element is used to encode words and phrases that are intended to be rhetorically emphatic. It will typically display in italics.

#### &lt;foreign&gt; ####

The &lt;foreign&gt; element is used to encode words and phrases that are in a language other than that of the surrounding text. It carries an @xml:lang attribute which should always be used to indicate what language its contents are in. The values for the @xml:lang attribute are two-letter language codes as follows:

| Language | Code |
| :-- | :-- |
| Arabic | ar |-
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

[https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry](comprehensive list)

#### &lt;hi&gt; ####

The &lt;hi&gt; element is a fall-back element used to apply necessary formatting that is not driven by one of the more semantically distinctive elements provided in the schema. For instance, it might be used to represent superscripts or subscripts, or to highlight a portion of a code sample to bring it to the reader's attention. Its @rend attribute takes the following values:

* bold
* italic
* monospace
* quotes
* smcaps
* subscript
* superscript

No other values have any processing attached to them at this time.

#### &lt;name&gt; ####

The &lt;name&gt; element is used to encode names in the text: typically the names of persons, but also place names and the names of organizations as well. At present this element is not processed in any special way, but in the future we may provide a more detailed rationale for encoding certain types of names (e.g. the names of significant figures in digital humanities) to support analysis. Authors wishing to encode names are free to do so.

#### &lt;q&gt; ####

The &lt;q&gt; element is used to represent words or phrases (other than technical terms, quotations and direct speech) that should be presented in quotation marks. It encompasses the following:

* expressing ironic distance: the &quot;benevolent&quot; motivations in this case were starkly illustrated...
* drawing attention to specific usages: the &quot;dungeon&quot; in this case is intended metaphorically...
* identification of words as words: when we consider the word &quot;phthisis&quot; we are immediately struck...

The &lt;q&gt; element should only be used in cases where neither &lt;quote&gt;, &lt;said&gt;,  or  &lt;term&gt; is appropriate.

#### &lt;term&gt; ####

The &lt;term&gt; element is used for technical terms, which will typically be displayed with italics. In the future this element may serve as the basis for a DHQ glossary. Authors wishing to encode terms are free to do so.

#### &lt;title&gt; ####

The &lt;title&gt; element is used to encode the titles of works discussed or cited in a DHQ article. Within the &lt;bibl&gt; element it represents the title of the work being cited. In running prose, it should be used for any title mentioned.

The @rend attribute on title may take one of three values:

* italic (for books, journals, and other standalone works such as works of e-literature
* quotes (for journal articles, individual chapters or sections of larger works)
* none (for conferences, interviews, book series, and other titles that require no formatting)

For foreign-language titles, the &lt;title&gt; element should carry an @xml:lang attribute indicating what language the title is in. If the title is followed by a transliteration (for instance, a Chinese-language title in both roman alphabet and Chinese characters), each title should be enclosed in a separate &lt;title&gt; element.

In addition, for articles that are discussing markup or programming, the following additional elements may be useful.

### Elements for Representing Markup and Code Samples ###

Representing markup and code samples within the context of an XML-encoded article involves several layers:
* a layer of markup is necessary to indicate the semantics of what is being expressed: for instance, to indicate that a given phrase is a code sample, or an attribute value.

* that same layer of markup (as with most DHQ markup) also supports specific formatting behaviors: for instance, code samples are typically displayed using a monospace font, or might need to have their indentation and whitespace preserved exactly, rather than being reflowed when the browser window changes size.

* a additional layer of "escaping" is necessary when the code sample uses special characters that are used in XML encoding, so that the code sample is not parsed or treated as part of the surrounding DHQ XML. That "escaping" can be done by using entity references in place of special characters (for instance, typing &amp;lt; instead of &lt;). For longer code samples, a CDATA section is preferable for legibility: simply enclose the code within these delimiters:

<div class="code panel" style="border-width: 1px;">
<div class="codeContent panelContent">
<pre class="code-java">
    &lt;![CDATA[ code sample goes in here ]]&gt;
</pre>
</div>
</div>

A CDATA section should always go inside the semantic element (such as &lt;eg&gt; or &lt;code&gt;), not outside.

The elements below represent different semantic constructs, and also produce specific formatting behaviors. Many of them can also be used in combination with a CDATA section.

#### &lt;att&gt; ####

The &lt;att&gt; element is used to encode the name of an XML attribute. It will typically be formatted in a way that signals this fact: e.g. using the conventional @ prefix.

#### &lt;val&gt; ####

The &lt;val&gt; element is used to encode an XML attribute value. It will typically be formatted in a way that signals this fact: e.g. by enclosing it within quotation marks.

#### &lt;eg&gt; ####

The &lt;eg&gt; element is used to encode multi-line literal examples, which may be sample code or other material that needs to be presented with its formatting and line breaks intact. If it contains an XML sample, its contents should be escaped, either by containing them inside a CDATA section, or by escaping the individual characters (we prefer the former). The &lt;eg&gt; element is treated as a block-level element for display purposes, so it will be set off from the surrounding text and all internal white space and lineation will be preserved. By default its contents will be displayed in a fixed-width font. Within &lt;eg&gt;, the &lt;hi&gt; element is permitted to allow for highlighting of significant sections, and the &lt;formula&gt; element is permitted to allow for the representation of mathematical expressions. (See for instance article 000526.xml.) However, if the code sample is XML (and hence the &lt;eg&gt; element contains a CDATA section), the &lt;hi&gt; element cannot be nested directly within the CDATA section. Instead, the contents of &lt;eg&gt; will need to be broken into sections, working around the &lt;hi&gt; elements as needed. 

The @lang attribute on &lt;eg&gt; is required, to designate the language of the code sample, which supports syntax highlighting. We do not provide automated syntax highlighting for all machine languages. If the example is in a language not on our list of supported languages, there are two alternatives:
* nohighlight: this will produce a monospace font without syntax highlighting
* code-general: the syntax highlighter will attempt to guess the appropriate formatting

The distinction between examples and quotations may in some cases be hard to draw; in cases where the example is significant for being quoted from some specific piece of code, the &lt;eg&gt; element may be nested inside a &lt;quote&gt; element.

An example of a code sample with a CDATA marked section:

<div class="code panel" style="border-width: 1px;">
<div class="codeContent panelContent">
<pre class="code-java">
&lt;eg&gt;&lt;![CDATA[First line of the code sample
   Second line of the code sample (indented three spaces)
   Third line of the code sample (indented three spaces)]]&gt;
&lt;/eg&gt;
</pre>
</div>
</div>

In the output, this code sample would be formatted as follows:
<div class="code panel" style="border-width: 1px;">
<div class="codeContent panelContent">
<pre class="code-java">
First line of the code sample
   Second line of the code sample
   Third line of the code sample
</pre>
</div>
</div>

#### &lt;dhq:example&gt; ####

The &lt;dhq:example&gt; element is used for any kind of structured examples, including sample code and non-code examples, that includes a caption or requires some internal markup beyond &lt;hi&gt;. and do not require exact preservation of white space (for instance, a sample text that will be discussed in the article). This is a DHQ-specific element; it contains an optional &lt;head&gt; followed by the sample text (which may be encoded with &lt;floatingText&gt;, &lt;eg&gt;, or with other structural elements such as &lt;p&gt;, &lt;sp&gt;, etc. as needed) and an optional &lt;dhq:caption&gt;.

#### &lt;code&gt; ####

The &lt;code&gt; element is used for short snippets of code (such as XML or programming languages), typically no more than a single line. It is treated as an inline element for display purposes, so it will wrap with the text that surrounds it. By default, its contents will typically be displayed in a fixed-width font. As with the &lt;eg&gt; element, if the contents of &lt;code&gt; are XML, they will need to be enclosed within a CDATA section or else the individual characters will need to be escaped (e.g. &amp;lt;tag&amp;gt;).

#### &lt;gi&gt; ####

The &lt;gi&gt; element is used to encode the name of an XML element (without attributes). It will typically be formatted in a way that signals this fact: e.g. by enclosing it within angle brackets. For XML tags that include attributes, use &lt;code&gt; (and include the angle-bracket delimiters since those will not be supplied automatically).

### Quotation and Citation ###

#### &lt;quote&gt; ####

The &lt;quote&gt; element is used for quotations of material from outside the text (e.g. other articles, books, aphorisms, etc.).

* The @rend attribute takes values &quot;inline&quot; and &quot;block&quot;; inline quotations will be formatted with quotation marks; block quotations will be set off as blocks.
* The @source attribute carries a pointer to the associated <bibl> in the bibliography.
* When accompanied by a bibliographic citation (encoded as &lt;ptr&gt; or &lt;ref&gt;), a quote should be enclosed within a &lt;cit&gt; element to associate the quote and the citation.

#### &lt;cit&gt; ####

The &lt;cit&gt; element is used to represent complete citation: a quotation and the source from which it is taken. It groups together a &lt;quote&gt; element and some form of bibliographic reference.

* In simple cases, the bibliographic reference should be encoded with &lt;ptr&gt;
* If the wording of the reference is distinctive and needs to be preserved, it should be encoded with &lt;ref&gt;.
* If the wording of the reference includes material that should not be included in the link, it should be encoded with &lt;dhq:citRef&gt; (see below), which contains a &lt;ref&gt; or &lt;ptr&gt; plus text content.

In all cases, the @target attribute of &lt;ref&gt; or &lt;ptr&gt; points to the @xml:id of a &lt;bibl&gt; element in the &lt;listBibl&gt; at the end of the document. In rare cases, a &lt;ref&gt; may simply contain a brief citation without pointing to a &lt;bibl&gt; (for instance, if the quotation is from a famous speech or other non-bibliographic source), in which case &lt;ref&gt; should carry a @type attribute with the value &quot;offline&quot;.

#### &lt;dhq:citRef&gt; ####

The &lt;dhq:citRef&gt; element is used to handle cases where there is material in the citation that is not appropriate to include within &lt;ref&gt; (since the contents of &lt;ref&gt; are a link to an item in the article's bibliography). The &lt;dhq:citRef&gt; element contains a &lt;ref&gt; or &lt;ptr&gt; element, plus whatever text content is present:

<div class="code panel" style="border-width: 1px;">

<div class="codeContent panelContent">

<pre class="code-java">&lt;cit&gt;
&lt;quote rend=&quot;block&quot;&gt;the physical world is generally modelled as
a series of discrete locations known as &lt;term&gt;rooms&lt;/term&gt;. The totality of rooms in a
given work of IF is often referred to as the &lt;term&gt;map&lt;/term&gt;. Such rooms could
correspond to rooms in a building, but they need not and frequently do not[...].
Conceptually, a room is that segment of physical space that is immediately accessible
to the player character.&lt;/quote&gt;
&lt;dhq:citRef&gt;&lt;ptr target=&quot;#eve2007&quot; loc=&quot;para. 7&quot;/&gt;(emphasis in original)&lt;/dhq:citRef&gt;
&lt;/cit&gt;

&lt;cit&gt;
&lt;quote rend=&quot;inline&quot;&gt;Only once in my life have I seen a wonderful medium effectively wiped
out by new technology&lt;/quote&gt;
&lt;dhq:citRef&gt;qtd. in &lt;ptr target=&quot;#douglass2007&quot; loc=&quot;21–22&quot;/&gt;&lt;/dhq:citRef&gt;
&lt;/cit&gt;</pre>

</div>

</div>

#### &lt;bibl&gt; ####

The &lt;bibl&gt; element is used to encode individual items in the bibliography for the article. In the future, most bibliographic items will be stored in a comprehensive bibliographic database and their data will be extracted and imported automatically into DHQ articles. However, all items will be represented by a &quot;stub&quot; &lt;bibl&gt; element, typically carrying an attribute that will point to the full bibliographic record in the database. Some items may be unsuitable for inclusion in Biblio, either because they are too odd or because they are too article-specific (e.g. &quot;Personal interview with the author, June 2008&quot;). These should receive a full bibliographic entry in the article itself.

The &lt;bibl&gt; element carries three attributes:

* @xml:id, which provides a unique identifier so that references in the text can point to their bibliographic item
* @label, which provides a string that can be automatically printed in the text as a reference (e.g. &quot;Liu 2008&quot;)
* @key, whose value is used as a lookup/link to the Biblio database.

The value of @xml:id should take the form lastnameYYYY, where YYYY is the four-digit year of publication. If there is more than one item by the same author in the same year, then letters may be used for disambiguation: smith2008a, smith2008b, etc. ID values should always be all lower case and should not contain diacritics or punctuation. For multi-author items, use the last name of the first author only.

The value of the @label attribute should be the label that will be displayed in the text when the item is cited, e.g. Smith 2008. The label should be the last name(s) of the authors plus the four-digit year of publication, separated by a space, without a comma. For example:

* Smith 2008
* Smith and Jones 2008
* Smith et al. 2008
* Sinclair-Smith 2008

The value of @key is typically the same as @xml:id, unless the disambiguation characters within the DHQ article are different from those used within Biblio.

#### &lt;ptr&gt; ####

The &lt;ptr&gt; element is an empty element, used for internal bibliographic references and certain external URIs. Its @loc attribute can be used to provide a page number or page range (for printed sources) or a section or paragraph number (for online sources).

The &lt;ptr&gt; element is used in three cases:

* For simple internal references to bibliographic items, in cases where the link text can be automatically generated from the @label attribute on &lt;bibl&gt; and the @loc attribute on &lt;ptr&gt; (e.g. &quot;Smith 2008, 19&quot;). The @target attribute on &lt;ref&gt; contains the @xml:id of the targeted bibl, preceded by a hash mark (#): e.g. &lt;ptr target=&quot;#smith2008&quot;/&gt;. In cases where the author wants to supply some additional text for the link (e.g. &quot;see Smith's excellent introduction, especially page 19&quot;) the &lt;ref&gt; element should be used instead of &lt;ptr&gt;.
* For simple references to external URIs from within the bibliography. In these cases, the @target attribute on ref carries the full URI (including the protocol: &quot;http://&quot;, etc.).
* For references to the DHQ "annex", which is where author-supplied code/components that DHQ does not support are stored. We encode these references as &lt;ptr type="dhq-annex-embed"&gt;. The @target attribute is used to point to the relevant code or object to be embedded, which is stored in the annex. 

For display purposes, the information encoded with &lt;ptr&gt; will be presented either as a URL (in the case of external targets) or as the formatted label of a bibliographic reference (in the case of internal pointers to the bibliography). If there is a value for @loc, the display will include that information as well; for instance:

&lt;ptr target=&quot;jones1999&quot; loc=&quot;4&quot;/&gt;would display as [Jones 1999, 4]. &lt;ptr target=&quot;http://www.digitalhumanities.org&quot;/&gt;will be presented as *&lt;http://www.digitalhumanities.org&gt;*.

For values of @loc that are not simple page numbers, a prefix should be included that indicates what kind of reference number is being used: for instance, &quot;para. 1&quot; or &quot;section 3.2&quot; or &quot;item 6&quot;. The value of @loc will be displayed exactly as encoded.

#### &lt;ref&gt; ####

The &lt;ref&gt; element is very similar to &lt;ptr&gt;, but it must contain content. It is used for several purposes:

* cases where the wording of a bibliographic reference is significant and needs to be preserved. For instance, &quot;McGann 2006, 16 (emphasis in original)&quot;. In these cases, page number information needs to be represented in the content of &lt;ref&gt; as well as on @loc, so that it is accessible to readers and for processing.
* references to external URIs in the body of the article. In some of these cases, the URI should appear both in the content and in the value of @target. In other cases, it may be more appropriate to put the name of the site or page instead of a URI in the content of &lt;ref&gt;; see stylistic note below.
* internal cross-references to other sections, notes, etc. in the DHQ article or in other DHQ articles. In these cases, the @target attribute should contain the @xml:id of the element being pointed to (e.g. &lt;ref target=&quot;#figure01&quot;&gt;Figure 1, below&lt;/ref&gt;).

The ref element also carries a @loc attribute; although this is not used for display, it can be used for analysis and to ensure that the page reference is captured in a formal manner.

For example: &lt;ref target=&quot;jones1999&quot; loc=&quot;note 14&quot;&gt;See Jones 1999, note 14&lt;/ref&gt; &lt;ref target=&quot;http://www.wikipedia.org&quot;&gt;Wikipedia&lt;/ref&gt;

For references to external URIs, &lt;ref&gt; works just like an HTML link; the author provides the text that will be inserted into the anchor of the resulting hyperlink. DHQ house style stipulates that where the URL is unfamiliar or difficult to discover, or where the reference is to a very specific page on a site, the URL should be included as the content of &lt;ref&gt; so that it remains visible if the reader prints the DHQ page; for URLs that are very familiar or easy to discover (e.g. the New York Times, major funding agencies, etc.) the name of the site be used instead to reduce clutter on the page.

The &lt;ref&gt; element may also be used without a target at all. In this case, no link will be generated. This is appropriate for references that are not to specific published items but to works that have conventionalized citation systems (e.g. Homer and most classical texts, the Bible and other scriptural texts), or that are not available in published form at all (e.g. private communications to the author, keynote lectures, etc.). In these cases, &lt;ref&gt; is used with a @type attribute whose value is &quot;offline&quot;, indicating that there is neither a bibliographic citation nor a URL available.

Where a citation accompanies an epigraph, it may be desirable for aesthetic reasons to give the bibliographic information in a more extended form (i.e. not the abbreviated &quot;Emerson 1971&quot; but the more extensive &quot;Emerson, The American Scholar&quot;. In these cases, the desired display text should be encoded as the content of &lt;ref&gt;, and the target attribute should point to the &lt;bibl&gt; element in the usual way.

### Figures, Tables, Media ###

#### &lt;figure&gt; ####

Figures are encoded with the &lt;figure&gt; element. It contains several child elements:

* an optional &lt;head&gt; containing whatever text the author has supplied to describe the figure (a heading with the figure number will be automatically generated and any author-supplied heading will be appended to this)
* a required &lt;figDesc&gt; containing a brief description of the figure, to be used when the figure itself cannot be viewed
* a required &lt;graphic&gt; element contains a @url attribute which points to the relevant image file. The file path is &lt;graphic url=&quot;resources/images/figure01.png&quot;/&gt;

Each &lt;figure&gt; element should carry a unique identifier (@xml:id) to permit cross-referencing. The value of the identifier should be &quot;figure01&quot;, &quot;figure02&quot;, etc. for ease of proofreading.

Image files should be named figure01.jpg (etc.).

#### &lt;figDesc&gt; ####

The &lt;figDesc&gt; element contains a short description of the accompanying figure, to be used when the image itself cannot be viewed or displayed. DHQ typically supplies the contents of &lt;figDesc&gt; but in cases where specialized knowledge is required the author should supply a description.

#### &lt;graphic&gt; ####

The &lt;graphic&gt; element is an empty element; it carries a @url attribute that points to the relevant image file. It should use a relative path and point to the resources directory for the article, as in the example below. To control the size of the image, use the @style attribute and include a CSS height property with a value that gives the number of pixels, as in the example below.

<div class="code panel" style="border-width: 1px;">

<div class="codeContent panelContent">

<pre class="code-java">&lt;figure&gt;
&lt;graphic url=&quot;resources/images/figure01.jpg&quot; style=&quot;height: 100px;&quot;/&gt;
&lt;/figure&gt;</pre>

</div>

</div>

#### &lt;dhq:caption&gt; ####

The &lt;dhq:caption&gt; element is now deprecated in favor of &lt;head&gt;. The following information is provided for historical purposes only. &lt;dhq:caption&gt; was a DHQ-specific element used to encode captions (of figures, tables, and examples). It may contain plain text with phrase-level elements, or a series of paragraphs. The content is supplied by the author; if none is supplied, the element is not needed. This element was only used for captions that contain significant internal structure (such as paragraphing).

#### &lt;media&gt; ####

Video materials are hosted on DHQ's Vimeo channel (preferred) or on YouTube. In the article, a &lt;figure&gt; element is used with a &lt;media&gt; element pointing to the Vimeo link. The height and width of the video are specified to avoid excess white space, using @height and @width on the &lt;media&gt; element:

<div class="code panel" style="border-width: 1px;">

<div class="codeContent panelContent">

<pre class="code-java"><figure>
   <head>Locating Grid Technologies: Performativity, Place, Space: Challenging the Institutionalized Spaces of e-Science (2cam2). This camera points towards the rear of the Physics INSORS grid node. The camera is placed to the right of the room space.</head>
   <figDesc>A video showing a dance performance</figDesc>
   <media mimeType="video/mp4" url="https://player.vimeo.com/video/9561872" width="640" height="360"/>
</figure>
</pre>

</div>

</div>


 <nowiki>
<figure>
   <head>Locating Grid Technologies: Performativity, Place, Space: Challenging the Institutionalized Spaces of e-Science (2cam2). This camera points towards the rear of the Physics INSORS grid node. The camera is placed to the right of the room space.</head>
   <figDesc>A video showing a dance performance</figDesc>
   <media mimeType="video/mp4" url="https://player.vimeo.com/video/9561872" width="640" height="360"/>
</figure>
</nowiki>

If the video is hosted on YouTube, the @height and @width are not necessary. In some situations, the author may want to embed a video in a place where the heading is not desirable. In that case, the &lt;media&gt; element can be used on its own. This should be treated as an edge case (since the &lt;figDesc&gt; potentially provides important accessibility information).

#### &lt;dhq:passThroughCode&gt; ####

In situations where the author includes HTML code (or potentially other code) that needs to be executed (and hence needs to be embedded in the TEI markup and passed through for execution to the HTML output) DHQ has created an element &lt;dhq:passThroughCode&gt;. This element can contain any well-formed fragment of XHTML code. This element can be treated as analogous to &lt;dhq:example&gt; and can go in the same kinds of places: either within or between paragraphs. However, if it needs a DHQ caption/heading it can also go inside a &lt;dhq:example&gt; element, with a &lt;head&gt; as the first child. The @lang attribute (not @xml:lang) indicates what formal language, such as XHTML, the code in question is expressed in. The @rend attribute indicates whether the code sample should be treated as an inline or block element. Typical uses for this element include:

* embedded iFrames (for instance, to embed maps, visualizations, examples from other sites)
* embedded interactive forms that communicate with other online resources (as illustrated in the example below)

The &lt;dhq:passThroughCode&gt; element should 'not' be used to embed videos hosted on YouTube or Vimeo; those should be encoded with &lt;media&gt;.

For all embedded iFrames, the following code should be included as the content of the iFrame element:

<div class="code panel" style="border-width: 1px;">

<div class="codeContent panelContent">

<pre class="code-java"><p>Your browser does not support iframes. Embedded document may be 
   found at <a href="[link to iframe source]">[link to iframe source]</a>
</p></pre>

</div>

</div>
 <nowiki><p>Your browser does not support iframes. Embedded document may be 
   found at <a href="[link to iframe source]">[link to iframe source]</a>
</p></nowiki>

<div class="code panel" style="border-width: 1px;">

<div class="codeContent panelContent">

<pre class="code-java"><dhq:passThroughCode lang="xhtml" rend="block">
  <div xmlns="http://www.w3.org/1999/xhtml">
   <form action="http://romanrepublic.ac.uk/rdf/repositories/dprr/query" target="_blank">
     <fieldset>
       <textarea id="query" name="query" rows="16" cols="80" wrap="soft">
         PREFIX vocab: &lt;http://romanrepublic.ac.uk/rdf/ontology#&gt;
                select ?name ?officeName 
                where { 
                  ?person a vocab:Person;
                    vocab:hasName ?name;
                    vocab:isSex &lt;http://romanrepublic.ac.uk/rdf/entity/Sex/Female&gt;.
                  ?assertion a vocab:PostAssertion;
                     vocab:isAboutPerson ?person;
                     vocab:hasOffice ?office.
                  ?office vocab:hasName ?officeName
} </textarea>
        <input type="hidden" name="ref" value="text"/>
        <input type="hidden" name="queryLn" value="SPARQL"/>
        <input type="hidden" name="limit_query" value="0"/>
        <br/>
        <input id="exec" type="submit" value="Execute"/>
      </fieldset>
    </form>
  </div>
  </dhq:passThroughCode>
</pre>

</div>

</div>
 <nowiki>
<dhq:passThroughCode lang="xhtml" rend="block">
  <div xmlns="http://www.w3.org/1999/xhtml">
   <form action="http://romanrepublic.ac.uk/rdf/repositories/dprr/query" target="_blank">
     <fieldset>
       <textarea id="query" name="query" rows="16" cols="80" wrap="soft">
         PREFIX vocab: &lt;http://romanrepublic.ac.uk/rdf/ontology#&gt;
                select ?name ?officeName 
                where { 
                  ?person a vocab:Person;
                    vocab:hasName ?name;
                    vocab:isSex &lt;http://romanrepublic.ac.uk/rdf/entity/Sex/Female&gt;.
                  ?assertion a vocab:PostAssertion;
                     vocab:isAboutPerson ?person;
                     vocab:hasOffice ?office.
                  ?office vocab:hasName ?officeName
} </textarea>
        <input type="hidden" name="ref" value="text"/>
        <input type="hidden" name="queryLn" value="SPARQL"/>
        <input type="hidden" name="limit_query" value="0"/>
        <br/>
        <input id="exec" type="submit" value="Execute"/>
      </fieldset>
    </form>
  </div>
  </dhq:passThroughCode>
</nowiki>


#### &lt;list&gt;, &lt;item&gt; ####

The &lt;list&gt; element is used to encode lists of all kinds. It contains one or more &lt;item&gt; elements. Its @type attribute takes the following values:

* &quot;ordered&quot;: generates numbered labels
* &quot;unordered&quot;: generates bullet labels
* &quot;gloss&quot;: formats the contents of label
* &quot;simple&quot;: no labels at all

#### &lt;table&gt;, &lt;row&gt;, &lt;cell&gt; ####

The &lt;table&gt; element is used to encode tables. It contains a series of &lt;row&gt; elements, each of which contains one or more &lt;cell&gt; elements. It may also contain an optional &lt;head&gt;. The &lt;head&gt; element must be inserted as the first child of &lt;table&gt; in order for it to validate correctly (see below for example).  The optional &lt;dhq:caption&gt; is currently deprecated and will not display.

<div class="code panel" style="border-width: 1px;">

<div class="codeContent panelContent">

<pre class="code-xml">&lt;table&gt;
   &lt;head&gt;Table Name/Description&lt;/head&gt;
      &lt;row&gt;
         &lt;cell&gt;&lt;/cell&gt;
      &lt;/row&gt;
&lt;/table&gt;</pre>

</div>

</div>
To identify a given row as a header row (or to identify a given cell as a label for the row it appears in), use the @role attribute, with the value &quot;label&quot;:

<div class="code panel" style="border-width: 1px;">

<div class="codeContent panelContent">

<pre class="code-java">&lt;row role=&quot;label&quot;&gt;
   &lt;cell role=&quot;label&quot;&gt;
&lt;row&gt;</pre>

</div>

</div>

To enable a cell to span across multiple columns, use the @cols attribute and the number of columns to be spanned. This will reduce the number of &lt;cell&gt; elements in that row; so if a table has (for example) six columns and one of them needs to span three columns, the enclosing &lt;row&gt; should have only four &lt;cell&gt; elements.

<div class="code panel" style="border-width: 1px;">

<div class="codeContent panelContent">

<pre class="code-java">&lt;row&gt;
   &lt;cell cols=&quot;6&quot;&gt;
&lt;/row&gt;</pre>

</div>

</div>


Rows and cells identified as &quot;label&quot; will be formatted in bold type.

The &lt;p&gt; element is not permitted inside table cells; however, to force a line break (e.g. to have multiple sub-items within a cell) you can force a line break with the &lt;lb/&gt; element:

<div class="code panel" style="border-width: 1px;">

<div class="codeContent panelContent">

<pre class="code-java">&lt;cell&gt;
Humanities
&lt;lb/&gt;Social Sciences
&lt;lb/&gt;Natural Sciences
&lt;/cell&gt;
</pre>

</div>

</div>

## Specialized encoding situations ##

### Encoding major post-publication revisions to articles ###

When a significant revision to an article is required after the article has been published, we create an archived copy of the original version, and use &lt;dhq:revisionNote&gt; to describe the change(s) made. (Changes can be made silently to articles while they are in public preview, so this policy chiefly affects articles that have been in publication for more than a few months.)

Minor corrections such as fixing typos can be made silently, but substantive changes that affect the information provided (and might create an impression of inaccuracy in works that cite the article if changed silently) should use the revisionNote approach. To do this:

* save a copy of the article with a numeric suffix: e.g. 000164_01.xml (and change the article ID in the article metadata as well). This is the original version of the article. 
* in the &lt;publicationStmt&gt; of the original article, add a &lt;dhq:revisionNote&gt; containing a brief description of the change
* in the &lt;publicationStmt&gt; of the revised article (e.g. 000164.xml), add a &lt;dhq:revisionNote&gt; containing a brief description of the change, and an internal link (using &lt;ref&gt;) to the site of the change. To create the link add an xml:id (or use an existing xml:id) on the element most closely associated with the change: for instance, if a bibliographic citation has been added or changed materially, use the xml:id of the &lt;bibl&gt;. If a footnote has been added or modified, add an xml:id to the &lt;note&gt; element. The @target of &lt;ref&gt; will point to this id. If the text of a paragraph has been materially changed, put the xml:id on the &lt;p&gt; element.

Articles 000164.xml and 999882.xml provide examples of this encoding.

### Encoding "live" code with dhq:passThroughCode###

In situations where the author includes HTML code (or potentially other code) that needs to be executed (and hence needs to be embedded in the TEI markup and passed through for execution to the HTML output) DHQ has created an element &lt;dhq:passThroughCode&gt;. This element can contain any well-formed fragment of XHTML code. This element can be treated as analogous to &lt;dhq:example&gt; and can go in the same kinds of places: either within or between paragraphs. However, if it needs a DHQ caption/heading it can also go inside a &lt;dhq:example&gt; element, with a &lt;head&gt; as the first child. The @lang attribute (not @xml:lang) indicates what formal language, such as XHTML, the code in question is expressed in. The @rend attribute indicates whether the code sample should be treated as an inline or block element. Typical uses for this element include:

* embedded iFrames (for instance, to embed maps, visualizations, examples from other sites)
* embedded interactive forms that communicate with other online resources (as illustrated in the example below)

For all embedded iFrames, the following code should be included as the content of the iFrame element:

 <nowiki><p>Your browser does not support iframes. Embedded document may be 
   found at <a href="[link to iframe source]">[link to iframe source]</a>
</p></nowiki>

 <nowiki>
<dhq:passThroughCode lang="xhtml" rend="block">
  <div xmlns="http://www.w3.org/1999/xhtml">
   <form action="http://romanrepublic.ac.uk/rdf/repositories/dprr/query" target="_blank">
     <fieldset>
       <textarea id="query" name="query" rows="16" cols="80" wrap="soft">
         PREFIX vocab: &lt;http://romanrepublic.ac.uk/rdf/ontology#&gt;
                select ?name ?officeName 
                where { 
                  ?person a vocab:Person;
                    vocab:hasName ?name;
                    vocab:isSex &lt;http://romanrepublic.ac.uk/rdf/entity/Sex/Female&gt;.
                  ?assertion a vocab:PostAssertion;
                     vocab:isAboutPerson ?person;
                     vocab:hasOffice ?office.
                  ?office vocab:hasName ?officeName
} </textarea>
        <input type="hidden" name="ref" value="text"/>
        <input type="hidden" name="queryLn" value="SPARQL"/>
        <input type="hidden" name="limit_query" value="0"/>
        <br/>
        <input id="exec" type="submit" value="Execute"/>
      </fieldset>
    </form>
  </div>
  </dhq:passThroughCode>
</nowiki>

### Encoding audiovisual materials ###

Audio materials are hosted locally: the audio file itself (MP3 preferred) is stored in the article's resources directory: /resources/audio/filename.mp3. 

In the article, a &lt;ref&gt; element is used to point to the audio file, e.g.:

 <nowiki>
<p>Click for the accompanying <ref target="resources/audio/john_unsworth.MP3">audio interview</ref>.</p>
</nowiki>


Video materials are hosted on DHQ's Vimeo channel (preferred) or on YouTube. In the article, a &lt;figure&gt; element is used with a &lt;media&gt; element pointing to the Vimeo link. The height and width of the video are specified to avoid excess white space, using @height and @width on the &lt;media&gt; element:

 <nowiki>
<figure>
   <head>Locating Grid Technologies: Performativity, Place, Space: Challenging the Institutionalized Spaces of e-Science (2cam2). This camera points towards the rear of the Physics INSORS grid node. The camera is placed to the right of the room space.</head>
   <figDesc>A video showing a dance performance</figDesc>
   <media mimeType="video/mp4" url="https://player.vimeo.com/video/9561872" width="640" height="360"/>
</figure>
</nowiki>

If the video is hosted on YouTube, the @height and @width are not necessary. In some situations, the author may want to embed a video in a place where the heading is not desirable. In that case, the &lt;media&gt; element can be used on its own. This should be treated as an edge case (since the &lt;figDesc&gt; potentially provides important accessibility information).

### Special characters ###

Any Unicode character may be included directly in the data for a DHQ file. If the character can be typed directly, that is ideal. If not, then it can be represented as a numeric character reference, using the Unicode code point for the character being represented. For example, to represent an e with an acute accent:

Typed directly: é Unicode, using the decimal notation: é Unicode, using the hexadecimal notation: é

Accented characters should not be used in @id values.

A list of commonly occurring diacritics and other special characters:

<code>em-dash</code> (used as a punctuational dash): option-shift-hyphen on a Macintosh keyboard<br />
<code>en-dash</code> (used for number ranges): option-hyphen on a Macintosh keyboard<br />
<code>à: &amp;</code><code>#x00E0;</code><br />
<code>á: &amp;</code><code>#x00E1;</code><br />
<code>â: &amp;</code><code>#x00E2;</code><br />
<code>ã: &amp;</code><code>#x00E3;</code><br />
<code>ä: &amp;</code><code>#x00E4;</code><br />
<code>è: &amp;</code><code>#x00E8;</code><br />
<code>é: &amp;</code><code>#x00E9;</code><br />
<code>ê: &amp;</code><code>#x00EA;</code><br />
<code>ë: &amp;</code><code>#x00EB;</code><br />
<code>ì: &amp;</code><code>#x00EC;</code><br />
<code>í: &amp;</code><code>#x00ED;</code><br />
<code>î: &amp;</code><code>#x00EE;</code><br />
<code>ï: &amp;</code><code>#x00EF;</code><br />
<code>ò: &amp;</code><code>#x00F2;</code><br />
<code>ó: &amp;</code><code>#x00F3;</code><br />
<code>ô: &amp;</code><code>#x00F4;</code><br />
<code>õ: &amp;</code><code>#x00F5;</code><br />
<code>ö: &amp;</code><code>#x00F6;</code><br />
<code>ù: &amp;</code><code>#x00F9;</code><br />
<code>ú: &amp;</code><code>#x00FA;</code><br />
<code>û: &amp;</code><code>#x00FB;</code><br />
<code>ü: &amp;</code><code>#x00FC;</code><br />
<code>ñ: &amp;</code><code>#x00F1;</code>

### Mathematical Expressions ###
We encode mathematical expressions using either ASCIIMath, TeX, or MathML. Knowledgeable authors may submit articles that use MathML or TeX, in which case we can use that code directly. 

Currently (starting April 2020) ASCIIMath is deprecated, because the code to support it in MathJax (the display engine) has not yet been updated. The advice below will apply once the updates have been made. For the time being, we should use TeX or MathML instead.

If we are encoding mathematical expressions ourselves, we should use ASCIIMath, particularly if the expressions are short and simple. Full documentation for ASCIIMath is here: http://asciimath.org. Full documentation for MathML is here: https://developer.mozilla.org/en-US/docs/Web/MathML and a good tutorial is here: http://danielscully.co.uk/projects/mathml-guide/subsuperscripts.php. There is also a sample encoded document in the DHQ templates area in Subversion (TEI_MathJax_sample.xml), and another sample (article 999888.xml) which is visible in the internal preview area. Below we cover the basic encoding that surrounds the mathematical expression, and some of the most common components.

Mathematical expressions should be encoded within the &lt;formula&gt; element.
The notation attribute indicates which notation is being used:
* notation="asciimath"
* notation="tex"
* notation="mathml"

The rend attribute indicates whether the mathematical expression is to be rendered inline (flowed in with the rest of the text) or as a separate block with whitespace surrounding it:
* rend="inline"
* rend="block"

#### ASCIIMath (deprecated for the time being) ####
For expressions encoded with ASCIIMath, each expression must begin and end with the ` character. This delimiter is a signal to the JavaScript that processes the display, letting it know which parts of the code are ASCIIMath.

Example: &lt;formula notation="asciimath" rend="inline"&gt;`ax^2 + bx + c = 0`&lt;/formula&gt;

ASCIIMath is currently deprecated for DHQ, pending an update to the ASCIIMath code that is included in MathJax.

#### TeX ####
For expressions encoded with TeX, inline expressions must begin with \( and end with \) (i.e. escaped parentheses). Block-level expressions must begin and end with a double dollar sign ($$). These delimiters are a signal to the JavaScript that processes the display, letting it know which parts of the code are TeX.

Examples: 

&lt;formula notation="tex" rend="inline"&gt;\(ax^2 + bx + c = 0\)&lt;/formula&gt;

&lt;formula notation="tex" rend="block"&gt;$$ax^2 + bx + c = 0$$&lt;/formula&gt;

#### MathML ####
For expressions encoded with MathML, no special delimiters are needed, but within the &lt;formula&gt; element the MathML encoding must be enclosed within a &lt;m:math&gt; element.

Example:

&lt;formula notation="mathml" rend="inline"&gt;
 &lt;m:math&gt; &lt;m:mi&gt;a&lt;/m:mi&gt;&lt;m:mo&gt;=&lt;/m:mo&gt;&lt;m:mn&gt;0&lt;/m:mn&gt;&lt;/m:math&gt;
&lt;/formula&gt;

To test MathML encoding, paste just the MathML portion into one of these sites:

https://jsbin.com/riducokufa/1/edit

https://www.ncbi.nlm.nih.gov/pmc/utils/mathtool/

and visually compare the output to the author's final submitted version. A few pointers to remember:

* The MathML namespace needs to be declared on the root element
* The MathML encoding itself needs to EITHER have the MathML namespace on every MathML element, or needs to have a prefix declared (and used on every MathML element), or needs to declare the namespace on every &gt;math&lt; element (in which case the prefix is not needed for the child elements).

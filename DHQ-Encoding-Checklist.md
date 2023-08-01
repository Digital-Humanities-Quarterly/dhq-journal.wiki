# Checklist for Encoding
The following is a checklist of things to look for as you encode document for DHQ. New encoders should consult this checklist ahead of encoding. More experienced encoders should treat this as a reference to check their work against after encoding. [See below for the completion checklist](#completing-the-encoding-process).

***

## TEI-Garage Conversion Artifacts
If converting via TEI-Garage, you may need to do significant cleanup of the resulting xml file. The following are some possible conversion artifacts that should be addressed, and there may be others not listed here:

* `<p type="endnote text">` or `<p type="footnote text">` around the content of notes
* convert all `<hi rend="bold">`, etc., to semantic markup
* remove `<hi rend="endnote reference">` (or `"annotation reference"`, `"footnote reference"` etc. as appropriate)
* remove `@place` from `<note>`
* remove unnecessary attributes from `<graphic>` (anything except `@url`)
* remove `<desc>` inside `<figure>` once no longer needed (and likely converted to `<head>`)

## DHQ-Supported Semantic Markup Features
In addition to removing the above artifacts, the following features should be encoded:

* All titles should be encoded as `<title>`. Use `@rend` to distinguish between titles rendered in italics, in quotation marks, or with no rendition
* Any technical terms (or words which are treated as special terms, even if not strictly technical) should be encoded with `<term>`
* Any foreign-language words should be encoded with `<foreign>` and given a value for `@xml:lang` according to [ISO 639-1 standards](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) (or ISO639-3 if necessary)
* Any words or phrases that have attention drawn to them for other reasons (e.g. ironic distance, words being discussed as words) should be encoded with `<q>`
* Any words or phrases that are deliberately given rhetorical emphasis should be encoded with `<emph>`
* Any inline segments of computer code should be encoded with `<code>`
* Any block-level chunks of computer code should be encoded with `<eg>`
* Any references to XML elements, attributes, or values should be encoded with `<gi>`, `<att>`, or `<val>`
* Any links to online resources should be encoded with `<ref>`. The content of `<ref>` may be a text phrase, in cases where the URL is obvious (for instance, New York Times or Wikipedia) or very long. In cases where the URL is not obvious or where the link is to a specific page, the URL should be given in the content of `<ref>`. In all cases, the URL should also be given in the content of `@target`.
* Any inline citations should be encoded with `<ptr>`. The `@target` attribute points to the `@xml:id` of the relevant `<bibl>` element in the bibliography.
* Any quotations should be encoded with `<quote>`. The `@rend` attribute indicates whether the quote is inline or block. If the quote is accompanied by a citation, the quote and the citation are enclosed together within `<cit>` without a space between the `<quote>` and `<ptr>` or `<ref>` elements. The `<quote>` element should have a `@source` attribute that points to the appropriate `<bibl>` element.
* Any footnotes or endnotes should be encoded at the point of attachment with `<note>`. Any bibliographic references within the notes should be moved into the bibliography. Notes should be used only for prose comments. Any note which consists solely of a bibliographic reference can be eliminated or converted into a `<ptr>`.
* Any lists should be encoded with `<list>` and `<item>`. By default, lists are considered to be unordered, but the `@type` attribute can be used to indicate that a list is ordered (i.e. `type="numbered"`).

## Encoding Article Keywords
When entering article metadata such as author names, author bios, etc., you should also encode the appropriate keywords for the article. Author-defined keywords are found in OJS under **Publication** → **Metadata**. Suggestions for DHQ-controlled keywords from the author(s) may also be found there, preceded by a \#.

* Author-defined keywords are entered verbatim as child elements of `<keywords scheme="#authorial_keywords">`
** Each keyword is entered invididually as an `<item>` of a `<list>`
* DHQ-controlled keywords are entered using the pre-set vocabulary as child elements of `<keywords scheme="#dhq_keywords">`
** Each keyword is entered invididually as a `<term>` element where `@corresp` is equal to the `@xml:id` of the related keyword `<category>` in [taxonomy.xml](https://github.com/Digital-Humanities-Quarterly/dhq-journal/blob/main/common/xml/taxonomy.xml)
* Here is an example of encoding both types of keywords:
```<profileDesc>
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
```
## Helpful Default Oxygen Commands

|Command|Mac|PC|
|:---:|:---:|:---:|
|Surround text with tags:| `Command`+`e` |`Ctrl`+`e`|
|Insert new element:|&lt;|&lt;|
|Split element:|`Control`+`Option`+`d`|`Alt`+`Shift`+`d`|


***

## Completing the Encoding Process
Ask yourself the following questions before considering the encoding process complete:

* Is your DHQ-TEI document both well formed and valid?
** Is the entire document structure accurately represented in the nesting of `<div>` elements?
** Are all headings encoded with `<head>`?
** Have all italicized words been accurately captured with appropriate elements?
* Is the header metadata complete (i.e. author bio, abstract, volume, issue, both types of keywords...)
* Did you apply DHQ Transformation Scenario to Preview article's HTML view?
* Did you commit your changes from working copy to repository?
* Did you move the item into the TOC internal preview?
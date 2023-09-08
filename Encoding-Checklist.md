The following is a checklist of things to look for as you encode document for DHQ. New encoders should consult this checklist ahead of encoding. More experienced encoders should treat this as a reference to check their work against after encoding. [See below for the completion checklist](#completing-the-encoding-process).

***

# TEI-Garage Conversion Artifacts
If converting via TEI-Garage, you may need to do significant cleanup of the resulting xml file. The following are some possible conversion artifacts that should be addressed, and there may be others not listed here:

* `<p type="endnote text">` or `<p type="footnote text">` around the content of notes
* convert all `<hi rend="bold">`, etc., to semantic markup
* remove `<hi rend="endnote reference">` (or `"annotation reference"`, `"footnote reference"` etc. as appropriate)
* remove `@place` from `<note>`
* remove unnecessary attributes from `<graphic>` (anything except `@url`)
* remove `<desc>` inside `<figure>` once no longer needed (and likely converted to `<head>`)

# DHQ-Supported Semantic Markup Features
In addition to removing the above artifacts, the following features should be encoded:

* All titles should be encoded as `<title>`. Use `@rend` to distinguish between titles rendered in italics, in quotation marks, or with no rendition
* Any technical terms (or words which are treated as special terms, even if not strictly technical) should be encoded with `<term>`
* All material enclosed within quotation marks should be encoded either with `<quote>` or `<said>`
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

# Encoding Article Keywords
Please do not forget to encode DHQ Topic Keywords or author-defined keywords. If you do not know how to encode keywords, see the [encoding documentation guidance](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#encoding-article-keywords).
# Helpful Default Oxygen Commands

|Command|Mac|PC|
|:---:|:---:|:---:|
|Surround text with tags:| `Command`+`e` |`Ctrl`+`e`|
|Insert new element:|&lt;|&lt;|
|Split element:|`Control`+`Option`+`d`|`Alt`+`Shift`+`d`|


***

# Completing the Encoding Process
Ask yourself the following questions before considering the encoding process complete:

* Is your DHQ-TEI document both well formed and valid?
    * Is the entire document structure accurately represented in the nesting of `<div>` elements?
    * Are all headings encoded with `<head>`?
    * Have all italicized words been accurately captured with appropriate elements?
* Is the header metadata complete (i.e. author bio, abstract, volume, issue, both types of keywords...)
* Did you apply DHQ Transformation Scenario to Preview article's HTML view?
* Did you commit your changes from working copy to repository?
* Did you move the item into the TOC internal preview?
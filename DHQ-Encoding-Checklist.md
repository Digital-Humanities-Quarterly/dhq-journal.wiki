## Checklist for Encoding ##

The following is a checklist of things to look for in the encoded document.

**If converting via OxGarage, you may need to do significant cleanup of the resulting TEI. The following are some possible conversion artifacts that should be addressed, and there may be others not listed here:**

* &lt;p type=&quot;endnote text&quot;&gt; or &lt;p type=&quot;footnote text&quot;&gt; around the content of notes
* convert all &lt;hi rend=&quot;bold&quot;&gt;, etc., to semantic markup
* remove &lt;hi rend=&quot;endnote reference&quot;&gt; (or &quot;annotation reference&quot;, &quot;footnote reference&quot; etc. as appropriate)
* remove @place from &lt;note&gt;
* remove unnecessary attributes from &lt;graphic&gt; (anything except @url)
* remove &lt;desc&gt; inside &lt;figure&gt; once no longer needed

**In addition, the following features should be encoded:**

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

**Ask yourself the following questions before considering the encoding process complete:**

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

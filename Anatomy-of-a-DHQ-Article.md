# The Basic Structure of a DHQ Article
A DHQ article consists of two major pieces: the TEI header (&lt;teiHeader&gt;) and the article text (&lt;text&gt;). The header contains all of the article metadata, and is structured exactly the same way from article to article. The article template contains boilerplate for the header, so you just need to fill in the missing information as indicated by the comments. The main text has some additional components within it:
* the &lt;front&gt; element contains the article abstract and a short teaser. The abstract is often included with the article manuscript, but a current version will be available in the DHQ Author Information spreadsheet (in the Google drive). The teaser is a short (a few words or a sentence at most) and engaging tag line for the article, suitable for circulating on social media. The teaser is also available in the author information spreadsheet.
* the &lt;body&gt; element contains the main text of the article, from the introduction to the conclusion. 
* the &lt;back&gt; element contains the article bibliography, and also any appendices. 

If you converted the article using TEIGarage, this front/body/back structure should be in place, but check to be sure. If you are encoding the article by hand, as you start encoding the article you should focus first on this overall structure before adding any content. 

Within the &lt;body&gt; element, the overall structure of the article is encoded with &lt;div&gt;: each major section of the article should be encoded as a separate &lt;div&gt; element. This element can nest inside itself to represent sections, subsections, sub-subsections, and so forth as needed. In most articles, this section structure is signaled explicitly with headings, and if a heading is present in the article then that necessarily means that a new division (and hence a new &lt;div&gt; element) begins there. In some articles, the author may not use headings but might include section dividers such as asterisks, lines, or other graphical signals. Some articles may not have any internal divisions, in which case paragraphs can be nested directly within &lt;body&gt; and no &lt;div&gt; is necessary. (This is rare.) As you start encoding the article (whether converted with TEIGarage or encoded by hand) you should verify that the &lt;div&gt; structure is accurate before proceeding with any other encoding. 

# Structural Features
Once the overall division structure is in place, the next layer to focus on is the "chunk" level: mid-sized structures at the level of a paragraph or block. These include (links will take you to the DHQ encoding documentation):
* [figures](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#figure)
* [tables](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#table-row-cell)
* [lists](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#list-item)
* [examples](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#dhqexample)
* [block quotations](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#quote)
* [notes](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#note)

# Small-scale Features
The final layer of encoding is focused on individual words and phrases that are notable either because they serve a specialized function, or because they carry some particular formatting that needs to be expressed. Whenever possible, if a word or phrase in the original manuscript has special formatting (bold, italic, quotation marks, etc.), the encoding should reflect the _function_ of that formatting, rather than simply recording its presence. Most of DHQ's phrase-level encoding captures the semantics of such words/phrases:
* specialized terms: encode with &lt;term&gt; 
* titles: encode with &lt;title&gt; and use @rend to indicate whether the title is italicized or in quotation marks
* inline quotations: encode with &lt;quote rend="inline"&gt;
* citations: encode with &lt;ptr&gt; or &lt;ref&gt; (see the section on [Quotation and Citation](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#quotation-and-citation) in the encoding documentation for full details)
* words that are italicized to indicate that they are in a foreign language: encode with &lt;foreign&gt;

For words that are highlighted in some way that does not fall into one of those categories (or to add exceptional formatting), we can use the &lt;hi&gt; element with a @rend attribute to express the necessary formatting. You can see examples of this encoding in the sample article (000000.xml). More detail on all of the phrase-level encoding can be found in the [encoding documentation](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#phrase-level-elements).

# Encoding the Bibliography
The bibliography or Works Cited section of a DHQ article is encoded as a &lt;listBibl&gt; located in the &lt;back&gt; element. Within the &lt;listBibl&gt; each individual entry is a separate &lt;bibl&gt;. More detailed information on encoding bibliographic entries is in the [encoding documentation](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#bibl). 

When the author references a bibliographic entry from within the flow of the article, that reference is encoded with a &lt;ptr&gt; element (or, less commonly, a &lt;ref&gt; element) whose @target attribute is a link to the appropriate &lt;bibl&gt; element. Because of this dependency, it is often most efficient to encode the bibliography first and assign @xml:id attributes to all of the &lt;bibl&gt; elements, and then go back and encode all of the &lt;ptr&gt; elements. In Oxygen, when you enter the @target attribute on &lt;ptr&gt; or &lt;ref&gt;, Oxygen will offer you a list of the available @xml:id values, which makes it easy to enter those accurately.

# Specialized Features
In addition to the common features described above, there are some special situations you may encounter; we'll just list them here so you can look out for them (links will take you to the encoding documentation):
* [embedded video](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#media)
* [mathematical expressions](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#mathematical-expressions)
* [embedded "live" code](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#dhqpassthroughcode) that needs to be executed rather than simply viewed by the reader
* [special characters](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#special-characters) that can't be easily typed from the keyboard
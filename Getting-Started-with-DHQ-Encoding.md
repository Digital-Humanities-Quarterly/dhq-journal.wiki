This page is currently under development!

# The Big Picture 
## Scope and Approach for DHQ encoding
DHQ uses a customization of the [TEI Guidelines](https://tei-c.org/release/doc/tei-p5-doc/en/html/index.html) to encode all of our journal articles. The DHQ customized schema focuses largely on features that are natural features of journal articles: metadata, headings, paragraphs, quotations, lists, figures, tables, examples, notes, citations. In addition, we include a few specialized features that are distinctive to DHQ, such as specialized encoding to embed visualizations or working program code. Our broad encoding philosophy is: 
* to focus the encoding on the _function_ of specific textual features, and to handle the _styling and presentation_ of those features through stylesheets. As a result, the encoding is generally very consistent from article to article, and there aren't many opportunities for fine-tuning the appearance of the article, or controlling things like precise positioning of images. 
* to focus on features that will either support the fundamental requirements of making the article legible, or support some potential analysis (such as a study of citation patterns).

## Workflow for Encoding
### Creating the XML File
There are two ways to create the initial XML file for DHQ article. When first learning the process, we recommend encoding entirely by hand since it gives more exposure to the markup:
* Make sure your local GitHub repository is up to date
* Check the articles directory to identify the next number in the series (e.g. 000678) and create a folder with that number
* Open the dhq-tei_template.xml file (in the templates directory) and save a copy into your new folder with the appropriate filename (e.g. 000678.xml)
* Commit your changes and push them to GitHub
* Download the article manuscript from OJS, and work your way through the article, copying and pasting the content into the appropriate XML element in the encoding file. (See below for encoding guidance.)

For more routine encoding, we make use of the [TEIGarage](https://teigarage.tei-c.org) automated conversion utility:
* Make sure your local GitHub repository is up to date.
* Check the articles directory to identify the next number in the series (e.g. 000678) and create a folder with that number on your local computer.
* Download the article manuscript from OJS, and upload it to the TEIGarage interface: click "Documents" and choose the appropriate input format (probably Microsoft Word .docx) and output format (TEI P5 XML Document), and then upload the article manuscript and click "Convert". TEIGarage will download the converted file to your computer.
* Open the converted XML file in Oxygen, and then run the "post-Oxgarage_conversion" transformation scenario. This will remove a lot of unnecessary markup and add the DHQ TEI header and metadata boilerplate.
* Save the file into the folder you created (e.g. 000678) with the appropriate filename (e.g. 000678.xml).
* Commit your changes and push them to GitHub.

### The Markup Process
Whichever approach you used to create the initial file, the goals of the markup process are the same, but the actual work flow may be different:
* If you are hand-encoding the article, it makes sense to first set up the overall structure of the document with &lt;div&gt; elements representing the major sections. During this process you can make sure that the structure of sections and subsections is accurately represented, with &lt;div&gt; nested inside &lt;div&gt; (or even further &lt;div&gt; layers!) as needed. Some articles use clear and consistent heading structures that make this easy. With others, you may need to read the article carefully to make sure you're getting the nesting correct. Once you have the overall structure in place, you can then work through from the start of the article, pasting in paragraphs and quotation blocks, and creating figures and tables as you come to them. Be careful as you work to encode any words in italics or in quotation marks with the appropriate element (see detailed encoding guidelines below and consult the [encoding documentation](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation) for full information).
* If you have converted the article using TEIGarage, the encoding of &lt;p&gt; will be in place, and some of the overall markup structure of &lt;div&gt; may also be in place, and other features such as figures and tables may be correctly encoded as well. However, you will need to check the &lt;div&gt; structure carefully to make sure that TEIGarage has interpreted the headings correctly. In some cases, there may be no &lt;div&gt;s at all, and the headings may be represented as paragraphs. In addition, phrase-level features (like titles, emphasis, and italicized terms) will need to be reviewed and encoded according to DHQ's guidelines.

### Validation
As you encode, you should validate your work at intervals. The article encoding template includes a schema reference at the top (line 2) so you can validate by typing Command-shift-v (Mac) or Control-shift-v (Windows/Linux). At first, you'll see a lot of error messages, and this is a good sign: it means that Oxygen is reading the schema and your file is saved in the right place. If you see an error message that begins "java.io.FileNotFoundException", that means that the link to the schema is broken: either because you've saved the file someplace other than the articles directory, or because the link in line 2 has been deleted or altered. Read the error messages and try to figure out what they're telling you; don't just ignore them. (An error message crib sheet will be available shortly.) When you've finished encoding the article, there should be no error message relating to the body of the article; there will still be some missing items in the article metadata, relating to the final publication of the article.

### Proofreading
Responsibility for proofreading the article is shared between the author and the managing editor. As you encode the article, if you see typographical errors, missing words, or other obvious problems, you should fix them as you go. If the article seems to have problems that require input from the author, keep notes on these and include them when you email the author at the end of the process. If there are problems that prevent you from finalizing the encoding (for instance, ambiguous division structures), you can email the author for clarification.

### Finishing Up
Once the article has been fully encoded, there are a few final steps to move it into publication:
1. Check your encoding against the [encoding checklist](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Checklist) to make sure you've covered everything.
1. Use the DHQproof transformation scenario to convert the article to HTML on your local computer, and scan through it to make sure that it matches the original manuscript. Check that the heading structure is correct, that all figures and tables are present and look OK, that images are displaying properly, and that all bibliographic references have been encoded. Fix any problems you see. This is also another opportunity to notice and fix typographical errors.
1. Add a link to the article in the internal preview area of the toc.xml file if one doesn't already exist.
1. Request a server update, which will make the article visible in our internal preview space.
1. Email the author to let them know the article is ready for their review; include any questions you've accumulated.
1. Make any changes requested by the author; if they're substantial, repeat steps 3 and 4 so that the author can confirm their changes have been made successfully.
1. Let the Publication Kwelbo know that the article is ready to be put into public preview.

## Related Resources

# The Encoding Itself
## The Basic Structure of a DHQ Article
A DHQ article consists of two major pieces: the TEI header (&lt;teiHeader&gt;) and the article text (&lt;text&gt;). The header contains all of the article metadata, and is structured exactly the same way from article to article. The article template contains boilerplate for the header, so you just need to fill in the missing information as indicated by the comments. The main text has some additional components within it:
* the &lt;front&gt; element contains the article abstract and a short teaser. The abstract is often included with the article manuscript, but a current version will be available in the DHQ Author Information spreadsheet (in the Google drive). The teaser is a short (a few words or a sentence at most) and engaging tag line for the article, suitable for circulating on social media. The teaser is also available in the author information spreadsheet.
* the &lt;body&gt; element contains the main text of the article, from the introduction to the conclusion. 
* the &lt;back&gt; element contains the article bibliography, and also any appendices. 

If you converted the article using TEIGarage, this front/body/back structure should be in place, but check to be sure. If you are encoding the article by hand, as you start encoding the article you should focus first on this overall structure before adding any content. 

Within the &lt;body&gt; element, the overall structure of the article is encoded with &lt;div&gt;: each major section of the article should be encoded as a separate &lt;div&gt; element. This element can nest inside itself to represent sections, subsections, sub-subsections, and so forth as needed. In most articles, this section structure is signaled explicitly with headings, and if a heading is present in the article then that necessarily means that a new division (and hence a new &lt;div&gt; element) begins there. In some articles, the author may not use headings but might include section dividers such as asterisks, lines, or other graphical signals. Some articles may not have any internal divisions, in which case paragraphs can be nested directly within &lt;body&gt; and no &lt;div&gt; is necessary. (This is rare.) As you start encoding the article (whether converted with TEIGarage or encoded by hand) you should verify that the &lt;div&gt; structure is accurate before proceeding with any other encoding. 

## Structural Features
Once the overall division structure is in place, the next layer to focus on is the "chunk" level: mid-sized structures at the level of a paragraph or block. These include (links will take you to the DHQ encoding documentation):
* [figures](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#figure)
* [tables](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#table-row-cell)
* [lists](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#list-item)
* [examples](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#dhqexample)
* [block quotations](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#quote)
* [notes](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#note)

## Small-scale Features
The final layer of encoding is focused on individual words and phrases that are notable either because they serve a specialized function, or because they carry some particular formatting that needs to be expressed. Whenever possible, if a word or phrase in the original manuscript has special formatting (bold, italic, quotation marks, etc.), the encoding should reflect the _function_ of that formatting, rather than simply recording its presence. Most of DHQ's phrase-level encoding captures the semantics of such words/phrases:
* specialized terms: encode with &lt;term&gt; 
* titles: encode with &lt;title&gt; and use @rend to indicate whether the title is italicized or in quotation marks
* inline quotations: encode with &lt;quote rend="inline"&gt;
* citations: encode with &lt;ptr&gt; or &lt;ref&gt; (see the section on [Quotation and Citation](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#quotation-and-citation) in the encoding documentation for full details)
* words that are italicized to indicate that they are in a foreign language: encode with &lt;foreign&gt;

For words that are highlighted in some way that does not fall into one of those categories (or to add exceptional formatting), we can use the &lt;hi&gt; element with a @rend attribute to express the necessary formatting. You can see examples of this encoding in the sample article (000000.xml). More detail on all of the phrase-level encoding can be found in the [encoding documentation](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#phrase-level-elements)

## Encoding the Bibliography
The bibliography or Works Cited section of a DHQ article is encoded as a &lt;listBibl&gt; located in the &lt;back&gt; element. Within the &lt;listBibl&gt; each individual entry is a separate &lt;bibl&gt;. More detailed information on encoding bibliographic entries is in the [encoding documentation](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#bibl). 

When the author references a bibliographic entry from within the flow of the article, that reference is encoded with a &lt;ptr&gt; element (or, less commonly, a &lt;ref&gt; element) whose @target attribute is a link to the appropriate &lt;bibl&gt; element. Because of this dependency, it is often most efficient to encode the bibliography first and assign @xml:id attributes to all of the &lt;bibl&gt; elements, and then go back and encode all of the &lt;ptr&gt; elements. In Oxygen, when you enter the @target attribute on &lt;ptr&gt; or &lt;ref&gt;, Oxygen will offer you a list of the available @xml:id values, which makes it easy to enter those accurately.

## Specialized Features
In addition to the common features described above, there are some special situations you may encounter; we'll just list them here so you can look out for them (links will take you to the encoding documentation):
* [embedded video](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#media)
* [mathematical expressions](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#mathematical-expressions)
* [embedded "live" code](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#dhqpassthroughcode) that needs to be executed rather than simply viewed by the reader
* [special characters](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#special-characters) that can't be easily typed from the keyboard
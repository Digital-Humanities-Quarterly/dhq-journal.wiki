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
* If you are hand-encoding the article, it makes sense to first set up the overall structure of the document with &lt;div&gt; elements representing the major sections. During this process you can make sure that the structure of sections and subsections is accurately represented, with <div> nested inside <div> (or even further <div> layers!) as needed. Some articles use clear and consistent heading structures that make this easy. With others, you may need to read the article carefully to make sure you're getting the nesting correct. Once you have the overall structure in place, you can then work through from the start of the article, pasting in paragraphs and quotation blocks, and creating figures and tables as you come to them. Be careful as you work to encode any words in italics or in quotation marks with the appropriate element (see detailed encoding guidelines below and consult the [encoding documentation](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation) for full information).
* If you have converted the article using TEIGarage, the overall markup structure of <div> and <p> will be in place, and other features such as figures and tables may be correctly encoded as well. 
### Validation

### Proofreading
### Finishing Up
## Related Resources

# The Encoding Itself
## The Basic Structure of a DHQ Article

## Metadata

## Structural Features
* figures
* tables
* examples
* quotations

## Small-scale Features
* terms, highlighting, languages, titles
* inline quotations
* special characters
* citations

## Encoding the Bibliography

# Are We Done Yet?
* validate!
* check against the encoding checklist
* previewing your article locally with XSLT
* adding your article to the TOC
* don't forget to move the article into Production in OJS!
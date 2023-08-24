Quick links: [Choosing Keywords](#choosing-appropriate-keywords) | [Reviewer Profiles](#ojs-reviewer-profiles) | [Submission Keywords](#authors-submitting-manuscripts) | [Managing Editors](#encoding-manging-editors)
***
# About the Topic Keywords System

## Purpose
The DHQ Topic Keywords are a collection of terms designed to link the articles of the journal's corpus by related topics and areas of interest. These terms have been curated by the journal's editorial teams in an attempt to balance two goals which are frequently at odds with one another:
* Comprehensively covering the range of topics within the articles of DHQ.
* Drawing satisfying linkages between the journal's articles.

In order to balance these two goals, we created a list of topic keywords that is neither exhaustive nor prescriptive but rather is intended to help readers, contributors, and editors of the journal get closer to employing a common language within the context of DHQ. As a result, the descriptions and scope notes we have provided for topic keywords are broad and flexible, not definitive. We hope that this common language will reveal new connections to journal readers and simplify the process of matching submissions to the journal with peer-reviewer areas of expertise.

This page is intended to be useful to a number of potential readers looking for help in understanding how the DHQ Topic Keywords function and how they might use them. Select which situation below most correctly applies to you to jump to more specific instructions (or simply browse through the entire guide):
* I am a reviewer looking to [add keywords to my OJS profile](#ojs-reviewer-profiles).
* I am an author [submitting a manuscript to DHQ](#authors-submitting-manuscripts).
* I am a researcher (or journal reader) looking to [understand how the system's data is structured](#keywords-system-design).
* I am a managing editor [encoding an article or review for publication](#encoding-manging-editors).

The [complete list of keywords and their scope](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Topic-Keywords) is also available in this wiki. To learn more about how to use the DHQ Keywords system, read on below.

## Choosing Appropriate Keywords
&quot;How do I know which keywords are relevant to my profile or manuscript?&quot;

The DHQ Topic Keywords system is intended to provide broad high-level linkages between articles and scholars. When browsing the [list of keywords](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Topic-Keywords), we encourage reviewers, authors, and editors to think fairly broadly about the applicability of these terms.  Readers, contributors, and editors should understand the following about the DHQ Topic Keywords:
* The DHQ Topic Keywords are (as the name suggests) intended to describe *topics*.
	* This means the terms within a certain keyword topic frequently group together specialties and concepts which have some legitimate distinctions; this is intentional.
	* By blurring some distinctions, we hope to place more scholars, and their scholarship, in conversation with one another.
	* We do not use the DHQ Topic Keywords as a way to differentiate articles, but rather bring them closer together.
* These keywords are assigned to articles when the *argument* or *intervention* of the work is relevant to that topic area.
* DHQ Topic Keywords are not an indicator of the presence of a buzzword.

### An Example Keyword Assignment
Consider the following situation:
>An author submits an article which details their efforts using local university funding and resources to provide longevity to a retiring colleague's personal collection of digital scans of religious art from the medieval era. This author's efforts include critically analyzing others' efforts in developing more permanent hosting and metadata organizational structures for similar collections alongside constructing a new web portal to view the collection which prioritizes accessibility on the web.
> 
In this situation, these six keywords might be appropriate:

| Keyword ID | Reasoning |
|:---:|---|
| `#archives` | the article details work being done to repair/build a digital archive |
| `#data_curation` | the article is concerned with digital sustainability and preservation |
| `#digital_libraries` | while this might be an edge case, the article seems to discuss the collection as a library of art available digitally |
| `#infrastructure` | developing a new web portal and discussing permanent hosting falls into this topic |
| `#project_management` | this article recounts issues with managing projects and designs for longevity |
| `#users` | that the author focuses on web-accessibility issues indicates a strong concern for user needs and interface design |

These keywords would probably not apply:

| Keyword ID | Reasoning |
|:---:|---|
| `#cultural_heritage` | the article does not discuss cultural content from an ethnic or cultural perspective |
| `#digitization` | this article is about preserving things already digital, not creating or cleaning data |
| `#history`<br>`#medieval`<br>`#visual_art`<br>`#religion` | this article is not about history, art history, religion, nor the medieval era. The digital collection which the author is preserving merely happens to contain medieval religious art, the content is not consequential to the work being done by the author |
| `#tools` | this article is not about creating a tool, nor about critiquing the use of an existing one |

**Please note:** This example is meant only to illustrate how to properly select DHQ Topic Keywords. It is not meant to suggest the content of an ideal submission for publication to the Journal. For guidelines on submission format and content, please [see the publication site](http://www.digitalhumanities.org/dhq/submissions/index.html).

## Keywords System Design

This section addresses the underlying XML-structured data which forms the DHQ Topic Keywords system. Reading and understanding this section of the wiki is not necessary to use the keywords system when adding keywords to your [OJS reviewer profile](#ojs-reviewer-profiles) or your [submission to DHQ](#authors-submitting-manuscripts), however we've included it to help potential researchers (and managing editors) gain quick familiarity with the system's data structure.

### Keywords Taxonomy
The taxonomy of terms for the DHQ Topic Keywords is the file [taxonomy.xml](https://github.com/Digital-Humanities-Quarterly/dhq-journal/blob/main/common/xml/taxonomy.xml). Within the parent `<taxonomy>` element, each topic keyword is represented as a `<category>` with associated child elements (some required and some optional). This is a sample keyword structure which will be used as a point of reference for the rest of this section:
```
<category xml:id="moving_images">
	<catDesc xml:lang="en">
		<term type="prefLabel">audiovisual media</term>
		<term>film studies</term>
		<term>cinema studies</term>
		<term>television</term>
		<term>online video platforms</term>
		<term type="description">Articles concerned with moving images,
			including film, cinema, and other forms of audiovisual
			media.</term>
		<term type="scopeNote">Also covers film and cinema studies as
			well as video technologies and their respective
			platforms.</term>
	</catDesc>
</category>
```
DHQ Topic Keywords are organized with the `<category>` element and differentiated by their respective `@xml:id` values. While in many cases, these `@xml:id` values correspond to English language meanings of the keyword's topic, they are not necessarily intended to define our understanding of that topic. These values are not meant to carry any significant semantic weight, so it is best to think of the `@xml:id` value as a human-readable disambiguator. While `<category xml:id="moving_images">` could perhaps have been represented as the topic where `<category xml:id="061">`, that would have been significantly more difficult for human readers and editors to parse.

Each `<category>` element contains a `<catDesc>` with a value for the attribute `@xml:lang`. Currently (August 2023), each keyword category only has a `<catDesc>` in English. The system has been designed to potentially add support for other languages in the future.

Inside the `<catDesc>` element are a series of `<term>` elements. The contents of these elements *are* meant to semantically describe the topic keyword. The `<catDesc>` is required to contain one `<term>` where `@type="prefLabel"`. The textual content of this element is perhaps closest to what could be considered the title of the topic keyword. In the above example's case, this would be &quot;audiovisual media.&quot;

Optionally, the `<catDesc>` may contain further `<term>` elements which are also considered a part of the topic. These additional `<term>` elements (in our example: &quot;film studies,&quot; &quot;cinema studies,&quot; &quot;television,&quot; and &quot;online video platforms&quot;) are also considered a part of the topic and operate similarly to a &quot;Use For&quot; or additional term in a controlled vocabulary.

All `<catDesc>` elements also contain a `<term>` where `@type="description"`. This element offers a *description* (and not a definition) of the topic keyword as the DHQ editorial teams use it. In other words, the text content of `<term type="description">` does not suggest a prescriptive definition to be used by digital humanities practitioners, but rather a description of how *we* employ it when assigning keywords to articles. For instance, in our example above, note that the description does not define what it means to be a &quot;film.&quot; It only suggests that articles concerned with film ought to be tagged as a part of this topic keyword.

In August of 2023 `@type="scopeNote"` was collapsed into `<term type="description">` for simplicity and clarity. ~~Finally, all `<catDesc>` elements also contain a `<term>` where `@type="scopeNote"`. While some of these are empty elements, many contain text which is meant to further clarify the scope of the keyword category (in English). Frequently, the scope notes suggest links to other topic keywords. They also are used to specify boundary cases where an idea or practice might seem to fall into multiple categories. In the example topic above, the scope note attempts to clarify this topic encapsulates not only articles which critically engage with film as a medium, but also those which critically engage film studies as a discipline.~~

### Encoded Keywords
Article keyword assignments are made in the XML file of each article. The code sample below uses the [keyword selection example](#an-example-keyword-assignment) to show how keywords are encoded in articles. In this example and in all DHQ articles, the `<textClass>` element is a child of `<profileDesc>` in the `<teiHeader>`:
```
<textClass>
	<keywords scheme="#dhq_keywords">
	<!--Authors may suggest one or more keywords from the DHQ keyword list,
	visible at http://www.digitalhumanities.org/dhq/taxonomy.xml;
	these may be supplemented or modified by DHQ editors-->
		<term corresp="#archives"/>
		<term corresp="#data_curation"/>
		<term corresp="#digital_libraries"/>
		<term corresp="#infrastructure"/>
		<term corresp="#project_management"/>
		<term corresp="#users"/>
	</keywords>
</textClass>
```
Please consult our encoding documentation for more information on [how to encode DHQ Topic Keywords in articles](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#encoding-article-keywords).

# Using the Topic Keywords System

## OJS Reviewer Profiles
Thank you for volunteering to be a peer-reviewer for DHQ. We appreciate you choosing to clarify your areas of expertise to us through your OJS profile. We encourage you to browse our [list of keywords and their descriptions](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Topic-Keywords) to determine which topic areas may be relevant to your expertise. To add the DHQ Topic Keywords to your OJS profile, complete the following steps:

1. [Login to OJS](https://openjournals.library.northeastern.edu/dhq/dhq/home) and navigate to the **Edit Profile** option in the upper right.
2. Enter the **Roles** tab of your profile and add any relevant DHQ Topic Keywords to your profile in the &quot;Reviewing interests&quot; textbox. Add topics by their &quot;ID&quot; value, including the preceding &quot;#&quot;. We use terms preceded by a &quot;#&quot; to denote DHQ Topic Keywords.
3. Press **Save** to make the keywords part of your profile.

Since the DHQ Topic Keywords are not intended to be fully comprehensive list, we encourage reviewers to include (or retain) keywords in their profile which are not part of the DHQ Topic Keywords list. These terms added to your profile may be those specific to your field or area of expertise, indicating a level of specificity which is not intended by the DHQ list. As an example, consider the following: you are a scholar whose expertise includes digital recreations of 13th and 14th century Florentine paintings. You might add these DHQ Topic Keywords to your profile: #digitization, #history, #medieval, and #visual_art. Beyond the DHQ list, you may also add these terms to your profile: Florence, Firenze, 13th century, pictorial space, panel paintings, Giotto di Bondone.

## Authors Submitting Manuscripts
DHQ supports two distinct keyword taxonomies for authors: the **DHQ Topic Keywords** and **author-defined keywords**.

The purpose and structure of the **DHQ Topic Keywords** are covered in detail throughout this page, but in brief, they are a keyword system designed to build links between articles. As such, they are a limited vocabulary which intentionally groups articles of similar topics. It may be useful to think of the DHQ Topic Keywords as a system similar in design to the Library of Congress subject headings. In other words, the DHQ Topic Keywords are designed to help describe a published article's relationship to the broader corpus of articles within the journal. We anticipate the DHQ Topic Keywords will form the basis of a &quot;Related Reading&quot; system in the future.

**Author-defined keywords** are an opportunity for the author of a submission to select more nuanced or field/discipline-specific keywords appropriate to their submission. Unlike the DHQ Topic Keywords, you might use the author-defined keywords to help individualize your submission or speak directly to scholars in your given field. It may be useful to think of the author-defined keywords as an extremely brief abstract of your submission.

All submissions to DHQ should include keyword suggestions from the Topic Keywords list *and* their own author-defined keywords.

### Rich Text Submission Formats
(OpenOffice, Microsoft Word, or equivalent RTF)
As you work to finish submitting your manuscript for review, please browse the [complete list of keywords and their descriptions](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Topic-Keywords) to determine which topic areas may be relevant to your submission. The journal asks all authors submitting manuscripts for review to suggest at least two (2) DHQ Topic Keywords. Please note the following particulars about suggesting keywords to accompany your submission within OJS:
* Keywords can be added to your submission under **Step 3. Enter Metadata** of the OJS submission process.
* Both author-defined and DHQ Topic Keywords can be entered in the **Keywords** textbox, though the DHQ keywords should be preceded with a &quot;#&quot;.

To help ensure accuracy and efficiency in bringng an accepted submission to publication, we ask authors to include the most current version of their article's abstract and suggestions for both sets of keywords in the final copy-edited version of their submission. Please include this information in the front matter of your submission document.

### DHQ-XML Submission Format

From the managing editor team, thank you for choosing to submit a DHQ-XML encoded document! The process within OJS for articles submitting a pre-encoded manuscript is entirely the same as for [those submitting in RTFs](#rich-text-submission-formats).
When encoding your submission document, you will want to follow the [encoding documentation guidance for adding keywords to articles](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#encoding-article-keywords).

## Encoding Managing Editors
Confirming the DHQ Topic Keywords suggested by authors is a key element of the encoding process. It's your job to ensure the argument and content of the submission accepted for publication match the keywords suggested by the author. Consider the following when encoding keywords:
* The [instructions for authors](#rich-text-submission-formats) above and the [encoding documentation](https://github.com/Digital-Humanities-Quarterly/dhq-journal/wiki/DHQ-Encoding-Documentation#encoding-article-keywords) may help to understand where to find keywords and the mechanics of adding keywords to articles
* As a submission goes through the peer review process, the appropriate keywords might also change, so be diligent in reviewing the suggested keywords.
* While we only ask authors to suggest a minimum two DHQ Topic Keywords, we ideally would like each published article to be assigned at least three (3) keywords.
* Most articles published with DHQ have approximately four to seven keywords, though a few articles have over ten keywords (and one has fourteen!), so don't be concerned about over-assigning keywords to an article.
* Remember, DHQ Topic Keywords are meant to [describe *topics* in an article](#choosing-appropriate-keywords), and thereby link articles of similar topics. They are not meant to be used simply to flag the presence of the keyword in an article.

Finally, remember that DHQ is a journal of the digital *humanities*. Like the journal itself, the topic keywords system is a project which has been conceived of as a true experiment in those two concepts. While the taxonomy of the system lends digital and logical organization to the experiment, the selection and encoding of keywords for certain articles will always be a uniquely *human* effort. The human-ness of the project is a defining characteristic of the DHQ Topic Keywords System.
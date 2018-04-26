# Item Types

|biblatex|CSL|Notes|
|-|-|-|
|article|article-journal,article-magazine,article-newspaper|In pandoc-citeproc the mapping depends upon the field `entrysubtype`. Is this possible in citeproc-el as well?|
|book|book||
|mvbook|book||
|inbook|chapter||
|bookinbook|chapter|lossy mapping; bookinbook "is similar to @inbook but intended for works originally published as a stand-alone book".|
|suppbook|chapter|lossy mapping; "Supplemental material in a @book. This type is closely related to the @inbook entry type. While @inbook is primarily intended for a part of a book with its own title (e. g., a single essay in a collection of essays by the same author), this type is provided for elements such as prefaces, introductions, forewords, afterwords, etc. which often have a generic title only. Style guides may require such items to be formatted differently from other @inbook items."|
|booklet|pamphlet/report|pandoc-citeproc uses `pamphlet`. Could `report` be a better option?|
|collection|book||
|mvcollection|book||
|incollection|chapter||
|suppcollection|chapter|lossy mapping; see suppbook|
|manual|book||
|misc|?|Can we map to a generic type?|
|online|webpage||
|electronic|webpage|Alias for online|
|www|webpage|Alias for online|
|patent|patent||
|periodical|book|pandoc-citeproc maps to `article-journal`, `article-magazine` or `article-newspaper`. However, biblatex's `periodical` refers to "an complete issue of a periodical, such as a special issue of a journal."|
|suppperiodical|article-journal,article-magazine,article-newspaper|see `article`|
|proceedings|book||
|mvproceedings|book||
|inproceedings|paper-conference||
|conference||Alias for inproceedings|
|reference|book||
|mvreference|book||
|inreference|entry-encyclopedia||
|report|report||
|techreport|report|Alias for report with type field set to "technical report"|
|set||not supported|
|thesis|thesis||
|mastersthesis|thesis|Alias for thesis with `type` field default: "Master's thesis"|
|phdthesis|thesis|Alias for thesis with `type` field default: "PhD thesis"|
|unpublished|manuscript||
|xdata||special item type: "@xdata entries hold data which may be inherited by other entries using the xdata field. Entries of this type only serve as data containers; they may not be cited or added to the bibliography."|
|custom[a-f]||not supported|

Biblatex also has a few non-supported item type, i.e. they are declared in the data model, but the standard styles do not support them. (Other styles might support them though.) 

|biblatex|CSL|Notes|
|-|-|-|
|artwork|||
|audio|||
|commentary|||
|image|||
|jurisdiction|||
|legislation|||
|legal|||
|letter|||
|movie|||
|music|||
|performance|||
|review|||
|software|||
|standard|||
|video|||

What is more, some styles (e.g. biblatex-mla, biblatex-chicago, biblatex-apa) declare even more item types (and fields), or redefine the standard item types (and fields). Can we reasonably cover this?


# Fields

|biblatex|CSL|Notes|
|-|-|-|
|abstract|||
|addendum|addendum||
|afterword|||
|annotation|||
|annotator|||
|author|author||
|authortype|||
|bookauthor|containerauthor||
|bookpagination|||
|booktitle|||
|booksubtitle|||
|booktitleaddon|||
|chapter|||
|commentator|||
|date|||
|doi|doi||
|edition|edition||
|editor|editor||
|editora|||
|editorb|||
|editorc|||
|editortype|||
|editoratype|||
|editorbtype|||
|editorctype|||
|eid|||
|entrysubtype|||
|eprint|||
|eprintclass|||
|eprinttype|||
|eventdate|||
|eventtitle|||
|eventtitleaddon|||
|file|||
|foreword|||
|holder|||
|howpublished|||
|indextitle|||
|institution|||
|introduction|||
|isan|||
|isnb|||
|ismn|||
|issn|||
|isrn|||
|issue|||
|issuetitle|||
|issuesubtitle|||
|iswc|||
|journaltitle|||
|journalsubtitle|||
|label|||
|label|||
|library|||
|location|||
|maintitle|||
|mainsubtitle|||
|maintitleaddon|||
|month|||
|nameaddon|||
|note|||
|number|||
|organization|||
|origdate|||
|origlanguage|||
|origlocation|||
|origpublisher|||
|origtitle|||
|pages|pages||
|pagetotal|||
|pagination|||
|part|part||
|publisher|publisher||
|pubstate|||
|reprinttitle|||
|series|||
|shortauthor|||
|shorteditor|||
|shorthand||not supported|
|shorthandintro||not supported|
|shortjournal|||
|shortseries|||
|shorttitle|||
|title|||
|subtitle|||
|titleaddon|||
|translator|translator||
|type|||
|url|||
|urldate|||
|venue|||
|version|||
|volume|volume||
|volumes|volumes||
|year|||
|crossref||Inherits data from a parent entry. Can we parse this?|
|entryset||not supported|
|execute||not supported|
|gender||not supported|
|langid|||
|langidopts|||
|indexsorttitle||not supported|
|keywords|||
|options||not supported|
|presort||not supported|
|related||not supported|
|relatedoptions||not supported|
|relatedtype||not supported|
|relatedstring||not supported|
|sortkey||not supported|
|sortname||not supported|
|sortshorthand||not supported|
|sorttitle||not supported|
|xdata||inherits fields from other items. Can we parse this?|
|xref||Establishes a parent-child relationship in biblatex, but without inheriting data => no need to parse this.|
|name[a-c]||not supported|
|name[a-c]type||not supported|
|list[a-f]||not supported|
|user[a-f]||not supported|
|verb[a-c]||not supported|
|adress||=`location`|
|annote||=`annotation`|
|archiveprefix||=`eprinttype`|
|journal||=`journaltitle`|
|key||=`sortkey`|
|pdf||=`file`|
|primaryclass||=`eprintclass`|
|school||=`institution`|
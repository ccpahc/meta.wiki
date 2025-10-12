University of Luxembourg  
Tuesday 14 October (morning, by invitation)

## Prerequisites

1. Please follow [these instructions for installing `fiftyone`](https://github.com/ccpahc/meta/wiki/Notes-on-installing-fiftyone-for-AHC-users) in advance of the workshop if possible.
2. To use IMMARKUS, you need either Chrome, Chromium or Edge for Windows installed. (This is because it uses features only available in these browsers to read and write files to your computer).
3. It would be useful if you can identify in advance a small set of documents on [Internet Archive](https://archive.org/details/texts) that you are interested in, and share a common theme/topic.

## Topic overview (t.b.c.)

* Finding responsive Internet Archive material
  * You can search on the web: https://archive.org/
  * You can select only documents
  * You can also select "search text contents" to do a full-text search
  * Sometimes users have already done the work of defining collections (e.g. https://archive.org/details/manuals_philips)
  * You can create your own collections (an item may be in multiple collections) or "topics"/subjects
  * You can search all the items in a collection, with a given topic (e.g. https://archive.org/search?query=subject%3A%22manuals%22+%22compact+disc%22&sin=TXT)
  * The item "identifier" is unique for each item in Internet Archive. For example, `manualzilla-id-6995452` is an identifier. It can be accessed here: https://archive.org/details/manualzilla-id-6995452
  * Each item has different surrogate formats associated with it: https://archive.org/download/manualzilla-id-6995452
  * In the end, we want to download the `.pdf` version and we want to do that for lots. So we'd like to get a large list of identifiers. 
  * We can use the Advanced Search Page for this; go to "Advanced Search return JSON, XML, and more..." (e.g. https://archive.org/advancedsearch.php?q=subject%3A%22manuals%22%20%22compact%20disc%22) 
* Downloading local copies using `ia`
* Introduction to `fiftyone`
* Using `fiftyone` to explore collections of PDFs 
* Introduction to Internet Archive IIIF endpoints
* Collaborative annotation of documents using `liiive`
* Automatically extracting figures to IIIF using `lodla`
* Working with `IMMARKUS`

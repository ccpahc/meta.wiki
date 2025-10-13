University of Luxembourg  
Tuesday 14 October (morning, by invitation)

## Prerequisites

You will need a laptop with an internet connection and a modern Python. I recommend the use of [uv](https://docs.astral.sh/uv/) but it is not required.

1. To use IMMARKUS, you need either Chrome, Chromium or Edge for Windows installed. (This is because it uses features only available in these browsers to read and write files to your computer).
2. Please install the [Python and Command-Line Interface to Archive.org](https://github.com/jjjake/internetarchive?tab=readme-ov-file#installation).
3. It would be useful if you can identify in advance a small set of documents on [Internet Archive](https://archive.org/details/texts) that you are interested in, and share a common theme/topic.
4. Please follow [these instructions for installing `fiftyone`](https://github.com/ccpahc/meta/wiki/Notes-on-installing-fiftyone-for-AHC-users) in advance of the workshop if possible.


The rest of this document is for the day itself

---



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
  * Select the CSV output format and ensure that only `identifier` is chosen in the output fields. This gives a list of identifiers containing responsive items.
* Downloading local copies using `ia`
  * After [installing the Python and Command-Line Interface to Archive.org](https://github.com/jjjake/internetarchive?tab=readme-ov-file#installation), you should now have a new command-line tool `ia`.
  * A newline separated list of Internet Archive indentifiers is called an itemlist.
  * To download the PDFs associated with a single identifier, use `ia download <identifier> --glob="*.pdf"`
  * To download the PDFs associated with many items whose identifiers are in an itemlist at `itemlist.txt.`: `ia download --itemlist=itemlist.txt --glob="*.pdf"`
  * You can also search items directly using the command-line using the same syntax that is supported in the website (e.g. `ia search 'collection:manuals_philips AND mediatype:texts AND date:[2000 TO 2010]' --itemlist > itemlist.txt`)
    * It used to be possible to use the `ia` CLI to do full-text search. This is [not fully documented](https://github.com/jjjake/internetarchive/issues/593#issuecomment-1527981189) and - as of October 2024 - does not appear to be working any more. I've used it in the past.
  * To see the metadata associated with any item use `ia metadata <identifier>` (this can be usefully used with `jq`), or in a slightly different way `ia metadata --formats <identifier>`
  * Other tips: `--no-directories` to flatten output, `--checksum` to skip already downloaded files, `--dry-run` to not download (useful for testing before downloading loads of files)
* Introduction to `fiftyone`
  * Once you have installed `fiftyone`, follow [the steps to run the software here](https://github.com/ccpahc/meta/wiki/Notes-on-installing-fiftyone-for-AHC-users#running).
  * Unfortunately, `fiftyone app` has a bad habit of falling over. Fortunately, the database that it uses will persist between relaunches. Keep an eye on the terminal window that you used to run `fiftyone app` in; if the web GUI is unresponsive - it's probably that. 
* Using `fiftyone` to explore collections of PDFs
  * The main way to do things in `fiftyone` is via the command palette (Ctrl + \`)
  * A fresh `fiftyone` install has no datasets. You need to first create a dataset. Set it to persistent.
  * Now, we need to add images to the dataset. `fiftyone` calls each such observation in the dataset a "sample".
  * We can add a folder of images to an existing empty dataset with Ctrl + \`, then "Import Samples".
  * But if we want to work with some PDFs that we've downloaded (e.g. using `ia`) we'll instead use the command "PDF Loader".
  * Pick the location of your PDF files and where you want the page images to end up (this plugin is just a thin wrapper around some standard tools for converting PDFs to images). Stick with 200 dpi. Make sure you check the "Delegate execution?" box and "Schedule" the operation.
  * Refresh the page to see the newly added samples.
  * We depart from the assumption that your dataset contains pages of printed documents containing some pictures or figures (diagrams) of some kind. 
  * To run a machine learning model to detect "pictures" within your corpus, choose the "Apply Transformers Model" operation.
  * Select the following options:
    * Task: "Object Detection"
    * Architecture: "RTDetrV2ForObjectDetection"
    * Model Name: "Other"
    * Custom Model Name: "ds4sd/docling-layout-heron"
    * Label field: [your choice, just make it easy to remember and don't use hyphens (I think)]
    * Batch size: [leave empty]
    * Delegate execution?: yes
  * Click schedule and let it run. You can check up on the status of your task by either (a) looking at the terminal window that you ran `fiftyone delegated launch` in, or (b) using the "Manage delegated operations" command from the palette.
  * When this is done, you'll see the bounding boxes ("bboxes") for all the detections produced by the model, which supports many classes of object (see `classes_map` in [the model card documentation](https://huggingface.co/ds4sd/docling-layout-heron#inference-code-example) to learn more). 
  * You can look closely at a sample, and you'll see the predicted object class and the "confidence" for the prediction (which ranges between 0 and 1). In the default mode, the operator returns all detections even if low confidence.
  * So, let's set up some filters in the bar on the left-hand side of the screen. I just used the attribute "heron" to store the layout predictions (remember you were asked for this). If you've run multiple models, you can see the predictions of these models if you like.
  * Here's the filters I've used <img width="275" height="623" alt="image" src="https://github.com/user-attachments/assets/030e8cee-0d73-4f5e-8ea6-32dfab2d56cb" />
  * Once we've filtered down to the detections we really care about, we can do something that makes `fiftyone` very powerful and use the "patch" view. Click on the "Patches" button, and then click the attributes corresponding to the detection run that you care about:
<img width="146" height="88" alt="image" src="https://github.com/user-attachments/assets/6594a9d5-0aff-4c74-87b3-ab3033539955" />.
 * Now we get a view on the corpus where the detected figures become the unit of analysis. We can then do further operations on these.
 * For instance, let's have a look at clustering the patches together by their visual similarity. To do this, choose the "Compute visualization" operation and try the following settings:
   * Brain key: [a unique identifier for the model run, used to manage and clean up results]
   * Patches field: [the name of the labels attribute/field that contains the definition of the patches]
   * Embeddings: [the name of the attribute where you would like to store the embeddings used in the visualisation]
   * Model: "resnet50-imagenet-torch" (quick-ish on CPU, 10 small image patches per sec)
   * Batch size: [leave blank]
   * Num workers: [leave blank]
   * Skip failures: yes
   * Method: "UMAP"
   * Number of dimensions: 2
   * Random seed: [leave blank]
   * Create index: [leave blank]
 * To look at the visualisation, refresh the page. Click the plus sign ("+") to add a new tab, of type "Embeddings" and select the brain key that you set in the step above.
 * You can set things up so that the two panels are side-by-side, and lasso select in the embedding space to select patches on the left-hand side.
 * You can also use this tool just to look at whole images (i.e. full samples, not just patches) if you leave the "Patches field" setting blank in the earlier step. But we're not art historians! We care about scanned PDFs.
* Introduction to Internet Archive IIIF endpoints
  * IIIF (International Image Interoperability Framework) is a collection of APIs that enables the reuse of images around the web. The APIs promise the delivery of data and metadata in consistent ways, so that users can write applications that use image data - often residing on remote servers.
  * Let's quickly look at the nice [introductory explanation from Harvard](https://iiif.harvard.edu/about-iiif/) a big user of and contributor to the IIIF project.
  * An important concept in the Presentation API is the "manifest", a JSON file containing links to images and the structure they should be presented in.
  * Interestingly, Internet Archive [officially supports IIIF as of 2023](https://blog.archive.org/2023/09/18/making-iiif-official-at-the-internet-archive/) (after a long period of experimental service, starting in 2015)
  * This means that there is a IIIF manifest for items available at the following URI: `https://iiif.archive.org/iiif/<identifier>/manifest.json` (e.g. https://iiif.archive.org/iiif/cdv-475/manifest.json).
  * To make it a bit easier for users, Internet Archive provides a "helper" page at `https://iiif.archive.org/iiif/helper/<identifier>/` (e.g. https://iiif.archive.org/iiif/helper/cdv-475/).
  * Experiment with the different viewers linked: there's a plethora of IIIF viewers, though not all support all the content that is possible under the standard. There's also another IIIF viewer called [Theseus Viewer](https://theseusviewer.org/) that's pretty polished and also contains helpful links to view the current manifest in many other viewers. 
* Collaborative annotation of documents using `liiive`
  * One of the enabling principles of IIIF-compliant servers is that they can become the target of other hosted web services.
  * Another important features of IIIF manifests is that they can hold (or reference) annotations, which are tied to the underlying images via the concepts of the presentation API. These annotations are typically fragments of the image (expressed as "bounding boxes") or text (e.g. OCR text, "alt" text, captions, provenance etc.) but can in theory be anything supported by some HTML standards.
  * The developer Rainer Simon has produced a hosted service called [liiive.now](https://liiive.now/), which we can think of as a kind of "Google Docs" for IIIF annotations.
  * One could imagine using this in e.g. a teaching or workshop context to collaboratively annotate and discuss a primary source (such as this one: https://iiif.archive.org/iiif/helper/manualzilla-id-7049433/)
  * Most importantly, the annotations that are created during such a session can be downloaded and reused in the context of another project, e.g. using a standard-compliant viewer.
  * In practice, this can be sometimes challenging due to client-side (browser) and server-side security issues. If you are familiar with CORS (cross-origin resource sharing) and/or CSP (Content Security Policy), these need to be considered when working with hosted IIIF servers. I find that it is helpful to have access to a server that is publicly available on the web, when we need to play around with these services.
  * Once we are done, download the IIIF manifest containing our annotations on the service manual. 
* Working with `IMMARKUS`
  * `IMMARKUS` is another Rainer Simon joint: another IIIF-compliant tool. Unlike `liiive.now`, it supports only single user operation (though it is used in a more complex way as a component of a large project). 
  * It supports more complex annotation types as well as custom ontologies that can be used to further structure annotations on IIIF resources.
  * Support for pre-existing annotations is experimental, so we are going to use the dev instance of IMMARKUS, [which is available here](https://immarkus.rainersimon.io).
  * To quickly get around the web application security constraints, I will host the manifest file at https://bell.arturolab.com/lux_manifest.json. Once I've done that, you can open it and start working in IMMARKUS.
  * If you want to do this yourself, you have to download and build [IMMARKUS from source](https://github.com/rsimon/immarkus) and host your manifest file on the same web server that IMMARKUS is running on. 
    * There are also browser extensions that promise to disable the security checks, but your mileage may vary - and this weakens your browser's security!
* [BONUS] Automatically annotating documents with `lodla`


### Interesting items

* https://archive.org/details/manualsbase-id-217616
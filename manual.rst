
##############
EDAMmap Manual
##############


A tool for mapping various text input to EDAM_ ontology concepts. It is designed to assist not replace a curator.


**********
Background
**********

Longer (but somewhat outdated) background information can be found in the `thesis <../blob/master/Documentation/Automatic%20mapping%20of%20free%20texts%20to%20bioinformatics%20ontology%20terms.pdf>`_ where EDAMmap was initially developed (and the corresponding `talk <../blob/master/Documentation/Automatic%20mapping%20of%20free%20texts%20to%20bioinformatics%20ontology%20terms%20-%20Talk.pdf>`_).

bio.tools
=========

In the field of bioinformatics, there are numerous tools and services for solving various biological problems. To provide a common portal for biologists that need to look for a certain tool, several projects gathering a vast amount of tools' metadata available under one web site have been launched. One such project is the ELIXIR tools and services registry `bio.tools <https://bio.tools/>`_.

EDAM
====

Collecting the descriptions of tools into one common place is not enough -- to be useful the entries need clear and accurate curation. In addition, to semantically connect meta-data, simplifying the organisation and merging of resources and providing better browse and search capabilities, the tools should be annotated in a standardised way, e.g. using an ontology. In the case of bio.tools, we use the `EDAM ontology <http://edamontology.org/page>`_, which is a simple ontology of well-established concepts that are prevalent in the field of bioinformatics organised into an intuitive hierarchy. EDAM is divided into 4 branches (topic, operation, data and format) and each term has a preferred label, synonyms, longer definition, etc.

EDAMmap
=======

So far, the process of annotating bio.tools entries with EDAM terms had been a manual affair, being both time-consuming and prone to mistakes due to unfamiliarity with the annotated tools or EDAM. The process can partly be automatised by EDAMmap: as input it will take tool description parts (for example name, description, publication IDs, link and documentation URLs from bio.tools), fetch content corresponding to publication IDs and web page URLs, tokenise all parts and find EDAM terms whose parts (label, synonyms, definition, etc) best match with the input parts. Parameters influencing various aspects of the process (like influence of different mapping algorithm parts to the final score or how many terms to suggest to the user) have been tuned for usage with bio.tools content and EDAM ontology, but these can be changed by the user at will. EDAMmap is flexible -- different input and ontology parts can be omitted and have very different lengths. But in the end, accurate annotation relies heavily on expert domain knowledge, so EDAMmap is intended to only enhance curation, not replace the curator.


*****
Setup
*****

Compilation instructions can be found in `INSTALL <../blob/master/INSTALL.md>`_.

For running the mapping, the latest EDAM ontology is required (in OWL format), it can be downloaded from http://edamontology.org/page.

The query input to EDAMmap can contain publication IDs and web page URLs, but not the actual content of publications and web pages -- this will have to be fetched. This fetched content could be saved in a file for potential later reuse, more information about that on-disk file can be found in PubFetcher documentation: `Database <https://github.com/edamontology/pubfetcher/wiki/output#database>`_. To generate an initial empty database::

  $ java -jar edammap-util-<version>.jar --db-init db.db

For potentially better mapping results, `tf-idf <https://en.wikipedia.org/wiki/Tf%E2%80%93idf>`_ weighting could be applied to raise the importance of more meaningful words. To use tf-idf, a file with normalised IDF scores of words is required. This file should be generated based on a large number of entries that are similar (or from a similar domain) to those later input to EDAMmap. As an example, IDF files generated based on all entries of bio.tools (at some point in time) are provided: `biotools.idf <../blob/master/doc/biotools.idf>`_ (stemming has not been applied to words) and `biotools.stemmed.idf <../blob/master/doc/biotools.stemmed.idf>`_ (stemming has been applied).

If so wished, the IDF files based on bio.tools content can be generated from scratch instead of using the ones provided. This will take several hours.

First, all content from bio.tools can be downloaded with::

  $ java -jar edammap-util-<version>.jar --biotools-full biotools.json

Next, content for publications, webpages and docs is fetched (``-db-fetch`` is documented in PubFetcher `Get content <https://github.com/edamontology/pubfetcher/wiki/cli#get-content>`_)::

  $ java -jar edammap-util-<version>.jar -pub-query biotools.json --query-type biotools -db-fetch db.db --log pub.log
  $ java -jar edammap-util-<version>.jar -web-query biotools.json --query-type biotools -db-fetch db.db --log web.log
  $ java -jar edammap-util-<version>.jar -doc-query biotools.json --query-type biotools -db-fetch db.db --log doc.log

or alternatively with a single command::

  $ java -jar edammap-util-<version>.jar -all-query biotools.json --query-type biotools -db-fetch db.db --log all.log

And as last step, generate the wanted IDF files::

  $ java -jar edammap-util-<version>.jar --make-idf biotools.json db.db biotools.idf
  $ java -jar edammap-util-<version>.jar --make-idf-stemmed biotools.json db.db biotools.stemmed.idf

Another reason to generated own IDF files might be, that the inputs to be annotated with EDAMmap are from a different field and not meant for bio.tools. Then, the query input ``biotools.json`` should be replaced with a different collection of entries got through some different means.


*****
Input
*****

An input query fed to EDAMmap can have the following parts: *id*, *name*, *list of keywords*, *description*, *webpage URLs*, *documentation URLs*, *publication IDs*, *existing EDAM annotations*. The *name*, *keywords* and *description* are strings describing the tool to be annotated. The *id* can be used as an optional identificator for the tool and (unlike *name*) its content will not be fed to the mapping algorithm. Content corresponding to *URLs* and *IDs* will need to be fetched by leveraging the `PubFetcher <https://github.com/edamontology/pubfetcher>`_ library. *Existing manual annotations* can be specified to do benchmarking of EDAMmap or for example to exclude already existing annotations from results.

How query parts are read from an input file depends on the type of the input file (specified with ``--query-type``).

For example, using ``--query-type biotools`` means that the input file is a JSON file containing entries adhering to the `biotoolsSchema <https://biotoolsschema.readthedocs.io/>`_ (as returned by https://bio.tools/api/tool?format=json). The tool *name* is found from ``"name"``, *publication IDs* are picked from ``"publication"``, *existing annotation* are found in ``"topic"`` and ``"function"``, etc. Other, non-relevant fields in the JSON are ignored.

For self-generated input, using a generic CSV file should be easier. This can be specified with ``--query-type generic`` (or it can also be omitted, as it is the default).

The field delimiter character in the CSV file is ``,``, the character used for escaping values where the field delimiter is part of the value is ``"`` and the character used for escaping quotes inside an already quoted value is also ``"``. Lines are separated with ``\n`` (Unix end-of-line) and empty lines and lines beginning with ``#`` are skipped. The maximum number of characters allowed for any given value is 100000. Within fields, multiple *keywords*, *webpage URLs*, *documentation URLs*, *publication IDs* and *existing annotation* can be separated with ``|`` (which means this character can't be used as part of the values of these query parts).

The first line of the CSV file must be the header line describing the columns, with the following content: ``id,name,keywords,description,webpageUrls,docUrls,publicationIds,annotations``. But columns, along with their corresponding header entries, can be omitted, as not all query parts have to be be used for mapping. For example, to do simple one input string to EDAM term matching, only the *name* part could be filled. Or if only short descriptions are available about tools, only *description* and *name* could be filled (filling the *name* is mandatory). Also, the order of the fields in the header line can be changed (as long as column data matches with its header).

An example generic input CSV file ``example.csv``, with only one tool called "g:Profiler", is the following::

  name,keywords,description,webpageUrls,docUrls,publicationIds,annotations
  g:Profiler,gene set enrichment analysis|Gene Ontology,"A web server for functional enrichment analysis, and conversions of gene lists.",https://biit.cs.ut.ee/gprofiler/,https://biit.cs.ut.ee/gprofiler/help.cgi,17478515|PMC3125778|10.1093/nar/gkw199,http://edamontology.org/topic_1775|operation_2436|data_3021|http://edamontology.org/format_1964

To note, specifying the prefix ``http://edamontology.org/`` is optional for existing annotations and only one ID can be specified for one publication, either a PubMed ID, a PubMed Central ID or DOI (in the example, ``17478515|PMC3125778|10.1093/nar/gkw199`` are three different publications).


**********
Parameters
**********

Mapping can be influenced by various changeable parameters, which on the command line can be specified as ``--parameter value``. Most of these parameters are documented under the `EDAMmap API Parameters <api#parameters>`_.

`Preprocessing <api#preprocessing>`_ parameters influence the tokenisation of the input. `Fetching <api#fetching>`_ parameters influence the fetching of publications, webpages and docs. And `Mapping <cli#mapping>`_ parameters influence the mapping algorithm and outputting of the results (more about the mapping algorithm can be found in section 3.10 of the `thesis <../blob/master/Documentation/Automatic%20mapping%20of%20free%20texts%20to%20bioinformatics%20ontology%20terms.pdf>`_).

In addition, there are some parameters that can't be changed through the API, but can be changed on the command line. These are the `Fetching private <https://github.com/edamontology/pubfetcher/wiki/cli#fetching-private>`_ parameters (from PubFetcher) and the Processing parameters, documented in the table below.

Processing
==========

================  ========  ===========
Parameter         Default   Description
================  ========  ===========
``--fetching``    ``true``  Fetch publications, webpages and docs (corresponding to given publication IDs, webpage URLs and doc URLs); if ``false``, then only the database is used for getting them (if a database is given)
``--db``                    Use the given database for getting and storing publications, webpages and docs (corresponding to given publication IDs, webpage URLs and doc URLs); if a database is given, then it is queried first even if fetching is enabled (and fetching is done only if required and possible for found database entry)
``--idf``                   Use the given query IDF file (when stemming is not enabled); if not specified, weighting of queries with IDF scores will be disabled (when stemming is not enabled)
``--idfStemmed``            Use the given query IDF file (when stemming is enabled); if not specified, weighting of queries with IDF scores will be disabled (when stemming is enabled)
================  ========  ===========


*******
Results
*******

The output results will contain the requested `matches <api#matches>`_ number (or less, if scores are too low) of best terms (described by their EDAM URI and label) from the requested `branches <api#branches>`_ ordered by `score <api#score>`_ within each branch, output along with the different match scores. Depending on the output type, results can additionally contain extra information about query part to concept part matches that form the final score and contain also matched parent and child terms, the supplied query, the used parameters and information about the fetched webpages, docs and publications. Results can also contain benchmarking measures which might be helpful in evaluating the performance of EDAMmap and in choosing optimal parameter values (benchmarking results can only make sense if any existing manually added annotations were supplied with the query).

Results can be output into a JSON file, a directory containing HTML files and/or a plain text file. The content and structure of the JSON output is documented under the `Response <api#response>`_ section of the EDAMmap API documentation. If the JSON output is obtained through running EDAMmap on the command-line (instead of querying through the API), then the *type* in the JSON output will be ``"cli"`` instead of ``"core"`` or ``"full"`` and the *api*, *txt*, *html* and *json* fields will be missing, but otherwise the output structure will be the same as for the ``"full"`` API response. The HTML output will contain the same information as the ``"full"`` JSON output, but rendered in a nice way in a web browser with clickable links to outside resources.

The plain text output will contain minimal information besides the matched terms. After the initial header line labelling the columns it will contain one line for each matched term with the following tab-separated values:

query_id
  The *id* of the query
query_name
  The *name* of the tool in the query
edam_branch
  The EDAM branch the matched term is from (one of ``topic``, ``operation``, ``data``, ``format``)
edam_uri
  The EDAM URI of the matched term
edam_label
  The EDAM label of the matched term
edam_obsolete
  ``true``, if the term is obsolete; ``false`` otherwise
_`best_one_query`
  Name of the type of the best matched query part
_`best_one_concept`
  Name of the type of the term part the best matched query part matched with
best_one_score
  If `mappingStrategy <api#mappingstrategy>`_ is ``average``, then match score of best_one_query_ and best_one_concept_ will be stored here. If `mappingStrategy <api#mappingstrategy>`_ is not ``average``, then will have negative value.
without_path_score
  If `parentWeight <api#parentweight>`_ and `pathWeight <api#pathweight>`_ are above ``0``, then non path enriched score will be stored here. Otherwise will have negative value.
score
  The final score of the match
test
  ``tp``, if term was matched and also specified as existing annotation in the query; ``fp``, if term was matched, but not specified as existing annotation in query; ``fn``, if term was not matched, but was specified as existing annotation in query


**********************
Command-line interface
**********************

EDAMmap can be run as a command-line tool with the input being a JSON or CSV file or URL resource (as described in the `Input`_ section) and results output to the specified JSON, HTML and/or plain text files. The query can consist of many tools and the mapping process will be multi-threaded.

All command-line arguments suppliable to EDAMmap can be seen with::

  $ java -jar edammap-cli-<version>.jar -h

The output will be rather long, as it will contain all parameters described in the `Parameters`_ section. In addition to those, EDAMmap CLI accepts arguments described in the following table (entries marked with * are mandatory).

==========================  ==========================  ===========  ===========
Parameter                   Parameter args              Default      Description
==========================  ==========================  ===========  ===========
``--edam`` or ``-e`` *      *<file path>*                            Path of the EDAM ontology file
``--query`` or ``-q`` *     *<file path or URL>*                     Path or URL of file containing input queries of QueryType ``--type``
``--type`` or ``-t``        *<QueryType>*               ``generic``  Specifies the type of the query and how to output the results. Possible values: ``generic``, ``SEQwiki``, ``msutils``, ``Bioconductor``, ``biotools14``, ``biotools``, ``server``.
``--output`` or ``-o``      *<file path>*                            File to write results to, one per line. If missing (and HTML report also not specified), then results will be written to standard output.
``--report`` or ``-r``      *<directory path>*                       Directory to write a HTML report to. In addition to detailed results, it will contain used parameters, metrics, comparisons to manual mapping, extended information about queries and nice formatting. The specified directory will be created and must not be an existing directory.
``--json`` or ``-j``        *<file path>*                            File to write results to, in JSON format. Will include same info as HTML report.
``--reportPageSize``        *<positive integer>*        ``100``      Number of results in a HTML report page. Setting to 0 will output all results to a single HTML page.
``--reportPaginationSize``  *<positive integer>*        ``11``       Number of pagination links visible before/after the current page link in a HTML report page. Setting to 0 will make all pagination links visible.
``--threads``               *<positive integer>*        ``4``        How many threads to use for mapping (one thread processes one query at a time)
==========================  ==========================  ===========  ===========

So for example, to map the example tool defined in the `Input`_ section ("g:Profiler"), the following command could be run::

  $ java -jar edammap-cli-<version>.jar -e EDAM_1.21.owl -q example.csv -r gprofiler --idfStemmed biotools.stemmed.idf -l gprofiler.log

Contents for webpages, docs and publications described in the query ``example.csv`` will be fetched (but not stored for potential later reuse, as no database file is specified), the IDF file with stemmed words (as by default ``--stemming`` is ``true``) called ``biotools.stemmed.idf`` (obtained in the `Setup`_ section) will be used as one input to the mapping procedure and results will be output to the HTML file ``gprofiler/index.html``, with the log file of the whole process appended to ``gprofiler.log``.

Another example is mapping the whole content of bio.tools::

  $ java -jar edammap-cli-<version>.jar -e EDAM_1.21.owl -q biotools.json -t biotools -o results.txt -r results -j results.json --threads 8 --fetching false --db db.db --idfStemmed biotools.stemmed.idf --branches topic operation data format --matches 5 --obsolete true --log biotools.log

The query ``biotools.json`` is the whole content of bio.tools obtained with ``--biotools-full`` of EDAMmap `Util`_. Contents of webpages, docs and publications has been pre-fetched to the database file ``db.db`` (as described in the `Setup`_ section), thus ``--fetching`` is disabled. Results will be output as plain text to ``results.txt``, as HTML files to the directory ``results`` and as JSON to ``results.json``. Results will contain 5 term matches from each EDAM branch and can include obsolete concepts. As EDAMmap was run on the whole content of bio.tools, then the benchmarking results can be consulted to assess the performance and as webpages, docs and publications have been stored on disk, then EDAMmap can easily be re-run while varying the parameters to tune them.

Instead of specifying the parameters as part of the command line, they could be stored in a configuration file. An initial configuration file, with all parameters commented out, can be generated with::

  $ java -jar edammap-util-<version>.jar --make-options-conf options.conf

In the ensuing file, ``#`` should be removed from the front of all mandatory parameters and all parameters whose default value should be changed. In the configuration file, parameters and parameter values are separated by newline characters (instead of spaces). Now, EDAMmap can be run as::

  $ java -jar edammap-cli-<version>.jar @options.conf


******
Server
******

EDAMmap can also be run as a web server. A query can then be input as part of a form in a web application or posted as JSON to an `API <api>`_. However, in contrast to the CLI version, only one query at a time can be submitted this way.

All command-line arguments suppliable to an EDAMmap server can be seen with::

  $ java -jar edammap-server-<version>.jar -h

In addition to `Processing`_ and `Fetching private <https://github.com/edamontology/pubfetcher/wiki/cli#fetching-private>`_ parameters, EDAMmap Server accepts arguments described in the following table (entries marked with * are mandatory).

=======================  ==========================  =========================  ===========
Parameter                Parameter args              Default                    Description
=======================  ==========================  =========================  ===========
``--edam`` or ``-e`` *   *<file path>*                                          Path of the EDAM ontology file
``--txt``                *<boolean>*                 ``true``                   Output results to plain text file for queries made through the web application. The value can be changed in the web application itself.
``--json``               *<boolean>*                 ``false``                  Output results to JSON file for queries made through the web application. The value can be changed in the web application itself.
``--baseUri`` or ``-b``  *<string>*                  ``http://localhost:8080``  URI where server will be deployed (as schema://host:port)
``--path`` or ``-p``     *<string>*                  ``edammap``                Path where server will be deployed (only one single path segment supported)
``--httpsProxy``                                                                Use if we are behind a HTTPS proxy
``--files`` or ``-f`` *  *<directory path>*                                     Existing directory with HTML resources where results will be output
``--fetchingThreads``    *<positive integer>*        ``8``                      How many threads to create (maximum) for fetching individual database entries of one query
=======================  ==========================  =========================  ===========

To setup the server version of EDAMmap, a new directory with required CSS, JavaScript and font resources must be created::

  $ java -jar edammap-util-<version>.jar --make-server-files files

If wanted, an intial empty database for storing fetched webpages, docs and publications can also be created::

  $ java -jar edammap-util-<version>.jar --db-init server.db

EDAMmap server can now be run with::

  $ java -jar edammap-server-<version>.jar -b http://127.0.0.1:8080 -p edammap -e EDAM_1.21.owl -f files --fetching true --db server.db --idf biotools.idf --idfStemmed biotools.stemmed.idf --log serverlogs

The web application can now be accessed locally at http://127.0.0.1:8080/edammap and the API is at http://127.0.0.1:8080/edammap/api. How to obtain the IDF files ``biotools.idf`` and ``biotools.stemmed.idf`` is described in the `Setup`_ section. In contrast to the other EDAMmap tools, the server will not log to a single log file, but with ``-l`` or ``--log`` a directory can be defined where log files that are rotated daily will be stored. The log directory will also contain daily rotated access logs compatible with Apache's combined format.

A public instance of EDAMmap Server is accessible at https://biit.cs.ut.ee/edammap, with the API at https://biit.cs.ut.ee/edammap/api.


****
Util
****

EDAMmap includes a utility program to manage and fill database files with fetched content or otherwise setup prerequisites for other tools, etc. Many of its operations have already been used above, but this section is still included for completeness.

All command-line arguments suppliable to the utility program can be seen with::

  $ java -jar edammap-util-<version>.jar -h

The list of options is very long, as EDAMmap Util extends the `CLI of PubFetcher <https://github.com/edamontology/pubfetcher/wiki/cli>`_, which means that the utility program can run all the same operations as PubFetcher CLI can. In addition to functionality inherited from PubFetcher CLI, operations described in the following table can be executed.

===========================  =============================================  ============  ===========
Parameter                    Parameter args                                 Default       Description
===========================  =============================================  ============  ===========
``-pub-query``               *<file path/URL> <file path/URL> ...*                        Load all publication IDs found in the specified files of QueryType specified with ``--query-type``. A file can either be local or a URL, in which case ``--timeout`` and ``--userAgent`` can be used to change parameters used to fetch it.
``-web-query``               *<file path/URL> <file path/URL> ...*                        Load all webpage URLs found in the specified files of QueryType specified with ``--query-type``. A file can either be local or a URL, in which case ``--timeout`` and ``--userAgent`` can be used to change parameters used to fetch it.
``-doc-query``               *<file path/URL> <file path/URL> ...*                        Load all doc URLs found in the specified files of QueryType specified with ``--query-type``. A file can either be local or a URL, in which case ``--timeout`` and ``--userAgent`` can be used to change parameters used to fetch it.
``-all-query``               *<file path/URL> <file path/URL> ...*                        Load all publication IDs, webpage URLs and doc URLs found in the specified files of QueryType specified with ``--query-type``. A file can either be local or a URL, in which case ``--timeout`` and ``--userAgent`` can be used to change parameters used to fetch it.
``--query-type``             *<QueryType>*                                  ``generic``   Specifies the type of the query files loaded using ``-pub-query``, ``-web-query``, ``-doc-query`` and ``-all-query``. Possible values: ``generic``, ``SEQwiki``, ``msutils``, ``Bioconductor``, ``biotools14``, ``biotools``, ``server``.
``--make-idf``               *<query path/URL> <database path> <IDF path>*                Make the specified IDF file from tokens parsed from queries of type ``-make-idf-type`` loaded from the specified query file. The tokens are not stemmed. Contents for publication IDs, webpage URLs and doc URLs found in queries are loaded from the specified database file. If ``-make-idf-webpages-docs`` is ``true`` (the default), then tokens from webpage and doc content will also be used to make the IDF file and if ``-make-idf-fulltext`` is ``true`` (the default), then tokens from publication fulltext will also be used to make the IDF file. If the specified query file is a URL, then ``--timeout`` and ``--userAgent`` can be used to change parameters used to fetch it. The fetching parameters ``--titleMinLength``, ``--keywordsMinSize``, ``--minedTermsMinSize``, ``--abstractMinLength``, ``--fulltextMinLength`` and ``--webpageMinLength`` can be used to change the minimum length of a usable corresponding part (parts below that length will not be tokenised, thus will not used to make the specified IDF file).
``--make-idf-nodb``          *<query path/URL> <IDF path>*                                Make the specified IDF file from tokens parsed from queries of type ``-make-idf-type`` loaded from the specified query file. The tokens are not stemmed. Contents for publication IDs, webpage URLs and doc URLs found in queries are are not loaded and thus are not used to make the specified IDF file. If the specified query file is a URL, then ``--timeout`` and ``--userAgent`` can be used to change parameters used to fetch it.
``--make-idf-stemmed``       *<query path/URL> <database path> <IDF path>*                Make the specified IDF file from tokens parsed from queries of type ``-make-idf-type`` loaded from the specified query file. The tokens are stemmed. Contents for publication IDs, webpage URLs and doc URLs found in queries are loaded from the specified database file. If ``-make-idf-webpages-docs`` is true (the default), then tokens from webpage and doc content will also be used to make the IDF file and if ``-make-idf-fulltext`` is ``true`` (the default), then tokens from publication fulltext will also be used to make the IDF file. If the specified query file is a URL, then ``--timeout`` and ``--userAgent`` can be used to change parameters used to fetch it. The fetching parameters ``--titleMinLength``, ``--keywordsMinSize``, ``--minedTermsMinSize``, ``--abstractMinLength``, ``--fulltextMinLength`` and ``--webpageMinLength`` can be used to change the minimum length of a usable corresponding part (parts below that length will not be tokenised, thus will not used to make the specified IDF file).
``--make-idf-stemmed-nodb``  *<query path/URL> <IDF path>*                                Make the specified IDF file from tokens parsed from queries of type ``-make-idf-type`` loaded from the specified query file. The tokens are stemmed. Contents for publication IDs, webpage URLs and doc URLs found in queries are are not loaded and thus are not used to make the specified IDF file. If the specified query file is a URL, then ``--timeout`` and ``--userAgent`` can be used to change parameters used to fetch it.
``-make-idf-type``           *<QueryType>*                                  ``biotools``  The QueryType of the query file loaded to make the IDF file with ``--make-idf``, ``--make-idf-nodb``, ``--make-idf-stemmed`` or ``--make-idf-stemmed-nodb``. Possible values: ``generic``, ``SEQwiki``, ``msutils``, ``Bioconductor``, ``biotools14``, ``biotools``, ``server``.
``-make-idf-webpages-docs``  *<boolean>*                                    ``true``      Whether tokens from webpage and doc content will also be used to make the IDF file with ``--make-idf`` or ``--make-idf-stemmed``
``-make-idf-fulltext``       *<boolean>*                                    ``true``      Whether tokens from publication fulltext will also be used to make the IDF file with ``--make-idf`` or ``--make-idf-stemmed``
``--print-idf-top``          *<IDF path> <positive integer n>*                            Print top *n* most frequent terms from the specified IDF file along with their counts (that show in how many documents a term occurs)
``--print-idf``              *<IDF path> <term> <term> ...>*                              Print given terms along with their IDF scores (between 0 and 1) read from the given IDF file. Given terms are preprocessed, but stemming is not done, thus terms in the given IDF file must not be stemmed either.
``--print-idf-stemmed``      *<IDF path> <term> <term> ...>*                              Print given terms along with their IDF scores (between 0 and 1) read from the given IDF file. Given terms are preprocessed, with stemming being done, thus terms in the given IDF file must also be stemmed.
``--biotools-full``          *<file path>*                                                Fetch all content (by following ``"next"`` until the last page) from https://bio.tools/api/tool to the specified JSON file. Fetching parameters ``--timeout`` and ``--userAgent`` can be used.
``--biotools-dev-full``      *<file path>*                                                Fetch all content (by following ``"next"`` until the last page) from https://dev.bio.tools/api/tool to the specified JSON file. Fetching parameters ``--timeout`` and ``--userAgent`` can be used.
``--make-server-files``      *<directory path>*                                           Create new directory with CSS, JavaScript and font files required by EDAMmap-Server. The version of EDAMmap-Server the files are created for must match the version of EDAMmap-Util running the command.
``--make-options-conf``      *<file path>*                                                Create new options configuration file
===========================  =============================================  ============  ===========

To note, ``-pub-query``, ``-web-query``, ``-doc-query``, ``-all-query`` and ``--query-type`` are not standalone operations, but are meant to be used as part of the `Pipeline of operations <https://github.com/edamontology/pubfetcher/wiki/cli#pipeline-of-operations>`_ described in the PubFetcher documentation, allowing to inject IDs read from formats not supported by PubFetcher itself.

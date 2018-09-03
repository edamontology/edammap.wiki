
###########
EDAMmap API
###########

The EDAMmap API is used by sending a JSON request with HTTP POST. The main endpoint is /api, which on the public instance translates to https://biit.cs.ut.ee/edammap/api.

JSON numbers and booleans are converted to strings internally. JSON objects are ignored, meaning there is no hierarchy in the request JSON structure.

****
/api
****

The main endpoint is used for performing one mapping. The key-value pairs in the request JSON fall under two categories: query data and parameters.

Query data
==========

==============  ========================  ===========
Key             Type                      Description
==============  ========================  ===========
name            string                    Name of tool or service
keywords        array of strings          Keywords, tags, etc
description     string                    Short description of tool or service
webpageUrls     array of strings          URLs of homepage, etc
docUrls         array of strings          URLs of documentations
publicationIds  array of strings/objects  PMID/PMCID/DOI of journal article

                                          Note: an article ID can be specified as a string ``"<PMID>\t<PMCID>\t<DOI>"`` or as an object (the only place where a JSON object is not ignored), wherein keys ``"pmid"``, ``"pmcid"``, ``"doi"`` can be used
annotations     array of strings          Existing annotations from EDAM
==============  ========================  ===========

Parameters
==========

Main
----

=========  ==========  ===========
Parameter  Default     Description
=========  ==========  ===========
version    ``"1"``     API version. Currently, only one possible value: ``"1"``.
_`type`    ``"core"``  Detail level of the response. Possible values: ``"core"``, ``"full"``.
txt        ``false``   Also output results to plain text file. The location of the created file can be read from the response.
html       ``false``   Also output results to html file. The location of the created file can be read from the response.
=========  ==========  ===========

Preprocessing
-------------

=========  ============  =====  ===========
Parameter  Default       Min    Description
=========  ============  =====  ===========
numbers    ``true``             Include/exclude freestanding numbers (i.e., that are not part of a word) in pre-processing
stopwords  ``"lucene"``         Do stopwords removal as part of pre-processing, using the chosen stopwords list. Possible values: ``"off"``, ``"corenlp"``, ``"lucene"``, ``"mallet"``, ``"smart"``, ``"snowball"``.
stemming   ``true``             Do stemming as part of pre-processing
minLength  ``1``         ``0``  When all pre-processing steps are done, tokens with length less to this length are removed
=========  ============  =====  ===========

Fetching
--------

==========================  =========  =====  ===========
Parameter                   Default    Min    Description
==========================  =========  =====  ===========
emptyCooldown               ``720``    ``0``  If that many minutes have passed since last fetching attempt of an empty database entry, then fetching can be attempted again, resetting the retry limit
nonFinalCooldown            ``10080``  ``0``  If that many minutes have passed since last fetching attempt of a non-final database entry, then fetching can be attempted again, resetting the retry limit
fetchExceptionCooldown      ``1440``   ``0``  If that many minutes have passed since last fetching attempt of a database entry with fetching error, then fetching can be attempted again, resetting the retry limit
_`retryLimit`               ``3``             How many times can fetching of a still non-final database entry be retried after initial attempt. Setting to ``0`` will disable retrying, setting to a negative value will disable limit.
titleMinLength              ``4``      ``0``  Minimum length of a valid publication title
keywordsMinSize             ``2``      ``0``  Minimum size of a valid publication keywords/MeSH list
minedTermsMinSize           ``1``      ``0``  Minimum size of a valid publication EFO/GO terms list
abstractMinLength           ``200``    ``0``  Minimum length of a valid publication abstract
fulltextMinLength           ``2000``   ``0``  Minimum length of a valid publication full text
_`webpageMinLength`         ``50``     ``0``  Minimum length of a valid web page content (including title)
webpageMinLengthJavascript  ``200``    ``0``  If length of web page content is below this, then refetching using JavaScript support will be attempted
_`timeout`                  ``15000``  ``0``  Connect and read timeout of connections, in milliseconds
==========================  =========  =====  ===========

Mapping
-------

==========================  ==========================  =====  ===========
Parameter                   Default                     Min    Description
==========================  ==========================  =====  ===========
branches                    ``["topic", "operation"]``         Branches to include. Possible values (can choose multiple): ``"topic"``, ``"operation"``, ``"data"``, ``"format"``.
matches                     ``3``                       ``0``  Number of best matches per branch to output
obsolete                    ``false``                          Include obsolete concepts
doneAnnotations             ``true``                           Suggest concepts already used for annotating query. Parents and children of these concepts are not suggested in any case (unless inferiorParentsChildren_ is set to ``true``).
_`inferiorParentsChildren`  ``false``                          Include parents and children of a better matched concept in suggestion results
==========================  ==========================  =====  ===========

Mapping algorithm
^^^^^^^^^^^^^^^^^

====================  =============  =======  =======  ===========
Parameter             Default        Min      Max      Description
====================  =============  =======  =======  ===========
compoundWords         ``0``          ``0``             Try to match words that have accidentally been made compound (given number is maximum number of words in an accidental compound minus one)
mismatchMultiplier    ``2.0``        ``0.0``           Multiplier for score decrease caused by mismatch
matchMinimum          ``1.0``        ``0.0``  ``1.0``  Minimum score allowed for approximate match. Set to ``1`` to disable approximate matching.
positionOffBy1        ``0.35``       ``0.0``  ``1.0``  Multiplier of a position score component for the case when a word is inserted between matched words or matched words are switched
positionOffBy2        ``0.05``       ``0.0``  ``1.0``  Multiplier of a position score component for the case when two words are inserted between matched words or matched words are switched with an additional word between them
positionMatchScaling  ``0.5``        ``0.0``           Set to ``0`` to not have match score of neighbor influence position score. Setting to ``1`` means linear influence.
positionLoss          ``0.4``        ``0.0``  ``1.0``  Maximum loss caused by wrong positions of matched words
scoreScaling          ``0.2``        ``0.0``           Score is scaled before applying multiplier and weighting with other direction match. Setting to ``0`` or ``1`` means no scaling.
conceptWeight         ``1.0``        ``0.0``           Weight of matching a concept (with a query). Set to ``0`` to disable matching of concepts.
queryWeight           ``1.0``        ``0.0``           Weight of matching a query (with a concept). Set to ``0`` to disable matching of queries.
_`mappingStrategy`    ``"average"``                    Choose the best or take the average of query parts matches. Possible value: ``"best"``, ``"average"``.
_`parentWeight`       ``0.5``        ``0.0``           Weight of concept's parent when computing path enrichment. Weight of grand-parent is parent-weight times parent-weight, etc. Set to ``0`` to disable path enrichment.
_`pathWeight`         ``0.7``        ``0.0``           Weight of path enrichment. Weight of concept is ``1``. Set to ``0`` to disable path enrichment.
====================  =============  =======  =======  ===========

IDF
^^^

=================  =========  =======  ===========
Parameter          Default    Min      Description
=================  =========  =======  ===========
conceptIdfScaling  ``0.5``    ``0.0``  Set to ``0`` to disable concept IDF. Setting to ``1`` means linear IDF weighting.
queryIdfScaling    ``0.5``    ``0.0``  Set to ``0`` to disable query IDF. Setting to ``1`` means linear IDF weighting.
labelSynonymsIdf   ``false``           IDF weighting for concept label and synonyms
nameKeywordsIdf    ``true``            IDF weighting for query name and keywords
descriptionIdf     ``true``            IDF weighting for query description
titleKeywordsIdf   ``true``            IDF weighting for publication title and keywords
abstractIdf        ``true``            IDF weighting for publication abstract
=================  =========  =======  ===========

Concept multipliers
^^^^^^^^^^^^^^^^^^^

============================  =======  =======  =======  ===========
Parameter                     Default  Min      Max      Description
============================  =======  =======  =======  ===========
labelMultiplier               ``1.0``  ``0.0``  ``1.0``  Score multiplier for matching a concept label. Set to ``0`` to disable matching of labels.
exactSynonymMultiplier        ``1.0``  ``0.0``  ``1.0``  Score multiplier for matching a concept exact synonym. Set to ``0`` to disable matching of exact synonyms.
narrowBroadSynonymMultiplier  ``1.0``  ``0.0``  ``1.0``  Score multiplier for matching a concept narrow or broad synonym. Set to ``0`` to disable matching of narrow and broad synonyms.
definitionMultiplier          ``1.0``  ``0.0``  ``1.0``  Score multiplier for matching a concept definition. Set to ``0`` to disable matching of definitions.
commentMultiplier             ``1.0``  ``0.0``  ``1.0``  Score multiplier for matching a concept comment. Set to ``0`` to disable matching of comments.
============================  =======  =======  =======  ===========

Query normalisers
^^^^^^^^^^^^^^^^^

==============================  =========  =======  =======  ===========
Parameter                       Default    Min      Max      Description
==============================  =========  =======  =======  ===========
nameNormaliser                  ``0.81``   ``0.0``  ``1.0``  Score normaliser for matching a query name. Set to ``0`` to disable matching of names.
keywordNormaliser               ``0.77``   ``0.0``  ``1.0``  Score normaliser for matching a query keyword. Set to ``0`` to disable matching of keywords.
descriptionNormaliser           ``0.92``   ``0.0``  ``1.0``  Score normaliser for matching a query description. Set to ``0`` to disable matching of descriptions.
publicationTitleNormaliser      ``0.91``   ``0.0``  ``1.0``  Score normaliser for matching a publication title. Set to ``0`` to disable matching of titles.
publicationKeywordNormaliser    ``0.77``   ``0.0``  ``1.0``  Score normaliser for matching a publication keyword. Set to ``0`` to disable matching of keywords.
publicationMeshNormaliser       ``0.75``   ``0.0``  ``1.0``  Score normaliser for matching a publication MeSH term. Set to ``0`` to disable matching of MeSH terms.
publicationMinedTermNormaliser  ``1.0``    ``0.0``  ``1.0``  Score normaliser for matching a publication mined term (EFO, GO). Set to ``0`` to disable matching of mined terms.
publicationAbstractNormaliser   ``0.985``  ``0.0``  ``1.0``  Score normaliser for matching a publication abstract. Set to ``0`` to disable matching of abstracts.
publicationFulltextNormaliser   ``1.0``    ``0.0``  ``1.0``  Score normaliser for matching a publication fulltext. Set to ``0`` to disable matching of fulltexts.
docNormaliser                   ``1.0``    ``0.0``  ``1.0``  Score normaliser for matching a query doc. Set to ``0`` to disable matching of docs.
webpageNormaliser               ``1.0``    ``0.0``  ``1.0``  Score normaliser for matching a query webpage. Set to ``0`` to disable matching of webpages.
==============================  =========  =======  =======  ===========

Query weights
^^^^^^^^^^^^^

==========================  ========  =======  ===========
Parameter                   Default   Min      Description
==========================  ========  =======  ===========
averageScaling              ``10.0``  ``0.0``  Scaling for the average strategy
nameWeight                  ``1.0``   ``0.0``  Weight of query name in average strategy. Set to ``0`` to disable matching of names in average strategy.
keywordWeight               ``1.0``   ``0.0``  Weight of query keyword in average strategy. Set to ``0`` to disable matching of keywords in average strategy.
descriptionWeight           ``1.0``   ``0.0``  Weight of query description in average strategy. Set to ``0`` to disable matching of descriptions in average strategy.
publicationTitleWeight      ``0.25``  ``0.0``  Weight of publication title in average strategy. Set to ``0`` to disable matching of titles in average strategy.
publicationKeywordWeight    ``0.75``  ``0.0``  Weight of publication keyword in average strategy. Set to ``0`` to disable matching of keywords in average strategy.
publicationMeshWeight       ``0.25``  ``0.0``  Weight of publication MeSH term in average strategy. Set to ``0`` to disable matching of MeSH terms in average strategy.
publicationMinedTermWeight  ``0.25``  ``0.0``  Weight of publication mined term (EFO, GO) in average strategy. Set to ``0`` to disable matching of mined terms in average strategy.
publicationAbstractWeight   ``0.75``  ``0.0``  Weight of publication abstract in average strategy. Set to ``0`` to disable matching of abstracts in average strategy.
publicationFulltextWeight   ``0.5``   ``0.0``  Weight of publication fulltext in average strategy. Set to ``0`` to disable matching of fulltexts in average strategy.
docWeight                   ``0.5``   ``0.0``  Weight of query doc in average strategy. Set to ``0`` to disable matching of docs in average strategy.
webpageWeight               ``0.5``   ``0.0``  Weight of query webpage in average strategy. Set to ``0`` to disable matching of webpages in average strategy.
==========================  ========  =======  ===========

Score limits
^^^^^^^^^^^^

==================  =========  =======  =======  ===========
Parameter           Default    Min      Max      Description
==================  =========  =======  =======  ===========
goodScoreTopic      ``0.63``   ``0.0``  ``1.0``  Final scores over this are considered good (in topic branch)
goodScoreOperation  ``0.63``   ``0.0``  ``1.0``  Final scores over this are considered good (in operation branch)
goodScoreData       ``0.63``   ``0.0``  ``1.0``  Final scores over this are considered good (in data branch)
goodScoreFormat     ``0.63``   ``0.0``  ``1.0``  Final scores over this are considered good (in format branch)
badScoreTopic       ``0.57``   ``0.0``  ``1.0``  Final scores under this are considered bad (in topic branch)
badScoreOperation   ``0.57``   ``0.0``  ``1.0``  Final scores under this are considered bad (in operation branch)
badScoreData        ``0.57``   ``0.0``  ``1.0``  Final scores under this are considered bad (in data branch)
badScoreFormat      ``0.57``   ``0.0``  ``1.0``  Final scores under this are considered bad (in format branch)
outputGoodScores    ``true``                     Output matches with good scores
outputMediumScores  ``true``                     Output matches with medium scores
outputBadScores     ``false``                    Output matches with bad scores
==================  =========  =======  =======  ===========

Response
========

The response output can contain more or less information, depending on the specified type_. The section of most interest is probably under core_ under results_.

core
----

success
  ``true`` (if ``false``, then JSON output of `Error handling`_ applies instead of the one below)
version
  ``"1"``
type
  ``"core"``
api
  URL of endpoint where request was sent
txt
  Location of plain text results file (or ``null`` if not created)
html
  Location of HTML results file (or ``null`` if not created)
json
  Location of JSON results file
generator
  Information about the application that generated the response

  name
    Name of the application
  url
    Homepage of the application
  version
    Version of the application
time
  start
    Start time of mapping as UNIX time (in milliseconds)
  startHuman
    Start time of mapping as ISO 8601 combined date and time
  stop
    Stop time of mapping as UNIX time (in milliseconds)
  stopHuman
    Stop time of mapping as ISO 8601 combined date and time
  duration
    Duration of mapping in seconds
mapping
  _`query`
    id
      Unique ID assigned to the query (and by extension, to this response)
    name
      Name of tool or service (as specified in query, ``null`` if not specified)
    keywords
      Array of strings representing keywords, tags, etc (as specified in query, ``null`` if not specified)
    description
      Short description of tool or service (as specified in query, ``null`` if not specified)
    _`webpageUrls`
      Array of strings representing URLs of homepage, etc (as specified in query, ``null`` if not specified)
    _`docUrls`
      Array of strings representing URLs of documentations (as specified in query, ``null`` if not specified)
    _`publicationIds`
      Array of objects representing IDs of journal articles (as specified in query, ``null`` if not specified)

      pmid
        PMID of article
      pmcid
        PMCID of article
      doi
        DOI of article
    annotations
      Array of EDAM URI strings representing existing annotations from EDAM (as specified in query, ``null`` if not specified)
  _`results`
    _`topic`
      Array of objects representing a matched term from the topic branch for the given query, ordered by score. If no results in topic branch, then empty array. If results in topic branch were not asked for in parameters, then ``null``.

      edamUri
        EDAM URI of the matched term
      label
        EDAM label of the matched term
      obsolete
        ``true``, if the term is obsolete; ``false`` otherwise
      _`childOf`
        Array of objects that are parents of the current matched term and that test_ ``"fp"``. Absent if there are no such parents.

        edamUri
          EDAM URI of a parent described above
        label
          EDAM label of such parent
      childOfAnnotation
        Array of objects that are parents of the current matched term and that test_ ``"tp"``. Same structure as in childOf_.
      childOfExcludedAnnotation
        Array of objects that are parents of the current matched term and that test_ ``"fn"``. Same structure as in childOf_.
      parentOf
        Array of objects that are children of the current matched term and that test_ ``"fp"``. Same structure as in childOf_.
      parentOfAnnotation
        Array of objects that are children of the current matched term and that test_ ``"tp"``. Same structure as in childOf_.
      parentOfExcludedAnnotation
        Array of objects that are children of the current matched term and that test_ ``"fn"``. Same structure as in childOf_.
      bestOneQuery
        Best matched query part. Basis for bestOneScore_ calculation and score class_ determination using `Score limits`_ parameters. Basis for final score_ calculation if mappingStrategy_ is ``"best"``. Otherwise (if mappingStrategy_ is ``"average"``), all query parts will be used for calculating final score, use type_ ``"full"`` to see those.

        type
          Name of the type of the query part
        url
          URL of best matched webpage/doc/publication. Absent, if type is not webpage, doc or some publication type.
        value
          Value of best matched keyword or publication keyword. Absent, if type is not keyword or some publication keyword type.
      bestOneConcept
        Term part the best matched query part matched with.

        type
          Name of the type of the term part
        value
          Content of the term part. Absent, if type is ``"none"``.
      score
        _`class`
          One of ``"good"``, ``"medium"``, ``"bad"``. Calculated based on `Score limits`_ parameters and match score of bestOneQuery and bestOneConcept.
        _`bestOneScore`
          If mappingStrategy_ is ``"average"``, then match score of bestOneQuery and bestOneConcept will be stored here. If mappingStrategy_ is not ``"average"``, then will have negative value.
        withoutPathScore
          If parentWeight_ and pathWeight_ are above ``0``, then non path enriched score will be stored here. Otherwise will have negative value.
        _`score`
          Final score of the match
      _`test`
        ``"tp"``, if term was matched and also specified as existing annotation in the query; ``"fp"``, if term was matched, but not specified as existing annotation in query; ``"fn"``, if term was not matched, but was specified as existing annotation in query
    operation
      same structure as in topic_
    data
      same structure as in topic_
    format
      same structure as in topic_
args
  Parameters_

  mainArgs
    Main_ parameters
  processorArgs
    Processing parameters
  preProcessorArgs
    Preprocessing_ parameters
  fetcherArgs
    Fetching_ parameters
  mapperArgs
    Mapping_ parameters

    algorithmArgs
      `Mapping algorithm`_ parameters
    idfArgs
      IDF_ parameters
    multiplierArgs
      `Concept multipliers`_ parameters
    normaliserArgs
      `Query normalisers`_ parameters
    weightArgs
      `Query weights`_ parameters
    scoreArgs
      `Score limits`_ parameters

full
----

The type_ ``"full"`` includes everything from core_, plus the following:

mapping
  queryFetched
    _`webpages`
      Array of metadata objects corresponding to webpageUrls_ in query_
      TODO move to PubFetcher doc, same except missing content key and the startUrl of webpages are the URLs given in webpageUrls_ in query_

      _`fetchTime`
        Time of last retryCounter_ reset as UNIX time (in milliseconds)
      fetchTimeHuman
        Time of last retryCounter_ reset as ISO 8601 combined date and time
      _`retryCounter`
        A refetch can occur if the value of retryCounter_ is less than retryLimit_ (or if any of the cooldown times in Fetching_ parameters has passed since fetchTime_, in which case retryCounter_ is also reset)
      startUrl
        URL given in webpageUrls_ in query_
      finalUrl
        Final URL after potential redirections
      contentType
        HTTP Content-Type header
      statusCode
        HTTP status code
      contentTime
        Time when current webpage content was last set as UNIX time (in milliseconds)
      contentTimeHuman
        Time when current webpage content was last set as ISO 8601 combined date and time
      license
        Software license of the tool the webpage is about (empty if not found or not applicable)
      language
        Programming language of the tool the webpage is about (empty if not found or not applicable)
      titleLength
        Number of characters in webpage title
      contentLength
        Number of characters in webpage content
      title
        The webpage title (from HTML <head>)
      empty
        ``true``, if webpage content is empty; ``false`` otherwise
      usable
        ``true``, if webpage can be used for mapping (it is not broken, not empty and is final); ``false`` otherwise
      final
        ``true``, if webpage content is long enough (at least webpageMinLength_ characters); ``false`` otherwise
      broken
        ``true``, if webpage with given URL could not be fetched; ``false`` otherwise
    docs
      Array of metadata objects corresponding to docUrls_ in query_. Structure of objects same as in webpages_.
    publications
      Array of metadata objects corresponding to publicationIds_ in query_
      TODO move to PubFetcher doc, same except content of fulltext missing

      fetchTime
        Time of last retryCounter_ reset as UNIX time (in milliseconds)
      fetchTimeHuman
        Time of last retryCounter_ reset as ISO 8601 combined date and time
      retryCounter
        A refetch can occur if the value of retryCounter_ is less than retryLimit_ (or if any of the cooldown times in Fetching_ parameters has passed since fetchTime_, in which case retryCounter_ is also reset)
      oa
        ``true`` if article is Open Access; ``false`` otherwise
      journalTitle
        Title of journal the article was published in
      pubDate
        Publication date of article as UNIX time (in milliseconds); negative, if unknown
      pubDateHuman
        Publication date of article as ISO 8601 date; before 1970-01-01, if unknown
      _`citationsCount`
        Number of times article has been cited (according to Europe PMC); negative, if unknown
      citationsTimestamp
        Time when citationsCount_ was last updated as UNIX time (in milliseconds); negative, if citationsCount_ has not yet been updated
      citationsTimestampHuman
        Time when citationsCount_ was last updated as ISO 8601 combined date and time; before 1970-01-01T00:00:00.000Z, if citationsCount_ has not yet been updated
      correspAuthor
        Array of objects representing corresponding authors of the article

        name
          Name of the corresponding author
        orcid
          ORCID iD of the corresponding author
        email
          E-mail of the corresponding author
        phone
          Telephone number of the correponding author
        uri
          Web page of the corresponding author
      visitedSites
        Array of objects representing sites visited for getting content (outside of standard Europe PMC, PubMed and oaDOI resources and also excluding PDFs)

        url
          URL of visited site
        type
          Name of the type of the site (as source)
        from
          URL where link of site was picked up
        timestamp
          Time when link of site was picked up as UNIX time (in milliseconds)
        timestampHuman
          Time when link of site was picked up as ISO 8601 combined date and time
      empty
        ``true``, if all publication parts (except IDs) are empty; ``false`` otherwise
      usable
        ``true``, if at least one publication part (apart from IDs) is usable; ``false`` otherwise
      final
        ``true``, if title, abstract and fulltext are final; ``false`` otherwise
      totallyFinal
        ``true``, if all publication parts are final; ``false`` otherwise
      _`pmid`
        A publication part (like the following pmcid, doi, title, etc), in this case representing the publication PMID

        _`content`
          Content of publication part (in this case, publication PMID as string)
        type
          Name of the type of the publication part content source
        url
          URL of publication part content source
        timestamp
          Time when publication part content was set as UNIX time (in milliseconds)
        timestampHuman
          Time when publication part content was set as ISO 8601 combined date and time
        _`size`
          Number of characters in content
        empty
          ``true``, if content is empty (size is 0); ``false`` otherwise
        usable
          ``true``, if publication part content is long enough (threshold can be influenced be Fetching_ parameters), in other words, publication part content can be used for mapping; ``false`` otherwise
        final
          ``true``, if publication part content is from reliable source and is long enough, in other words, there is no need to try fetching of publication content from another source; ``false`` otherwise
      pmcid
        Publication part representing publication PMCID. Structure same as in pmid_.
      doi
        Publication part representing publication DOI. Structure same as in pmid_.
      title
        Publication part representing publication title. Structure same as in pmid_.
      keywords
        Publication part representing publication keywords. Structure same as in pmid_, except content_ is replaced with "list" and size_ is number of elements in "list".

        list
          Array of string representing publication keywords
      mesh
        Publication part representing publication MeSH terms. Structure same as in pmid_, except content_ is replaced with "list" and size_ is number of elements in "list".

        list
          Array of objects representing publication MeSH terms

          term
            Term name
          majorTopic
            ``true``, if term is major topic of the article
          uniqueId
            MeSH Unique Identifier
      _`efo`
        Publication part representing publication EFO terms. Structure same as in pmid_, except content_ is replaced with "list" and size_ is number of elements in "list".

        list
          Array of objects representing publication EFO terms

          term
            Term name
          count
            Number of times term was mined from fulltext by Europe PMC
          altNames
            Array of strings representing alternative names for term
          dbName
            Database name (e.g., ``"efo"``, ``"GO"``)
          dbIds
            Array of strings representing term IDs in database
      go
        Publication part representing publication GO terms. Structure same as in efo_.
      abstract
        Publication part representing publication abstract. Structure same as in pmid_.
      fulltext
        Publication part representing publication fulltext. Structure same as in pmid_, except content_ is missing.
  results
    topic/operation/data/format
      Array of objects defined in topic_

      parts
        Array of objects representing scores from each query part that are used in calculating final score (using weights from `Query weights`_ parameters), in case mappingStrategy_ is ``"average"``. Absent, if mappingStrategy_ is not ``"average"``.

        queryMatch
          type
            Name of the type of the query part
          url
            URL of best matched webpage/doc/publication. Absent, if type is not webpage, doc or some publication type.
          value
            Value of best matched keyword or publication keyword. Absent, if type is not keyword or some publication keyword type.
          score
            Intermediate score of matching to query part from all concept term parts
        conceptMatch
          type
            Name of the type of the term part
          value
            Content of the term part. Absent, if type is ``"definition"``, ``"comment"`` or ``"none"``.
          score
            Intermediate score of matching to concept term part from query part
        score
          Score of the part
counts
  conceptsSize
    Total number of concepts in the used EDAM ontology
  topicSize
    Number of concepts from topic branch
  operationSize
    Number of concepts from operation branch
  dataSize
    Number of concepts from data branch
  formatSize
    Number of concepts from format branch
  _`queriesSize`
    Number of queries. Always ``1``. Can be bigger in output of `edammap-cli <https://github.com/edamontology/edammap/tree/master/cli>`_.
  _`resultsSize`
    Number of results. Always ``1``. Can be bigger in output of `edammap-cli <https://github.com/edamontology/edammap/tree/master/cli>`_.
  tp
    topic
      Number of matched terms from the topic branch that test_ ``"tp"``
    operation
      Number of matched terms from the operation branch that test_ ``"tp"``
    data
      Number of matched terms from the data branch that test_ ``"tp"``
    format
      Number of matched terms from the format branch that test_ ``"tp"``
    total
      Total number of matched terms that test_ ``"tp"``
  fp
    Same structure as in tp, but for matched terms that test_ ``"fp"``
  fn
    Same structure as in tp, but for matched terms that test_ ``"fn"``
measures
  Measures of EDAMmap performance against existing annotations provided in query. Does not make much sense in case of one query-results pair (if queriesSize_ and resultsSize_ are ``1``), but included for completeness.

  _`precision`
    `The precision <https://en.wikipedia.org/wiki/Precision_and_recall#Precision>`_

    topic
      Precision in the topic branch
    operation
      Precision in the operation branch
    data
      Precision in the data branch
    format
      Precision in the format branch
    total
      Precision over all branches
  recall
    `Recall <https://en.wikipedia.org/wiki/Precision_and_recall#Recall>`_. Same structure as in precision_.
  f1
    `F1 score <https://en.wikipedia.org/wiki/F1_score>`_. Same structure as in precision_.
  f2
    `F2 score <https://en.wikipedia.org/wiki/F1_score>`_. Same structure as in precision_.
  Jaccard
    `Jaccard index <https://en.wikipedia.org/wiki/Jaccard_index>`_. Same structure as in precision_.
  AveP
    `Average precision <https://en.wikipedia.org/wiki/Information_retrieval#Average_precision>`_. Same structure as in precision_.
  RP
    `R-precision <https://en.wikipedia.org/wiki/Information_retrieval#R-Precision>`_. Same structure as in precision_.
  DCG
    `Discounted cumulative gain <https://en.wikipedia.org/wiki/Discounted_cumulative_gain>`_. Same structure as in precision_.
  DCGa
    `DCG (alternative) <https://en.wikipedia.org/wiki/Discounted_cumulative_gain>`_. Same structure as in precision_.

Examples
========

One way to try the API is to send JSON data using ``curl``. For example, for sending the input ::

  {
    "name": "test"
  }

issue the command ::

  curl -H "Content-Type: application/json" -X POST -d '{"name":"test"}' https://biit.cs.ut.ee/edammap/api

In the output, no results can be seen::

    "results" : {
      "topic" : [ ],
      "operation" : [ ],
      "data" : null,
      "format" : null
    }

Which is not surprising, given only the tool name was given ("test"), which is too little for EDAMmap to work with.

A more meaningful input might look like this::

  {
    "name": "g:Profiler",
    "webpageUrls": [ "https://biit.cs.ut.ee/gprofiler/" ],
    "docUrls": [ "https://biit.cs.ut.ee/gprofiler/help.cgi" ],
    "publicationIds": [
      "17478515\t\t10.1093/nar/gkm226",
      {
        "pmcid": "PMC3125778"
      },
      {
        "pmid": "27098042",
        "doi": "10.1093/nar/gkw199"
      }
    ],
    "annotations": [
      "http://edamontology.org/topic_1775",
      "operation_2436",
      "data_3021",
      "http://edamontology.org/format_1964"
    ],
    "branches": [ "topic", "operation", "data", "format" ],
    "matches": 5,
    "obsolete": true
  }

For testing, this input could be saved in a file, e.g. ``input.json``, and then the following command run::

  curl -H "Content-Type: application/json" -X POST -d '@/path/to/input.json' https://biit.cs.ut.ee/edammap/api

***********
Prefetching
***********

Once a query has been received by the API, content corresponding to webpageUrls_, docUrls_ and publicationIds_ has to be fetched (unless it has been fetched and stored in some previous occurrence), before mapping can take place.

This content could be tried to be prefetched as a separate step, before the mapping query is sent. This is useful in the web application, where content can be fetched as soon as the user has entered the corresponding query details, and thus mapping time could be less when the query is submitted. It might be of less use in the API, but has been included nevertheless.

/api/web
========

Request
-------

Links, whose content is to be prefetched, are specified as an array of strings under the JSON key webpageUrls_.

In addition to webpageUrls_, parameters from Fetching_ can be used, as these can influence the fetching.

Response
--------

The main result of the query is not the content of the response, but the contents of the requested links being present on the server. However, some informational output is still provided.

success
  ``true`` (if ``false``, then JSON output of `Error handling`_ applies instead of the one below)
webpageUrls
  Array of objects describing the completeness of each link content on the server

  id
    A webpage URL specified in the request
  status
    The status of that webpage. One of ``"broken"``, ``"empty"``, ``"non-final"``, ``"final"``.

/api/doc
========

Analogous to `/api/web`_, except for documentation and that JSON key docUrls_ has to be used.

/api/pub
========

Request
-------

Journal articles, whose content is to be prefetched, are specified using a PMID and/or PMCID and/or DOI. This is done as an array of strings and objects under the JSON key publicationIds_. If the ID is specified as a string, it has to be in the form ``"<PMID>\t<PMCID>\t<DOI>"``. If it is specified as an object, the keys ``"pmid"``, ``"pmcid"``, ``"doi"`` are to be used.

In addition to publicationIds_, parameters from Fetching_ can be used, as these can influence the fetching.

Response
--------

The main result of the query is not the content of the response, but the contents of the requested articles being present on the server. However, some informational output is still provided.

success
  ``true`` (if ``false``, then JSON output of `Error handling`_ applies instead of the one below)
publicationIds
  Array of objects describing the completeness of each article content on the server

  id
    IDs describing one publication specified in the request

    pmid
      The PMID of the publication
    pmcid
      The PMCID of the publication
    doi
      The DOI of the publication
  status
    The status of that publication. One of ``"empty"``, ``"non-usable"``, ``"non-final"``, ``"final"``, ``"totally final"``.

Example
=======

Try to prefetch the publication with PMID "23479348" and PMCID "PMC3654706", increasing connect and read timeout_ to give the server more time to fetch the whole publication::

  curl -H "Content-Type: application/json" -X POST -d '{"publicationIds":["23479348\tPMC3654706\t"],"timeout":30000}' https://biit.cs.ut.ee/edammap/api/pub

Sample output::

  {
    "success" : true,
    "publicationIds" : [ {
      "id" : {
        "pmid" : "23479348",
        "pmcid" : "PMC3654706",
        "doi" : "10.1093/BIOINFORMATICS/BTT113"
      },
      "status" : "final"
    } ]
  }

**************
Error handling
**************

If ``"success"`` is ``true`` in the JSON output, then HTTP status code was "200 OK" and the rest of JSON is in a format described above.

If ``"success"`` is ``false`` in the JSON output, then something has gone wrong, the HTTP status code is `400 Bad Request`_ or `500 Internal Server Error`_ and the rest of JSON will be in one of the following formats.

400 Bad Request
===============

Status code 400 means something was done wrong on the client side (syntax error, bad parameter value, etc) and the error should be fixed by the client, before another attempt is made.

Output JSON will have following format:

success
  ``false``
status
  ``400``
message
  A string describing the error
time
  Timestamp string (as ISO 8601 combined date and time) when the error occurred

500 Internal Server Error
=========================

Status code 500 is a catch all for all other errors. Usually, it should be some problem on the server side. It might be temporary, so another try later might result in a success. It might also be an unforeseen problem on the client side. There's a strong chance there is a bug somewhere, so feedback with a timestamp is appreciated (to `GitHub issues <https://github.com/edamontology/edammap/issues/>`_ or by contacting the author).

Output JSON will have following format:

success
  ``false``
status
  ``500``
time
  Timestamp string (as ISO 8601 combined date and time) when the error occurred

Examples
========

Syntax error in JSON
--------------------

::

  curl -H "Content-Type: application/json" -X POST -d '{"name"}' https://biit.cs.ut.ee/edammap/api

::

    {
        "success": false,
        "status": 400,
        "message": "Invalid token=CURLYCLOSE at (line no=1, column no=8, offset=7). Expected tokens are: [COLON]",
        "time": "2018-05-28T12:59:57.389Z"
    }

Bad parameter value
-------------------

::

  curl -H "Content-Type: application/json" -X POST -d '{"name":"test","goodScoreTopic":2}' https://biit.cs.ut.ee/edammap/api

::

    {
        "success": false,
        "status": 400,
        "message": "Param 'goodScoreTopic=2.0' is above limit 1.0",
        "time": "2018-05-28T13:02:53.616Z"
    }

Some other illegal requests
---------------------------

::

  curl -H "Content-Type: application/json" -X POST -d '{"name":"test","annotations":["http://edamontology.org/1775"]}' https://biit.cs.ut.ee/edammap/api

::

    {
        "success": false,
        "status": 400,
        "message": "Illegal EDAM URI: http://edamontology.org/1775",
        "time": "2018-05-28T14:07:50.164Z"
    }

::

  curl -H "Content-Type: application/json" -X POST -d '{"name":"test","publicationIds":["23479348\tPMC3654706"]}' https://biit.cs.ut.ee/edammap/api

::

    {
        "success": false,
        "status": 400,
        "message": "Publication ID has illegal number of parts (2), first part is 23479348",
        "time": "2018-05-28T14:09:04.032Z"
    }

::

  curl -H "Content-Type: application/json" -X POST -d '{"name":"test","webpageUrls":["biit.cs.ut.ee/gprofiler"]}' https://biit.cs.ut.ee/edammap/api

::

    {
        "success": false,
        "status": 400,
        "message": "Malformed URL: biit.cs.ut.ee/gprofiler",
        "time": "2018-05-28T14:10:23.651Z"
    }

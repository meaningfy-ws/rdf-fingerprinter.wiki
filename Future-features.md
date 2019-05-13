# TODO
## Create HTML5 reports
Need to migrate the report away from the Latex towards single page HTML5. Ideally the approach would use a combination of a template language (e.g. Mustache, Jinja etc.) and SPARQL queries. 

Alternatively search for projects that implement some forms of document generation based on RDF structures. 

One such technology is [SWP](SPARQL Web Pages - User Guide) highlighted [here](https://www.topquadrant.com/technology/sparql-web-pages-swp/). By the way I just discovered that TopBraid just made SWP available in all versions of TopbraidComposer (presumably the free one as well). Is there any independent SWP implementation? Can we mimic something like that with Mustache or implement the spec? 

Next is a list of possibly relevant projects:
* Another project implement this goal of LODE and [WiDoco](https://github.com/dgarijo/Widoco) projects focusing on visualizing ontologies. 
* [OntoSpy](http://lambdamusic.github.io/Ontospy/)
* [Frensel](https://www.w3.org/2005/04/fresnel-info/) 
* [RDForm](https://github.com/simeonackermann/RDForm)
* [OSLO spec gen](https://github.com/Informatievlaanderen/OSLO-SpecificationGenerator)
* [RDF2HTML converter1](https://github.com/openumea/RDFtoHTML)
* [RDF2HTML converter2](https://github.com/edmondchuc/RDF2HTML)
* [BIB LOD to HTML](https://github.com/NatLibFi/bib-lod-ui)

* [LODStats](https://github.com/cmader/LODStats/blob/master/lodstats)

## Create XSL-FO reports
* how about setting up a simple project which takes a structured set of Sparql queries, generated JSON structure with the sparql query results, which is then fed into the document templates using mustache templating language
* once there is an xsl-fo document then it can be transformed into HTML, PDL, word, Markup, etc

# Improve the reports for APs
* revise the concepts

# Add Lexicalisation AP report
* search for lexicalisation and annotation properties 
** rdfs:label, rdfs:comment
** skos:prefLabel, skos:altLabel,skos:definition,skos:scopeNote (expecting them to be data properties)
** skos:prefLabel, skos:altLabel,skos:definition,skos:scopeNote (expecting them to be reified data properties like VocBench3 does)
** skosxl:prefLabel, skosxl:altLabel (expecting them to be object properties)
* add possibility to configure other, new annotation properties to be included
* create the lexicalisation profile per resource type i.e. what lexicalisation properties are used and which languages are covered for each of them
* note: un-typed resources with annotations are are of undefined type
* create AP for the lexicalisation properties only (i.e. domain type, property, range-language, cardinality, confidence/frequency) 

# Add VOID statistics report
* take the SPARQL queries from the VOID spec
* add a report on dependecy between namespaces (see already existing source code in another project)

# Add alignment coverage report
* given a source and target vocabulary and an aliment (in EDOAL or SKOS formats) provide statistics answering some questions as the following. 
* what is the number of distinct subjects from source involved in alignment?
* what is the number of distinct objects from target involved in alignment?
* what are the relative portions covered by the alignment?

# Add SKOS structural report
* for each concept that has children (i.e. is a parent) get the number of direct children, distance to the top concept, number of parents
* aggregated number of children at depth level
* simplified diagram of the graph shape
* tree symmetry metrics
* search and implement for graph/tree metrics
* search and implement forest metrics (e.g compare trees to each other)

# Add ontology metrics from papers 
* read few papers and add ontology metrics that apply to SKOS and other instance data 



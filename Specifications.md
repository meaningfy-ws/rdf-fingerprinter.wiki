# Table of contents 
- [Report generator module](#report-generator-module)
- [Data Source module](#data-source-module)
- [Data generator module](#data-generator-module)
- [Data Context class](#data-context-class)
- [Cascading query module](#cascading-query-module)
- [Project manager module](#project-manager-module)

# Report generator module
purpose: given a generated data context and a document template (e.g. mustache, jinja2) generate the final report.
input: (a) data context (b) document template 
output: final report (HTML, PDF, package, static website, etc. )
variations of report generators:
- HTML + JINJA2 - generates the final report gtom JINJA2 templates and generated/existent data
- PyLatex - generates the final report based on hadcoded document structure
- XML/XSL-FO + JINJA2 - generates an XML document ready for XSL-FO

# Data Source module 
purpose: makes data available from various sources to the fingerprinter and allows writing the necessary data on disk. 
input: configuration specification as python dictionary
output: (a) pandas dataframe or (b) rdflib graph
variations of data sources: 
- tabular - either (a) any flavours of CSV-like file or (b) a triple source + a SPARQL query
- triples - either (a) any flavours of RDF files or (b) SPARQL endpoint

# Data generator module
purpose: build data context from the data sources such that it is directly usable in the template files
input: data source(s) and eventually additional configuration
output: data context - a python dictionary(-like) structure ready to be used in/by the document template
variations of data sources: 
- simple CSV - turns the CSV source into a data context
- simple aggregated CSV - turns the CSV source into data context following an aggregation configuration
- cascading query - turns a configuration of cascading queries into a data context (explained below)

# Data Context class
purpose: a class for keeping the data structure sain , always providing some (optional) contextual descriptions to the actual data object
Example structure:
```json
    "data": {
        "context": {},
        "data": [
            {   "context": {},
                "data": [1,2,3]},
            {   "context": {},
                "data": [4,5,6]}
        ]
    }
```

# Cascading data constructor module [new specification]
purpose: generate the data context (a tree document) from the input data source following the tree scheme described in the template

provided a dataset and a configuration of cascading queries, execute the cascading queries according to the definition and generate a data context object 
input: (a) a data source, (b) configuration of cascading queries
output: data context (a tree document)

```json
{
    "key1":{
        "@entity": [ "ns1:concepScheme" ],
        "skosxl:prefLabel" : {},
    },

    "key2":
    {
        "@type": "skos:Concept",
        "@exclude": ["skos:broader"],
        "@include": ["skos:prefLabel", "skos:altLabel"],
        "skosxl:prefLabel" : {
            "@include": ["skosxl:literalForm"],
        },
    },
}
```

The above configuration is transformed into four SPARQL queries as presented below
```sparql
# 1st level key1
select ?subject ?predicate ?object
{
	VALUES ?subject { ns1:concepScheme }
	VALUES ?predicate { skosxl:prefLabel }
    ?subject ?predicate ?object .    
}

# 2nd level key1
select ?subject ?predicate ?object
{
	VALUES ?subject { "skosxl:prefLabel URI or bNode" }	
    ?subject ?predicate ?object .

    FILTER ( ?predicate NOT IN {dct:modified, } )
}


#1st level key2
select ?subject ?predicate ?object
{
	VALUES ?type { skos:Concept }
	?subject a ?type .

	VALUES ?predicate { skos:prefLabel skos:altLabel }
    ?subject ?predicate ?object .

}

#2nd level key2
select ?subject ?predicate ?object
{
	VALUES ?subject { "skosxl:prefLabel URI or bNode" }
	VALUES ?predicate { skosxl:literalForm }
    ?subject ?predicate ?object .
}
```


# Cascading query module [old specification]
purpose: provided a dataset and a configuration of cascading queries, execute the cascading queries according to the definition and generate a data context object 
input: (a) a data source, (b) configuration of cascading queries
output: data context 

Example: configuration of cascading queries. The purpose of this cascading query is to first execute the topmost query and extract a set of list of values for *class_p* variable. The child query then is executed for every result in parent query resulting in just as many or fewer result sets containing values for *label* and *description*. This is in a way designed aggregation base on the SPARQL query results and variable bindings. The bindings are defined in the child structure referring to variables in the parent.

```json
{
            "@type": "Query",
            "@id": "fingerprint",
            "query_text": "here goes the escaped SPARQL query",
            "query_file": "./query/fingerprint.rq"
        },
        {
            "@type": "Query",
            "@id": "cascade1",
            "bound_constant": {
                "s": "<http://publications.europa.eu/resource/authority/human-sex>"
            },
            "query_text": "select distinct ?class_p \\r\\nwhere {\\r\\n   ?s a ?class_p\\r\\n} \\r\\n",
            "cascade_query": [
                {
                    "@type": "Query",
                    "@id": "cascade2",
                    "query_text": "select distinct ?label ?description\\r\\nwhere {\\r\\n   ?class_c rdfs:label|skos:prefLabel ?label .\\r\\n   ?class_c rdfs:comment|skos:definition ?description .\\r\\n   filter (lang(?label)=?lang && lang(?description)=?lang )\\r\\n} \\r\\n",
                    "bound_varaibles": {
                        "class_c": "class_p"
                    },
                    "bound_constant": {
                        "lang": "\"en\""
                    }
                }
            ]
        }
    ]
```

Example: resulting data source from executing
```json
"results": [
        {
            "@type": "QueryResult",
            "@id": "qr1",
            "query_id": "cascade1",
            "bindings": {
                "s": "<http://publications.europa.eu/resource/authority/human-sex>"
            },
            "result_set": "pandas object with the query results {?class_c : [1,2,3]}",
            "cascade_result": [
                {
                    "@type": "QueryResult",
                    "@id": "qr1",
                    "query_id": "cascade2",
                    "bindings": {
                        "lang": "\"en\"",
                        "class_c": "1"
                    },
                    "result_set": "pandas object with the query results {?class_c : [1,1], ?label : [\"label class1\",\"label2 class 1\"], ?description : [\"descr 1 cl 1\",\"descr 2 cl 1\"] }"
                },
                {
                    "@type": "QueryResult",
                    "@id": "qr1",
                    "query_id": "cascade2",
                    "bindings": {
                        "lang": "\"en\"",
                        "class_c": "2"
                    },
                    "result_set": "pandas object with the query results {?class_c : [2,2], ?label : [\"label class2\",\"label2 class 2\"], ?description : [\"descr 1 cl 2\",\"descr 2 cl 2\"] }"
                },
                {
                    "@type": "QueryResult",
                    "@id": "qr1",
                    "query_id": "cascade2",
                    "bindings": {
                        "lang": "\"en\"",
                        "class_c": "3"
                    },
                    "result_set": "pandas object with the query results {?class_c : [3,3], ?label : [\"label class3\",\"label2 class 3\"], ?description : [\"descr 1 cl 3\",\"descr 2 cl 3\"] }"
                }
            ]
        }
    ]
```

# Project manager module
purpose: provided a project folder manage the input and output of the data and report generation. The project structure is predefined setting some conventions and expectations. This component is responsible for report generation using the project configuration and data. 
input: the path to a folder
output: generated report 

Example project structure:
```bash
/ProjectFolder
  /template # the folder where the HTML and JINJA templates live
    /fragment # put all the document parts into this folder 
    /css # optional import into HTML
    /js  # optional import into HTML
    main.html  # the main JINJA document that will be executed by the engine. it is also optional and may be configured in the config file
  /output # where shall be output be written (eventually copying the additional css and js files)
  report.json # configuration for all the project aspects
```

# Report generator class
generates the final report gtom JINJA2 templates and generated/existent data

# Configuration class reader
reading /writign the config file
```json
{
}
```

# Data cascading class
eitehr with (1) CSV, (2) SPARQL queries text or (3) *.rq files with SPARQL text 
exampels:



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

# cascading query module
purpose: provided a dataset and a configuration of cascading queries, execute the cascading queries according to the definition and generate a data context object 
input: (a) a data source, (b) configuration of cascading queries
output: data context 

Example: configuration of cascading queries
```json
```

Example: resulting data source from executing
```json
```


# Project reader

```bash
/ProjectFolder
  /template
    /fragments
    /css
    /js
    main.html
  /output
  report.json
```
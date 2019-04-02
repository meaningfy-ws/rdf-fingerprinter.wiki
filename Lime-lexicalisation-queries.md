# Introduction
This page provides SPARQL queries for calculating LIME lexialisations for RDFS, SKOS and SKOS-XL lexicalisation models. 

References:
[Lime model](https://www.w3.org/community/ontolex/wiki/Final_Model_Specification#Metadata_.28lime.29)
[Sandbox SPARQL endpoint](http://publications.europa.eu/webapi/rdf/sparql)

The aim is to provide a set of SPARQL endpoints that generates basic LIME metadata in the RDF and/or CSV forms. Primary descriptions are provided hrough instances of LexicalisationSet/ConceptualisationSet and partitions. 

# SKOS core model
## dataset level stats
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>

# lexicalisation statistics for [entire dataset] [skos core model] 
select *
#from <http://eurovoc.europa.eu/100141>
where 
{
  # top level bindings
  #bind ( "en" as ?language )
  #bind ( skos: as ?lexicalisationModel )
  values ?lexicalisationRelation {skos:prefLabel skos:altLabel skos:hiddenLabel}

  # unique references in dataset
  { select (count(distinct ?reference) as ?referencesTotal)
     {
       #?lexicalisationRelation have to be bound inside the sub-query to get a total
       values ?lexicalisationRelation {skos:prefLabel skos:altLabel skos:hiddenLabel}  
       ?reference ?lexicalisationRelation ?lexicalEntry .
     }
  }
  # unique references per lexical relation
  { select (count(distinct ?reference) as ?referencesPerRelation) ?lexicalisationRelation 
     { 
     	#?lexicalisationRelation are bound one by one from outside the sub-query
       ?reference ?lexicalisationRelation ?lexicalEntry .
     }
  }
  # unique lexical entries in dataset
  { select (count(distinct ?lexicalEntry) as ?lexicalEntriesTotal)
     {    
       #?lexicalisationRelation have to be bound inside the sub-query to get a total
       values ?lexicalisationRelation {skos:prefLabel skos:altLabel skos:hiddenLabel}  
       ?reference ?lexicalisationRelation ?lexicalEntry .
     }
  }
  # unique lexical entries per lexical relation
  { select (count(distinct ?lexicalEntry) as ?lexicalEntriesPerRelation) ?lexicalisationRelation
     {    
       #?lexicalisationRelation are bound one by one from outside the sub-query
       ?reference ?lexicalisationRelation ?lexicalEntry .
     }
  }
} 
```
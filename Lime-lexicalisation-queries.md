# Introduction
This page provides SPARQL queries for calculating LIME lexialisations. The envisioned target lexiclaisation models are for RDFS, SKOS, SKOS-XL and LEMON. 

Below is provided a set of queries for SKOS model, the same queries can be applied to RDFS or any other lexicalisation based on direct data properties. For SKOS-XL and LEMON lexiclisations more work needs to be done. 

References:

* [Lime model](https://www.w3.org/community/ontolex/wiki/Final_Model_Specification#Metadata_.28lime.29)
* [Sandbox SPARQL endpoint](http://publications.europa.eu/webapi/rdf/sparql)

The aim is to provide a set of SPARQL endpoints that generates basic LIME metadata in the RDF and/or CSV forms. Primary descriptions are provided hrough instances of LexicalisationSet/ConceptualisationSet and partitions. 

# SKOS core model lexicalisation statistics

## Dataset level stats general
lexicalisation statistics for [entire dataset] [skos core model] [general]
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>

select distinct ?referencesTotal ?lexicalEntriesTotal
#from <http://eurovoc.europa.eu/100141>
where 
{
  # unique references in dataset
  { select (count(distinct ?reference) as ?referencesTotal)
     {
       #?lexicalisationRelation have to be bound inside the sub-query to get a total
       values ?lexicalisationRelation {skos:prefLabel skos:altLabel skos:hiddenLabel}  
       ?reference ?lexicalisationRelation ?lexicalEntry .
     }
  }
 
  # unique lexical entries in dataset
  { select (count(distinct ?lexicalEntry) as ?lexicalEntriesTotal)
     {    
       #?lexicalisationRelation have to be bound inside the sub-query to get a total
       values ?lexicalisationRelation {skos:prefLabel skos:altLabel skos:hiddenLabel }  
       ?reference ?lexicalisationRelation ?lexicalEntry .
     }
  }
}
```
## Dataset level stats agregated per property
lexicalisation statistics for [skos core model] [per property]
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>

select ?lexicalisationRelation ?lexicalEntriesPerRelation ?referencesPerRelation ?lexicalisationsPerRelation
#from <http://eurovoc.europa.eu/100141>
where 
{
  values ?lexicalisationRelation {skos:prefLabel skos:altLabel skos:hiddenLabel}

  # unique lexical entries per lexical relation
  { select (count(distinct ?lexicalEntry) as ?lexicalEntriesPerRelation) ?lexicalisationRelation
     {    
       #?lexicalisationRelation are bound one by one from outside the sub-query
       ?reference ?lexicalisationRelation ?lexicalEntry .
     }group by ?lexicalisationRelation
  } 
  # unique references per lexical relation
  { select (count(distinct ?reference) as ?referencesPerRelation) ?lexicalisationRelation 
     { 
      #?lexicalisationRelation are bound one by one from outside the sub-query
       ?reference ?lexicalisationRelation ?lexicalEntry .
     } group by ?lexicalisationRelation
  }
  # unique lexicalisations per relation
  { select (count (distinct *) as ?lexicalisationsPerRelation) ?lexicalisationRelation
     {    
       ?reference ?lexicalisationRelation ?lexicalEntry .
     }group by ?lexicalisationRelation
  }  
}
```

## Dataset level stats agregated per property/language
lexicalisation statistics for [skos core model] [per property / per language]
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>

select ?lexicalisationRelation ?language (count(distinct *) as ?lexicalisations)
#from <http://eurovoc.europa.eu/100141>
where 
{  
  values ?lexicalisationRelation { skos:prefLabel skos:altLabel skos:hiddenLabel }
  
  ?reference ?lexicalisationRelation ?lexicalEntry .
  filter (lang(?lexicalEntry) = ?language)
    
  ####################################################################
  # unique languages encountered
  {select distinct ?lang as ?language
    {
      #?lexicalisationRelation have to be bound inside the sub-query to get a total
      values ?lexicalisationRelation { skos:prefLabel skos:altLabel skos:hiddenLabel }
      ?reference ?lexicalisationRelation ?lexicalEntry .
      bind (lang(?lexicalEntry) as ?lang)
    }
  }    
      
} 
group by ?lexicalisationRelation ?language
order by ?lexicalisationRelation ?language
```

## Dataset level stats agregated per property/type
lexicalisation statistics for [skos core model] [per property / per type]
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>

select ?lexicalisationRelation ?type (count(distinct *) as ?lexicalisations)
#from <http://eurovoc.europa.eu/100141>
where 
{  
  values ?lexicalisationRelation { skos:prefLabel skos:altLabel skos:hiddenLabel }

  ?reference ?lexicalisationRelation ?lexicalEntry .
  ?reference a ?type .
    
  ####################################################################
  # unique resource types encountered
  {select distinct ?type ?lexicalisationRelation
    {
      #?lexicalisationRelation have to be bound inside the sub-query to get a total
      #values ?lexicalisationRelation { skos:prefLabel skos:altLabel skos:hiddenLabel }
      ?reference ?lexicalisationRelation ?lexicalEntry .
      ?reference a ?type .
    }
  }      
} 
group by ?lexicalisationRelation ?type
order by ?lexicalisationRelation ?type
```
# Examples

Recent initiatives building geospatial knowledge graphs include:

- US: KnowWhereGraph  https://knowwheregraph.org 
         (https://www.nsf.gov/awardsearch/showAward?AWD_ID=2033521 and previously 
          https://www.nsf.gov/awardsearch/showAward?AWD_ID=1936677)
- NL: https://geonovum.github.io/NEN3610-Linkeddata/
   "4. Review available standards, manuals: 
   -  Rules for developing ontologies in the Web Ontology Language (OWL)
   - INSPIRE - Guidelines for the RDF encoding of spatial data
   - W3C - Spatial Data on the Web Best Practices 
   - Meaningfully connecting information with BP4mc2 practical experiences
   - Linked Data Proxy (LDProxy)
- GR: GeoQA project buidling YAGO2geo https://geoqa.di.uoa.gr 

The EU knowledge graph (https://linkedopendata.eu/wiki/The_EU_Knowledge_Graph) so far is not very spatial, e.g. the entry for Austria (https://linkedopendata.eu/wiki/Item:Q16) only includes the country centroid


# Archiving Knowledge graphs

RDF triples can simply be archived as CSV.

## Behavior

In addition to [SPARQL](https://en.wikipedia.org/wiki/SPARQL) (a W3C standard declarative query language for querying graph data) there is also [Cypher](https://en.wikipedia.org/wiki/Cypher_(query_language)) for Neo4j which was opened up through the [openCypher](https://opencypher.org/) project in October 2015.

Spatial support is available via GeoSPARQL and [Cypher spatial functions](https://neo4j.com/docs/cypher-manual/current/functions/spatial/), respectively.


## Challenges 

Challenges for archiving knowledge graphs include:

- Many thesauri are not stable enough for long-term archiving 
- Graph DB exports, e.g. from the popular Neo4J database contain more information than can be represented in RFD triples. A RDF compatibility plugin for Neo4J does exist, however, it remains to be determined whether / to what degree this can be helpful for archiving 


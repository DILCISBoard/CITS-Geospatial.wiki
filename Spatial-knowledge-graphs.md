[There is no single commonly accepted definition of a knowledge graph.](https://en.wikipedia.org/wiki/Knowledge_graph#Definitions)

# Examples

Recent initiatives building geospatial knowledge graphs include:

- US: **KnowWhereGraph** https://knowwheregraph.org 
         (https://www.nsf.gov/awardsearch/showAward?AWD_ID=2033521 and previously 
          https://www.nsf.gov/awardsearch/showAward?AWD_ID=1936677)
   - Public repositories: https://github.com/KnowWhereGraph 
   - Based on [Ontotext GraphDB](https://www.ontotext.com/blog/graphdb-in-action-putting-the-most-reliable-rdf-database-to-work/) ([proprietary with free version](https://www.ontotext.com/products/graphdb/))
- NL: https://geonovum.github.io/NEN3610-Linkeddata/ review available standards, manuals: 
   -  Rules for developing ontologies in the Web Ontology Language (OWL)
   - INSPIRE - Guidelines for the RDF encoding of spatial data
   - W3C - Spatial Data on the Web Best Practices 
   - Meaningfully connecting information with BP4mc2 practical experiences
   - Linked Data Proxy (LDProxy)
- GR: GeoQA project buidling **YAGO2geo** https://geoqa.di.uoa.gr 
   - https://yago2geo.di.uoa.gr
   - Contains administrative data taken from official datasets of three countries: [Greece](http://linkedopendata.gr/dataset/greek-administrative-geography),  [UK](https://www.ordnancesurvey.co.uk/business-and-government/products/boundaryline.html) and [Ireland](https://www.nidirect.gov.uk/campaigns/ordnance-survey-of-northern-ireland). YAGO2geo also contains geospatial information for the every country extracted from [GADM](https://gadm.org/) as well as other types of features, such as lakes and streams, from [OpenStreetMap](https://www.openstreetmap.org/).
- The **EU knowledge graph** (https://linkedopendata.eu/wiki/The_EU_Knowledge_Graph), e.g. the entry for Austria (https://linkedopendata.eu/wiki/Item:Q16) includes:
   - [coordinate location](https://linkedopendata.eu/wiki/Property:P127) ... the country centroid
   - [locator map image](https://linkedopendata.eu/wiki/Property:P55)
   - [geoshape](https://linkedopendata.eu/wiki/Property:P238) ... GeoJSON https://commons.wikimedia.org/wiki/Data:Austria.map
   - [coordinates of northernmost point](https://linkedopendata.eu/wiki/Property:P201)
   - [coordinates of easternmost point](https://linkedopendata.eu/wiki/Property:P207)
   - [area](https://linkedopendata.eu/wiki/Property:P141)
   - [located in time zone](https://linkedopendata.eu/wiki/Property:P70)
   - [part of](https://linkedopendata.eu/wiki/Property:P297)
   - [shares border with](https://linkedopendata.eu/wiki/Property:P80)
   - [highest point](https://linkedopendata.eu/wiki/Property:P178)
   - [water as percent of area](https://linkedopendata.eu/wiki/Property:P326)
   - [lowest point](https://linkedopendata.eu/wiki/Property:P196)
   - [coordinates of westernmost point](https://linkedopendata.eu/wiki/Property:P208)
   - [contains administrative territorial entity](https://linkedopendata.eu/wiki/Property:P104)
   - [coordinates of geographic center](https://linkedopendata.eu/wiki/Property:P329)
   - [NUTS code](https://linkedopendata.eu/wiki/Property:P192)
   - [GeoNames ID](https://linkedopendata.eu/wiki/Property:P186)
   - [OSM relation ID](https://linkedopendata.eu/wiki/Property:P47)


# Archiving Knowledge graphs

RDF triples can simply be archived as CSV, e.g. in what is known as N-Triples format:

![image source: https://medium.com/wallscope/understanding-linked-data-formats-rdf-xml-vs-turtle-vs-n-triples-eb931dbe9827](https://github.com/DILCISBoard/CITS-Geospatial/assets/590385/932347bf-dc7b-469a-afc0-e86e45508ac6)


However there are other formats and guidelines: 

## [Inspire Guidelines for the RDF encoding of spatial data](https://inspire-eu-rdf.github.io/inspire-rdf-guidelines/)

[RDF 1.1 Concepts and Abstract Syntax](https://inspire-eu-rdf.github.io/inspire-rdf-guidelines/#w3c_rdf11_concepts) defines a data model. It does not define a specific format to encode RDF data. A number of RDF formats exist, serving different purposes.

* Recommendation REC/OWL/encoding/turtle ... INSPIRE RDF data should be encoded in Turtle.
* Permission PMS/OWL/encoding/other ... INSPIRE RDF data may be encoded in other RDF formats, such as N-Triples and XML.

## Encoding formats

For example, exports of the EU Knowledge Graph can be accessed under https://data.linkedopendata.eu/ as turtle `.ttl` files. 

> **TTL** (pronounced ‘turtle’) stands for “Terse RDF [Triple](https://www.oxfordsemantic.tech/faqs/what-is-a-triple) Language” and is a file format used to express [RDF data](https://www.oxfordsemantic.tech/faqs/what-is-rdf)—a common alternative to **N-Triples**, **JSON-LD**, and **XML** in the RDF space. The format .ttl is a [W3C standard](https://www.oxfordsemantic.tech/faqs/what-is-w3c-what-are-the-w3c-standards-why-do-they-matter) that is described as a [“general-purpose language for representing information in the web”](https://www.w3.org/TR/turtle/). Representing RDF, .ttl files store facts as **triples**, and TriG is an extension of TTL that accepts **quads** (to utilise [named graphs](https://www.oxfordsemantic.tech/faqs/what-is-a-named-graph)). (source: https://www.oxfordsemantic.tech/faqs/what-is-a-ttl-file)

## Behavior

In addition to [SPARQL](https://en.wikipedia.org/wiki/SPARQL) (a W3C standard declarative query language for querying graph data) there is also [Cypher](https://en.wikipedia.org/wiki/Cypher_(query_language)) for Neo4j which was opened up through the [openCypher](https://opencypher.org/) project in October 2015.

Spatial support is available via GeoSPARQL and [Cypher spatial functions](https://neo4j.com/docs/cypher-manual/current/functions/spatial/), respectively.


## Challenges 

Challenges for archiving knowledge graphs include:

- Many thesauri are not stable enough for long-term archiving 
- Graph database exports, e.g., from Neo4J may contain more information than can be represented in RFD triples. However, the [Neosemantics](https://neo4j.com/labs/neosemantics/4.3/introduction/) plugin enables the use of RDF in Neo4j (import and export of RDF, [e.g. in turtle format](https://neo4j.com/labs/neosemantics/4.1/import/#common_params)).





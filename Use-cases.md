Some use cases in which SPARQLFederator may be of interest:


## Integration of relational databases

This use case happens when there's the need to query data distributed across several relational databases. For instance, say that each branch of a bank has one database instance, and you need to get the balance of all of them. All databases contain similar information, however it could follow different modellings.

FIGURE HERE

First you define the _Global Ontology_, which is how you want to view the consolidated information from all databases. Create a [[domain ontology|Ontologies]] with all concepts used. Then, for each one of the different database models, a mapping is established, mapping artifacts in the database to the classes defined in the Domain Ontology. The language of the mapping depends on the OBDA (Ontology Based Database Access) tool which will be used. [D2Rq](http://d2rq.org/) and [OntoP](http://ontop.inf.unibz.it/) are excellent OBDA software.

Once one OBDA instance is configured and running for each database, SPARQLFederator can be used. Create a [[federation ontology|Ontologies]], listing all your OBDA instances and linking them to the applicable classes and properties (check the [[SPARQLFederator Semantics]] page to see all axioms supported by SPARQLFederator).

## Inference on databases

Sometimes there's information that can be inferred from a database. The relational approach is to write a view. TBC

## Inference on a single endpoint

There are several SPARQL endpoints avaliable in the internet, however not all of them provides inference capabilities.
**SPARQLFederator - Expand SPARQL queries to perform inference on multiple endpoints and relational databases.**

SPARQLFederator is a tool that expands SPARQL queries to achieve reasoning over:

* data distributed on several endpoints;
* data on an endpoint withoug reasoning capabilities.

SPARQLFederator is released under the GNU/GPL v3 license.

[Try!](http://diogopatrao.com/)

[Get the code!](https://github.com/djogopatrao/SPARQLFederator)

## What does it do?

The possibility of combining open data from several sources is the great advantage of the semantic web. Since the publication of SPARQL 1.1 standard, several semantic web tools provided this funcionality. However, that has to be done manually by the user. Worse, if the user desires to perform inference on all data from several different sources, a complicated pipeline had to be set up.

SPARQL Federator approach to these problems is by expanding queries:

* It automatically federate one query, based on previously filled ontologies
* It expands OWL axioms into SPARQL, taking the source of information into consideration

SPARQL Federator may also be useful when a single endpoint doesn't provide inference.

## How it is done?

SPARQL Federator needs three things to get its job done:

* An OWL ontology telling where are the endpoints, and which properties and classes they have data about (the **federation ontology**)
* An OWL ontology containing axioms about the classes (the **domain ontology**)
* A SPARQL query
SPARQLFederator needs two OWL2 ontologies in order to perform query expansion, the domain ontology and the federation ontology. 

## Domain ontology

This ontology contains T-box knowledge about the domain of discourse, that is, the classes, properties and axioms that are relevant to your problem. See the page [[SPARQLFederator Semantics]] to see which types of inference SPARQLFederator can deal with.

## Federation ontology

This ontology describe the relevant endpoints and which classes and properties from the domain ontology they contain information about. It must follow the conventions below.

* do
* stuff
* here

As you see, you need to relate an instance of the System class to classes by the property systemImplementsClass - that makes this ontology undecidable. However, only SubClassOf semantics are needed by SPARQLFederator, so this poses no problem.

### Current status

SPARQLFederator currently expand conjunctive queries, that is, those returning a list of instances of one or more classes at the same time.  Below are the currently supported inference types, and the expanded bit of SPARQL based on the query `SELECT ?x { ?x a ClassA }`:

* ClassB SubClassOf ClassA => `SELECT ?x { ?x a ClassA. UNION ?x a ClassB. }`
* ( ClassB ObjectIntersectionOf ClassC ObjectIntersectionOf ... ) SubclassOf ClassA => `SELECT ?x { ?x a ClassA. UNION ?x a ClassB; a ?classC; ... }`

### Goal

The goal of SPARQLFederator is to support the OWL2-QL (efficient) and OWL2-EL (decidable) profiles of OWL2. Below we describe the semantics for other inference types to guide future implementation.

#### OWL2QL 
* ClassA EquivalentTo ClassB => `SELECT ?x { ?x a ClassA. UNION ?x a ClassB. }`
* ClassB EquivalentTo ClassA => `SELECT ?x { ?x a ClassA. UNION ?x a ClassB. }`
* ClassB DisjointClasses ClassA => ? `SELECT ?x { ?x a ClassA. UNION ?x a [ rdf:type owl:Class; owl:complementOf ClassB ]. }`
* ClassB ObjectComplementOf ClassA => ? `SELECT ?x { ?x a ClassA. UNION ?x a [ rdf:type owl:Class; owl:complementOf ClassB ]. }`
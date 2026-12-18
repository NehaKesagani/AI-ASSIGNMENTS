# Knowledge Graphs – Tourism Domain

## Overview
This project demonstrates the construction, querying, visualization, and validation of a Knowledge Graph using Python and Semantic Web technologies.

The knowledge graph represents tourism-related information about Hyderabad, India, including its geographical location, tourist attractions, and famous food.

## Objectives
- Construct an RDF Knowledge Graph using RDFLib.
- Define classes and relationships using OWL and RDFS.
- Represent tourism information as RDF triples.
- Retrieve information using SPARQL queries.
- Visualize the Knowledge Graph using NetworkX and Matplotlib.
- Validate the graph structure and RDF serialization.

## Technologies Used
- Python
- RDFLib
- NetworkX
- Matplotlib
- RDF, RDFS, OWL
- SPARQL
- Google Colab

## Knowledge Graph Structure

### Classes
The following classes are defined in the knowledge graph:

- City
- Country
- Attraction
- Food

### Properties

| Property | Domain | Range |
|---|---|---|
| locatedIn | City | Country |
| hasAttraction | City | Attraction |
| famousFor | City | Food |

### Entities
The graph contains the following entities:

- Hyderabad
- India
- Charminar
- GolcondaFort
- Biryani

### Relationships
The knowledge graph represents the following facts:

- Hyderabad is located in India.
- Hyderabad has Charminar as an attraction.
- Hyderabad has Golconda Fort as an attraction.
- Hyderabad is famous for Biryani.

## Implementation

### 1. RDF Knowledge Graph Construction
Creates an RDF graph, defines classes and properties, adds entities and relationships, and exports the graph in Turtle format.

### 2. SPARQL Querying
Retrieves tourist attractions associated with Hyderabad using a SPARQL query.

### 3. Graph Visualization
Uses NetworkX and Matplotlib to represent entities as nodes and relationships as directed edges.

### 4. Testing and Validation
The implementation includes test cases to verify:

- Location relationship correctness.
- SPARQL query results.
- Graph node and edge counts.
- RDF serialization and deserialization.

## Output
- RDF graph with tourism-related entities and relationships.
- SPARQL query results listing tourist attractions.
- Visual representation of the Knowledge Graph.
- Exported RDF file: `tourism.ttl`
- Validation messages confirming successful test cases.

## How to Run

### Google Colab
1. Open the Python notebook in Google Colab.
2. Run the cells sequentially.
3. Observe RDF triples, SPARQL results, and graph visualization.
4. Verify the test cases and generated `tourism.ttl` file.

### Local Python Environment
Install the required libraries:

```bash
pip install rdflib networkx matplotlib
```

Run the Python script:

```bash
python knowledge_graphs.py
```

## Conclusion
This project demonstrates how knowledge graphs can represent tourism-related information using semantic relationships. It showcases RDF graph construction, ontology definition, SPARQL-based information retrieval, graph visualization, and validation of semantic data.

---

**Domain:** Tourism  
**Project:** Knowledge Graphs  
**Language:** Python

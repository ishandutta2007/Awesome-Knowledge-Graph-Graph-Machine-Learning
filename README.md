# Awesome-Knowledge-Graph-Graph-Machine-Learning

# Awesome-Knowledge-Graph-Graph-Machine-Learning

Top Knowledge Graph Graph Machine Learning (Opensource) 🌟 Star if you like it! 🌟

A curated list of top knowledge graph databases, graph machine learning (Graph ML / GNN) libraries, GraphRAG frameworks, RDF/SPARQL triplestores, and distributed graph analytics engines—featuring commercial SaaS/Hosted platforms alongside their open-source equivalents.

---

## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source Equivalents & Tools](#open-source-equivalents--tools)
  - [Property Graph & Multi-Model Graph Databases](#property-graph--multi-model-graph-databases)
  - [Graph Machine Learning & Graph Neural Network (GNN) Libraries](#graph-machine-learning--graph-neural-network-gnn-libraries)
  - [GraphRAG, LLM Knowledge Extraction & Graph Toolkits](#graphrag-llm-knowledge-extraction--graph-toolkits)
  - [RDF Triplestores, Semantic Web & Ontology Databases](#rdf-triplestores-semantic-web--ontology-databases)
  - [Embedded Graph Engines & Distributed Graph Analytics](#embedded-graph-engines--distributed-graph-analytics)
- [Contributing](#contributing)

---

## SaaS/Hosted Platforms

Commercial, fully managed cloud graph databases, enterprise semantic knowledge platforms, and hosted graph analytics services.

* **[Neo4j Aura (AuraDB & AuraDS)](https://neo4j.com)** - Fully managed cloud graph database and graph data science service built on the native Neo4j property graph engine.
* **[Amazon Neptune](https://amazon.com)** - Managed cloud graph database service by AWS supporting both Property Graph (openCypher, Gremlin) and W3C RDF (SPARQL) models.
* **[TigerGraph Cloud](https://tigergraph.com)** - Enterprise cloud-native distributed graph database and analytics platform engineered for deep link analysis and real-time fraud detection.
* **[Memgraph Cloud](https://memgraph.com)** - Managed in-memory, Cypher-compatible streaming graph database built in C++ for real-time graph analytics.
* **[ArangoGraph Insights Platform (ArangoDB Oasis)](https://arangodb.com)** - Fully managed multi-model cloud database combining graph, document, and search engines with GraphML capabilities.
* **[Stardog Cloud](https://stardog.com)** - Commercial enterprise knowledge graph platform unifying disparate data silos with semantic reasoning and virtual graphs.
* **[Cambridge Semantics (Anzo)](https://cambridgesemantics.com)** - Enterprise semantic data fabric and knowledge graph platform powered by an in-memory MPP graph engine.
* **[Dgraph Cloud](https://dgraph.io)** - Managed horizontally scalable, distributed GraphQL and graph database service with native ACID transactions.
* **[Katana Graph (Intel / Commercial Graph Analytics)](https://intel.com)** - High-performance distributed graph processing and Graph AI platform engineered for massive-scale enterprise workloads.
* **[TypeDB Cloud (formerly Grakn)](https://typedb.com)** - Cloud-hosted polymorphic database featuring an expressive type-theoretic schema and automated symbolic reasoning engine.

---

## Open-Source Equivalents & Tools

Free and open-source software (FOSS) graph databases, Graph Neural Network (GNN) frameworks, GraphRAG pipelines, RDF triplestores, and embedded graph engines.

### Property Graph & Multi-Model Graph Databases

* **[Neo4j Community Edition](https://github.com)** - The world's leading open-source native graph database featuring the Cypher query language and ACID compliance.
* **[Memgraph (Open-Source Core)](https://github.com)** - High-performance, in-memory open-source graph database written in C++ supporting Cypher, Kafka/Redpanda streams, and MAGE graph algorithms.
* **[ArcadeDB](https://github.com)** - Fast, open-source multi-model database supporting Graph (Cypher, Gremlin), Document, Key/Value, Search, and Vector engines in one JVM process.
* **[NebulaGraph](https://github.com)** - Open-source distributed, linearly scalable graph database capable of hosting graphs with hundreds of billions of vertices and trillions of edges.
* **[Apache AGE (A Graph Extension)](https://github.com)** - PostgreSQL extension providing hybrid relational and property graph database functionality via openCypher queries.
* **[JanusGraph](https://github.com)** - Scalable open-source distributed graph database optimized for storing and querying massive graphs backed by Cassandra, ScyllaDB, or HBase.
* **[Dgraph (Open-Source Core)](https://github.com)** - Open-source, distributed, low-latency, high-throughput native GraphQL graph database written in Go.
* **[TypeDB (formerly Grakn Core)](https://github.com)** - Open-source strongly-typed database with a conceptual data model and built-in rule-based inference engine.

### Graph Machine Learning & Graph Neural Network (GNN) Libraries

* **[PyTorch Geometric (PyG)](https://github.com)** - The premier open-source Graph Neural Network library built upon PyTorch for deep learning on irregular structures and graphs.
* **[Deep Graph Library (DGL)](https://github.com)** - High-performance, scalable open-source Python package for deep learning on graphs supporting PyTorch, TensorFlow, and MXNet.
* **[PyKEEN (Python KnowLEdge EmbeddiNgs)](https://github.com)** - Comprehensive open-source Python library for training and evaluating knowledge graph embedding models (TransE, RotatE, ComplEx).
* **[GraphSAGE / StellarGraph / Karate Club](https://github.com)** - Open-source unsupervised machine learning extension library for NetworkX implementing node embeddings and community detection.
* **[OGB (Open Graph Benchmark)](https://github.com)** - Stanford's open-source collection of realistic, large-scale benchmark datasets and data loaders for graph machine learning.
* **[Jraph](https://github.com)** - Lightweight, functional open-source library for Graph Neural Networks written in JAX by Google DeepMind.

### GraphRAG, LLM Knowledge Extraction & Graph Toolkits

* **[Graphify (Graphify-Labs)](https://github.com)** - Open-source knowledge graph and graph machine learning toolkit designed for building structured graph representations and intelligent workflows.
* **[Microsoft GraphRAG](https://github.com)** - Modular open-source graph-based Retrieval-Augmented Generation (RAG) system extracting structured knowledge graphs from unstructured text using LLMs.
* **[LightRAG](https://github.com)** - Simple, fast open-source GraphRAG framework integrating dual-level knowledge graph retrieval with vector search.
* **[Cognee](https://github.com)** - Open-source AI memory and knowledge graph engine transforming documents into interconnected graph + vector stores for AI agents.
* **[Graphiti (Zep)](https://github.com)** - Open-source framework for building real-time, temporally-aware knowledge graphs tailored for dynamic AI agent memory.

### RDF Triplestores, Semantic Web & Ontology Databases

* **[Apache Jena & Fuseki](https://github.com)** - Comprehensive open-source Java framework and SPARQL server for building Semantic Web, RDF, and Linked Data applications.
* **[Eclipse RDF4J](https://github.com)** - Scalable open-source Java framework for parsing, storing, inferencing, and querying RDF knowledge graphs.
* **[Oxigraph](https://github.com)** - Fast, lightweight open-source SPARQL graph database and RDF toolkit written in Rust backed by RocksDB.
* **[Virtuoso Open-Source Edition](https://github.com)** - High-performance open-source hybrid database engine powering DBpedia and massive-scale RDF/SPARQL knowledge graphs.
* **[RDFLib](https://github.com)** - Pure-Python open-source library for working with RDF graphs, ontologies, OWL, and SPARQL queries.

### Embedded Graph Engines & Distributed Graph Analytics

* **[Kùzu](https://github.com)** - Embedded, ultra-fast open-source property graph database management system built for query speed and scalability (the "DuckDB of graph databases").
* **[FalkorDB](https://github.com)** - Low-latency, open-source property graph database utilizing sparse adjacency matrices and linear algebra for ultra-fast GraphRAG queries.
* **[NetworkX](https://github.com)** - The foundational open-source Python package for the creation, manipulation, and study of complex networks and graph algorithms.
* **[igraph](https://github.com)** - High-performance open-source network analysis library written in C with bindings for Python, R, and Mathematica.
* **[Graph-tool](https://skewed.de)** - Efficient open-source Python module for manipulation and statistical analysis of graphs with core data structures written in C++/OpenMP.
* **[Apache TinkerPop (Gremlin)](https://github.com)** - Open-source graph computing framework providing the Gremlin graph traversal language for both OLTP graph databases and OLAP processors.

---

## Contributing

Contributions are welcome! Feel free to open a Pull Request to add more open-source knowledge graph databases, Graph Neural Network libraries, GraphRAG frameworks, or RDF triplestores.

1. Fork the repository.
2. Add your project under the appropriate category with a concise description.
3. Submit a Pull Request.

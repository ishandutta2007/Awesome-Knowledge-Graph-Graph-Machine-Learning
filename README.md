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

### Sector Overview & Market Dynamics
The global graph database and graph analytics market is valued between $2.4B and $3.8B (projected to reach $10B–$20B by 2030 at a ~28% CAGR), propelled by knowledge graphs, GraphRAG, and enterprise generative AI. The sector is **moderately fragmented**: while cloud hyperscalers (e.g., AWS Neptune) and pure-play category pioneers (e.g., Neo4j) capture significant enterprise mindshare, intense specialization across real-time streaming, RDF reasoning, multi-model data fabrics, and embedded architectures maintains healthy competition without a single winner-take-all monopoly.

| Product | Company Size (Revenue / Valuation) | Pricing (Starting Tier) | Free Tier / Trial Limits | Description |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Neptune](https://amazon.com)** | **$638B** Rev (2024) / **~$2.6T** MCap (Amazon) | **$0.073/hour** ($0.053/hr `db.t4g.medium` + storage & I/O) or Serverless from **$0.025/NCU-hr** | **30-day Free Trial**: 750 hrs `db.t3.medium`/`db.t4g.medium`, 10M I/O requests, 1 GB storage, 1 GB backup storage | Managed cloud graph database service by AWS supporting both Property Graph (openCypher, Gremlin) and W3C RDF (SPARQL) models. |
| **[Katana Graph (Intel / Commercial Graph Analytics)](https://intel.com)** | **$53.1B** Rev (2024) / **~$87B** MCap (Intel) *(Startup raised $28.5M)* | **$0.50/node-hr** (Cloud marketplace compute starting rate) / Enterprise custom | **30-day Free Trial**: PoC developer evaluation sandbox on cloud marketplace | High-performance distributed graph processing and Graph AI platform engineered for massive-scale enterprise workloads (backed by Intel Capital). |
| **[Cambridge Semantics (Anzo)](https://cambridgesemantics.com)** | **$660M** Rev / **$10.6B** Acquisition Valuation (Altair / Siemens) | **$2,500/month** (Entry cloud marketplace bundle / Altair Units licensing) | **14-day Free Trial**: Guided technical PoC sandbox instance | Enterprise semantic data fabric and knowledge graph platform powered by an in-memory MPP graph engine (acquired by Altair / Siemens). |
| **[Neo4j Aura (AuraDB & AuraDS)](https://neo4j.com)** | **$200M+** ARR / **$2.0B** Valuation | **$0.09/GB-RAM/hour** (~$65/month for 1 GB instance on AuraDB Professional) | **Free Forever**: 1 database instance, up to 200,000 nodes & 400,000 relationships (pauses after 3 days of write inactivity) | Fully managed cloud graph database and graph data science service built on the native Neo4j property graph engine. |
| **[TigerGraph Cloud](https://tigergraph.com)** | **$10M–$50M** ARR / **$500M–$1B** Est. Valuation ($172M raised) | **$0.24/hour** (~$175/month for TG.4.8 instance) + $0.20/GB-month storage | **Free Forever**: 1 free tier cluster (Savanna Free), single workspace, manual snapshots (auto-pauses after 1 hr of inactivity, terminated if inactive 7 days) | Enterprise cloud-native distributed graph database and analytics platform engineered for deep link analysis and real-time fraud detection. |
| **[ArangoGraph Insights Platform (ArangoDB Oasis)](https://arangodb.com)** | **$10M–$15M** ARR / **~$100M** Est. Valuation ($66M raised) | **$0.21/hour** (~$150/month for minimal single-node cloud deployment) | **14-day Free Trial**: Full-featured managed cloud evaluation cluster (Self-hosted Community Edition is free up to 100 GB storage) | Fully managed multi-model cloud database combining graph, document, and search engines with GraphML capabilities. |
| **[Stardog Cloud](https://stardog.com)** | **$13M–$14M** ARR / **~$75M–$100M** Est. Valuation ($32.5M raised) | **$499/month** (Stardog Essentials / Team starting tier) | **Free Forever**: Renewable 1-year free license, shared hosting, up to 1,000,000 edges, up to 3 databases | Commercial enterprise knowledge graph platform unifying disparate data silos with semantic reasoning and virtual graphs. |
| **[Dgraph Cloud](https://dgraph.io)** | **$2M–$5M** ARR / **$23.5M** Total Raised (Acquired by Hypermode / Istari) | **$39.99/backend/month** (Shared Cloud tier; Dedicated starts at $199/month) | **Free Forever**: Shared compute backend, up to 1 MB data transfer/day (Self-hosted Apache 2.0 open-source edition is 100% free) | Managed horizontally scalable, distributed GraphQL and graph database service with native ACID transactions. |
| **[Memgraph Cloud](https://memgraph.com)** | **$2M–$5M** ARR / **$15M–$25M** Est. Valuation ($14M raised) | **$0.0672/hour** (~$58.88/month for 1 GB RAM / 2 vCPU instance on AWS) | **14-day Free Trial**: Full enterprise cloud instance up to 32 GB RAM, 8 vCPUs on AWS | Managed in-memory, Cypher-compatible streaming graph database built in C++ for real-time graph analytics. |
| **[TypeDB Cloud (formerly Grakn)](https://typedb.com)** | **$1M–$3M** ARR / **$10M–$15M** Est. Valuation ($14.6M raised) | **$0.07/hour** (~$50/month Launch tier with up to 1 TB storage) | **Free Forever**: Dedicated cloud database server with 2 vCPUs, 4 GB RAM, and up to 10 GB storage | Cloud-hosted polymorphic database featuring an expressive type-theoretic schema and automated symbolic reasoning engine. |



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

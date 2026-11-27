<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Knowledge-Graph-Graph-Machine-Learning/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Knowledge-Graph-Graph-Machine-Learning?style=for-the-badge&logo=apachespark&color=f59e0b" alt="Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Knowledge-Graph-Graph-Machine-Learning/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Knowledge-Graph-Graph-Machine-Learning?style=for-the-badge&color=10b981" alt="Forks" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Knowledge-Graph-Graph-Machine-Learning/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Knowledge-Graph-Graph-Machine-Learning?style=for-the-badge&color=ef4444" alt="Issues" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Knowledge-Graph-Graph-Machine-Learning/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge" alt="License" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

<br/><br/>

<a href="https://github.com/ishandutta2007/Awesome-Knowledge-Graph-Graph-Machine-Learning">
  <img src="assets/banner.svg" alt="Awesome Knowledge Graph &amp; Graph Machine Learning Banner" width="100%" />
</a>

# 🕸️ Awesome Knowledge Graph &amp; Graph Machine Learning 🧠

<p align="center">
  <strong>The definitive curated index of Knowledge Graphs, Graph Machine Learning (GNN), GraphRAG, RDF/SPARQL Triplestores, and Distributed Graph Analytics Engines.</strong>
</p>

<p align="center">
  🌟 <em>Star and bookmark this repository to stay up-to-date with bleeding-edge Graph AI and Graph Data Systems!</em> 🌟
</p>

</div>

---

## 📌 Executive Summary &amp; SEO Keywords

A comprehensive, production-grade guide comparing commercial **SaaS/Hosted graph databases** alongside top **Open-Source equivalents**, research frameworks, and toolkits across:
- **Knowledge Graphs &amp; Semantic Web:** Ontologies, RDF Triplestores, OWL reasoning, SPARQL endpoints.
- **Graph Machine Learning &amp; Deep Learning:** Graph Neural Networks (GNNs), Node &amp; Edge Embeddings, Link Prediction, Geometric Deep Learning.
- **GraphRAG &amp; AI Agent Memory:** Hybrid Graph + Vector retrieval, Knowledge-augmented LLM reasoning, temporal dynamic memory.
- **Graph Database Engines:** Property Graphs (Cypher, Gremlin, GQL), Multi-model DBMS, Distributed OLTP &amp; OLAP engines, Embedded Graph DBs.

---

## 📑 Table of Contents

- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
  - [📊 Sector Overview &amp; Market Dynamics](#-sector-overview--market-dynamics)
- [🔓 Open-Source Equivalents &amp; Tools](#-open-source-equivalents--tools)
  - [🗄️ Property Graph &amp; Multi-Model Graph Databases](#️-property-graph--multi-model-graph-databases)
  - [⚡ GraphRAG, AI Agent Memory &amp; LLM Knowledge Toolkits](#-graphrag-ai-agent-memory--llm-knowledge-toolkits)
  - [🧠 Graph Machine Learning &amp; Graph Neural Network (GNN) Libraries](#-graph-machine-learning--graph-neural-network-gnn-libraries)
  - [🚀 Embedded Graph Engines &amp; Distributed Graph Analytics](#-embedded-graph-engines--distributed-graph-analytics)
  - [📑 RDF Triplestores, Semantic Web &amp; Ontology Databases](#-rdf-triplestores-semantic-web--ontology-databases)
- [📈 Star History](#-star-history)
- [💖 Support &amp; Sponsoring](#-support--sponsoring)
- [🤝 Contributing](#-contributing)

---

## ☁️ SaaS/Hosted Platforms

### 📊 Sector Overview &amp; Market Dynamics
The global graph database and graph analytics market is valued between **$2.4B and $3.8B** (projected to reach **$10B–$20B by 2030** at an accelerated **~28% CAGR**), heavily propelled by enterprise knowledge graphs, GraphRAG pipelines, and generative AI reasoning. The sector is **moderately fragmented**: while cloud hyperscalers (e.g., AWS Neptune) and pure-play category pioneers (e.g., Neo4j) capture significant enterprise mindshare, intense specialization across real-time streaming, RDF reasoning, multi-model data fabrics, and embedded architectures maintains healthy competition without a single winner-take-all monopoly.

| 🏢 Product | 🌐 Company Size (Revenue / Valuation) | 💳 Pricing (Starting Tier) | 🎁 Free Tier / Trial Limits | 📝 Description |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Neptune](https://amazon.com)** | **$638B** Rev (2024) / **~$2.6T** MCap (Amazon) | **$0.073/hour** ($0.053/hr `db.t4g.medium` + storage &amp; I/O) or Serverless from **$0.025/NCU-hr** | **30-day Free Trial**: 750 hrs `db.t3.medium`/`db.t4g.medium`, 10M I/O requests, 1 GB storage, 1 GB backup storage | Managed cloud graph database service by AWS supporting both Property Graph (openCypher, Gremlin) and W3C RDF (SPARQL) models. |
| **[Katana Graph (Intel / Commercial Graph Analytics)](https://intel.com)** | **$53.1B** Rev (2024) / **~$87B** MCap (Intel) *(Startup raised $28.5M)* | **$0.50/node-hr** (Cloud marketplace compute starting rate) / Enterprise custom | **30-day Free Trial**: PoC developer evaluation sandbox on cloud marketplace | High-performance distributed graph processing and Graph AI platform engineered for massive-scale enterprise workloads (backed by Intel Capital). |
| **[Cambridge Semantics (Anzo)](https://cambridgesemantics.com)** | **$660M** Rev / **$10.6B** Acquisition Valuation (Altair / Siemens) | **$2,500/month** (Entry cloud marketplace bundle / Altair Units licensing) | **14-day Free Trial**: Guided technical PoC sandbox instance | Enterprise semantic data fabric and knowledge graph platform powered by an in-memory MPP graph engine (acquired by Altair / Siemens). |
| **[Neo4j Aura (AuraDB &amp; AuraDS)](https://neo4j.com)** | **$200M+** ARR / **$2.0B** Valuation | **$0.09/GB-RAM/hour** (~$65/month for 1 GB instance on AuraDB Professional) | **Free Forever**: 1 database instance, up to 200,000 nodes &amp; 400,000 relationships (pauses after 3 days of write inactivity) | Fully managed cloud graph database and graph data science service built on the native Neo4j property graph engine. |
| **[TigerGraph Cloud](https://tigergraph.com)** | **$10M–$50M** ARR / **$500M–$1B** Est. Valuation ($172M raised) | **$0.24/hour** (~$175/month for TG.4.8 instance) + $0.20/GB-month storage | **Free Forever**: 1 free tier cluster (Savanna Free), single workspace, manual snapshots (auto-pauses after 1 hr of inactivity, terminated if inactive 7 days) | Enterprise cloud-native distributed graph database and analytics platform engineered for deep link analysis and real-time fraud detection. |
| **[ArangoGraph Insights Platform (ArangoDB Oasis)](https://arangodb.com)** | **$10M–$15M** ARR / **~$100M** Est. Valuation ($66M raised) | **$0.21/hour** (~$150/month for minimal single-node cloud deployment) | **14-day Free Trial**: Full-featured managed cloud evaluation cluster (Self-hosted Community Edition is free up to 100 GB storage) | Fully managed multi-model cloud database combining graph, document, and search engines with GraphML capabilities. |
| **[Stardog Cloud](https://stardog.com)** | **$13M–$14M** ARR / **~$75M–$100M** Est. Valuation ($32.5M raised) | **$499/month** (Stardog Essentials / Team starting tier) | **Free Forever**: Renewable 1-year free license, shared hosting, up to 1,000,000 edges, up to 3 databases | Commercial enterprise knowledge graph platform unifying disparate data silos with semantic reasoning and virtual graphs. |
| **[Dgraph Cloud](https://dgraph.io)** | **$2M–$5M** ARR / **$23.5M** Total Raised (Acquired by Hypermode / Istari) | **$39.99/backend/month** (Shared Cloud tier; Dedicated starts at $199/month) | **Free Forever**: Shared compute backend, up to 1 MB data transfer/day (Self-hosted Apache 2.0 open-source edition is 100% free) | Managed horizontally scalable, distributed GraphQL and graph database service with native ACID transactions. |
| **[Memgraph Cloud](https://memgraph.com)** | **$2M–$5M** ARR / **$15M–$25M** Est. Valuation ($14M raised) | **$0.0672/hour** (~$58.88/month for 1 GB RAM / 2 vCPU instance on AWS) | **14-day Free Trial**: Full enterprise cloud instance up to 32 GB RAM, 8 vCPUs on AWS | Managed in-memory, Cypher-compatible streaming graph database built in C++ for real-time graph analytics. |
| **[TypeDB Cloud (formerly Grakn)](https://typedb.com)** | **$1M–$3M** ARR / **$10M–$15M** Est. Valuation ($14.6M raised) | **$0.07/hour** (~$50/month Launch tier with up to 1 TB storage) | **Free Forever**: Dedicated cloud database server with 2 vCPUs, 4 GB RAM, and up to 10 GB storage | Cloud-hosted polymorphic database featuring an expressive type-theoretic schema and automated symbolic reasoning engine. |

---

## 🔓 Open-Source Equivalents &amp; Tools

*All open-source tools below are ranked in descending order by GitHub stargazer count within each category.*

### 🗄️ Property Graph &amp; Multi-Model Graph Databases

* **[SurrealDB](https://github.com/surrealdb/surrealdb)** [![Stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers) - Next-generation multi-model cloud database for web, mobile, and backend apps supporting document, graph, relational, and real-time streaming architectures.
* **[Dgraph (Open-Source Core)](https://github.com/dgraph-io/dgraph)** [![Stars](https://img.shields.io/github/stars/dgraph-io/dgraph?style=social&color=white)](https://github.com/dgraph-io/dgraph/stargazers) - Distributed, horizontally scalable, high-throughput native GraphQL and property graph database written in Go with full ACID transactions.
* **[Neo4j Community Edition](https://github.com/neo4j/neo4j)** [![Stars](https://img.shields.io/github/stars/neo4j/neo4j?style=social&color=white)](https://github.com/neo4j/neo4j/stargazers) - The world's leading open-source native graph database featuring the declarative Cypher query language, transactional engine, and rich developer ecosystem.
* **[ArangoDB Community Edition](https://github.com/arangodb/arangodb)** [![Stars](https://img.shields.io/github/stars/arangodb/arangodb?style=social&color=white)](https://github.com/arangodb/arangodb/stargazers) - Native multi-model database combining property graphs, JSON documents, and search engines with a unified AQL query language.
* **[NebulaGraph](https://github.com/vesoft-inc/nebula)** [![Stars](https://img.shields.io/github/stars/vesoft-inc/nebula?style=social&color=white)](https://github.com/vesoft-inc/nebula/stargazers) - Distributed, linearly scalable open-source graph database capable of hosting graphs with hundreds of billions of vertices and trillions of edges.
* **[JanusGraph](https://github.com/JanusGraph/janusgraph)** [![Stars](https://img.shields.io/github/stars/JanusGraph/janusgraph?style=social&color=white)](https://github.com/JanusGraph/janusgraph/stargazers) - Scalable distributed graph database optimized for massive graph analytics, backed by Apache Cassandra, ScyllaDB, Google Cloud Bigtable, or Apache HBase.
* **[Apache AGE (A Graph Extension)](https://github.com/apache/age)** [![Stars](https://img.shields.io/github/stars/apache/age?style=social&color=white)](https://github.com/apache/age/stargazers) - PostgreSQL extension providing hybrid relational and property graph database capabilities with openCypher queries over existing SQL schemas.
* **[Memgraph (Open-Source Core)](https://github.com/memgraph/memgraph)** [![Stars](https://img.shields.io/github/stars/memgraph/memgraph?style=social&color=white)](https://github.com/memgraph/memgraph/stargazers) - High-performance, in-memory graph database built in C++ supporting Cypher queries, Kafka/Redpanda streaming ingestion, and MAGE graph algorithms.
* **[TypeDB (formerly Grakn Core)](https://github.com/typedb/typedb)** [![Stars](https://img.shields.io/github/stars/typedb/typedb?style=social&color=white)](https://github.com/typedb/typedb/stargazers) - Strongly-typed database featuring a polymorphic conceptual data model, automated deductive reasoning, and TypeQL queries.
* **[ArcadeDB](https://github.com/ArcadeData/arcadedb)** [![Stars](https://img.shields.io/github/stars/ArcadeData/arcadedb?style=social&color=white)](https://github.com/ArcadeData/arcadedb/stargazers) - Multi-model DBMS supporting Graph (Cypher, Gremlin), Document, Key/Value, Full-Text Search, and Vector Embeddings in a single lightweight JVM engine.

### ⚡ GraphRAG, AI Agent Memory &amp; LLM Knowledge Toolkits

* **[LlamaIndex (Knowledge Graph Index &amp; GraphRAG)](https://github.com/run-llama/llama_index)** [![Stars](https://img.shields.io/github/stars/run-llama/llama_index?style=social&color=white)](https://github.com/run-llama/llama_index/stargazers) - Leading data framework for LLM applications with built-in Knowledge Graph indexes, property graph querying, and hybrid graph-vector retrieval pipelines.
* **[LightRAG](https://github.com/HKUDS/LightRAG)** [![Stars](https://img.shields.io/github/stars/HKUDS/LightRAG?style=social&color=white)](https://github.com/HKUDS/LightRAG/stargazers) - Fast, dual-level retrieval-augmented generation framework integrating low-level specific and high-level abstract knowledge graph search with vector stores.
* **[Microsoft GraphRAG](https://github.com/microsoft/graphrag)** [![Stars](https://img.shields.io/github/stars/microsoft/graphrag?style=social&color=white)](https://github.com/microsoft/graphrag/stargazers) - Modular graph-based Retrieval-Augmented Generation system using LLMs to extract hierarchical semantic knowledge graphs from unstructured text datasets.
* **[Cognee](https://github.com/topoteretes/cognee)** [![Stars](https://img.shields.io/github/stars/topoteretes/cognee?style=social&color=white)](https://github.com/topoteretes/cognee/stargazers) - Open-source AI memory and knowledge graph platform giving AI agents persistent, long-term memory via graph extraction and vector-graph hybrid retrieval.
* **[Graphiti (Zep)](https://github.com/getzep/graphiti)** [![Stars](https://img.shields.io/github/stars/getzep/graphiti?style=social&color=white)](https://github.com/getzep/graphiti/stargazers) - Framework for building real-time, temporally-aware knowledge graphs specifically engineered for autonomous AI agent dynamic episodic memory.
* **[R2R (SciPhi)](https://github.com/SciPhi-AI/R2R)** [![Stars](https://img.shields.io/github/stars/SciPhi-AI/R2R?style=social&color=white)](https://github.com/SciPhi-AI/R2R/stargazers) - Production-ready AI retrieval system supporting automatic knowledge graph extraction, hybrid search, and agentic RAG workflows via RESTful APIs.

### 🧠 Graph Machine Learning &amp; Graph Neural Network (GNN) Libraries

* **[PyTorch Geometric (PyG)](https://github.com/pyg-team/pytorch_geometric)** [![Stars](https://img.shields.io/github/stars/pyg-team/pytorch_geometric?style=social&color=white)](https://github.com/pyg-team/pytorch_geometric/stargazers) - Premier deep learning library for PyTorch built for irregular data structures, geometric deep learning, and scalable Graph Neural Networks.
* **[Deep Graph Library (DGL)](https://github.com/dmlc/dgl)** [![Stars](https://img.shields.io/github/stars/dmlc/dgl?style=social&color=white)](https://github.com/dmlc/dgl/stargazers) - High-performance, framework-agnostic Python package for deep learning on graphs supporting PyTorch, Apache MXNet, and TensorFlow.
* **[PyTorch-BigGraph (PBG)](https://github.com/facebookresearch/PyTorch-BigGraph)** [![Stars](https://img.shields.io/github/stars/facebookresearch/PyTorch-BigGraph?style=social&color=white)](https://github.com/facebookresearch/PyTorch-BigGraph/stargazers) - Distributed system developed by Meta AI for learning graph embeddings for arbitrary large-scale graphs with billions of nodes and edges.
* **[StellarGraph](https://github.com/stellargraph/stellargraph)** [![Stars](https://img.shields.io/github/stars/stellargraph/stellargraph?style=social&color=white)](https://github.com/stellargraph/stellargraph/stargazers) - Python library for machine learning on graphs and network-structured data, integrating GraphSAGE, HinSAGE, and GCN algorithms.
* **[Euler (Alibaba)](https://github.com/alibaba/euler)** [![Stars](https://img.shields.io/github/stars/alibaba/euler?style=social&color=white)](https://github.com/alibaba/euler/stargazers) - Distributed graph deep learning framework supporting large-scale graph partitioning, distributed sampling, and hybrid training.
* **[Karate Club](https://github.com/benedekrozemberczki/karateclub)** [![Stars](https://img.shields.io/github/stars/benedekrozemberczki/karateclub?style=social&color=white)](https://github.com/benedekrozemberczki/karateclub/stargazers) - Unsupervised machine learning extension library for NetworkX delivering node embedding, whole graph embedding, and community detection models.
* **[OGB (Open Graph Benchmark)](https://github.com/snap-stanford/ogb)** [![Stars](https://img.shields.io/github/stars/snap-stanford/ogb?style=social&color=white)](https://github.com/snap-stanford/ogb/stargazers) - Stanford's curated collection of realistic, diverse, and large-scale benchmark datasets, data loaders, and evaluators for Graph ML research.
* **[PyKEEN (Python KnowLEdge EmbeddiNgs)](https://github.com/pykeen/pykeen)** [![Stars](https://img.shields.io/github/stars/pykeen/pykeen?style=social&color=white)](https://github.com/pykeen/pykeen/stargazers) - Python framework for training and evaluating Knowledge Graph Embeddings (TransE, RotatE, ComplEx, TuckER, ConvE) with multimodal support.
* **[Jraph](https://github.com/google-deepmind/jraph)** [![Stars](https://img.shields.io/github/stars/google-deepmind/jraph?style=social&color=white)](https://github.com/google-deepmind/jraph/stargazers) - Lightweight, purely functional Graph Neural Network library written in JAX and developed by Google DeepMind.
* **[Graph-Learn (Alibaba)](https://github.com/alibaba/graph-learn)** [![Stars](https://img.shields.io/github/stars/alibaba/graph-learn?style=social&color=white)](https://github.com/alibaba/graph-learn/stargazers) - Industrial-scale graph neural network training and inference engine designed for billion-scale node graphs.

### 🚀 Embedded Graph Engines &amp; Distributed Graph Analytics

* **[NetworkX](https://github.com/networkx/networkx)** [![Stars](https://img.shields.io/github/stars/networkx/networkx?style=social&color=white)](https://github.com/networkx/networkx/stargazers) - Standard scientific Python library for studying complex networks, graph structures, generators, shortest-path algorithms, and network dynamics.
* **[FalkorDB](https://github.com/FalkorDB/FalkorDB)** [![Stars](https://img.shields.io/github/stars/FalkorDB/FalkorDB?style=social&color=white)](https://github.com/FalkorDB/FalkorDB/stargazers) - Low-latency property graph database implementing GraphBLAS sparse linear algebra matrices under the hood for ultra-fast GraphRAG queries.
* **[Kùzu](https://github.com/kuzudb/kuzu)** [![Stars](https://img.shields.io/github/stars/kuzudb/kuzu?style=social&color=white)](https://github.com/kuzudb/kuzu/stargazers) - Embedded, columnar property graph database built in C++ for blazingly fast Cypher queries and vector search (the "DuckDB of Graph Databases").
* **[SNAP (Stanford Network Analysis Platform)](https://github.com/snap-stanford/snap)** [![Stars](https://img.shields.io/github/stars/snap-stanford/snap?style=social&color=white)](https://github.com/snap-stanford/snap/stargazers) - High-performance general-purpose network analysis and graph mining library written in C++ handling graphs with hundreds of millions of nodes.
* **[Apache TinkerPop (Gremlin)](https://github.com/apache/tinkerpop)** [![Stars](https://img.shields.io/github/stars/apache/tinkerpop?style=social&color=white)](https://github.com/apache/tinkerpop/stargazers) - The foundational graph computing framework defining the standard Gremlin graph traversal language across OLTP databases and OLAP analytic engines.
* **[igraph](https://github.com/igraph/igraph)** [![Stars](https://img.shields.io/github/stars/igraph/igraph?style=social&color=white)](https://github.com/igraph/igraph/stargazers) - High-performance C core library for graph analysis, complex network topology modeling, and community detection with Python and R bindings.
* **[python-igraph](https://github.com/igraph/python-igraph)** [![Stars](https://img.shields.io/github/stars/igraph/python-igraph?style=social&color=white)](https://github.com/igraph/python-igraph/stargazers) - Fast, memory-efficient Python bindings for igraph network analysis and high-quality graph plotting routines.

### 📑 RDF Triplestores, Semantic Web &amp; Ontology Databases

* **[RDFLib](https://github.com/RDFLib/rdflib)** [![Stars](https://img.shields.io/github/stars/RDFLib/rdflib?style=social&color=white)](https://github.com/RDFLib/rdflib/stargazers) - Foundational Python package for working with RDF triples, semantic schemas, ontology parsing (Turtle, JSON-LD, XML), and SPARQL 1.1 querying.
* **[Oxigraph](https://github.com/oxigraph/oxigraph)** [![Stars](https://img.shields.io/github/stars/oxigraph/oxigraph?style=social&color=white)](https://github.com/oxigraph/oxigraph/stargazers) - Fast, lightweight SPARQL graph database and RDF toolkit written in Rust backed by RocksDB for high-throughput semantic querying.
* **[Apache Jena &amp; Fuseki](https://github.com/apache/jena)** [![Stars](https://img.shields.io/github/stars/apache/jena?style=social&color=white)](https://github.com/apache/jena/stargazers) - Comprehensive Java framework providing TDB storage, rule-based inference engines, and Fuseki SPARQL 1.1 HTTP server endpoints.
* **[OpenLink Virtuoso (Open-Source Edition)](https://github.com/openlink/virtuoso-opensource)** [![Stars](https://img.shields.io/github/stars/openlink/virtuoso-opensource?style=social&color=white)](https://github.com/openlink/virtuoso-opensource/stargazers) - High-performance hybrid enterprise DBMS powering DBpedia and massive-scale RDF/SPARQL knowledge graphs with relational and XML capabilities.
* **[Eclipse RDF4J](https://github.com/eclipse-rdf4j/rdf4j)** [![Stars](https://img.shields.io/github/stars/eclipse-rdf4j/rdf4j?style=social&color=white)](https://github.com/eclipse-rdf4j/rdf4j/stargazers) - Enterprise-grade, modular Java framework for parsing, managing, storing, inferencing, and querying RDF knowledge graphs.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Knowledge-Graph-Graph-Machine-Learning&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Knowledge-Graph-Graph-Machine-Learning&type=date&legend=top-left)

---

## 💖 Support &amp; Sponsoring

If you find this repository helpful for your research, projects, or enterprise architectures, please consider supporting the project! 🌟

- ⭐ **Star this repository** to help others discover it on GitHub.
- 🍴 **Fork and share** with colleagues in the AI, Graph, and Data Science communities.
- ☕ **Buy me a coffee &amp; Sponsor the project**: Support continuous open-source maintenance via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007).

Your support keeps this knowledge base updated with the latest advancements in Graph Machine Learning, GraphRAG, and Knowledge Representation! 🙌

---

## 🤝 Contributing

Contributions are warmly welcomed! Help keep this repository the most accurate, comprehensive, and up-to-date resource for the graph computing community.

1. 🍴 **Fork the repository**.
2. 🌿 **Create a new branch** (`git checkout -b feature/add-new-graph-tool`).
3. 📝 **Add your project** under the appropriate category with a concise description, official GitHub link, and Stars_Badge.
4. 📬 **Submit a Pull Request** with a brief summary of the project and why it belongs here.

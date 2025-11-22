# Comprehensive Build Prompt: Knowledge Graph vs Traditional RAG Project

## Project Overview
Build a complete Knowledge Graph-based RAG (Retrieval-Augmented Generation) system that compares Traditional Vector-based RAG with Knowledge Graph RAG. The project demonstrates how KG systems capture entity relationships that traditional RAG misses.

---

## Complete Architecture & Technology Stack

### Frontend & CLI
- **Rich Console Library**: For beautiful terminal UI with colors, panels, and tables
- **Interactive Menu System**: Python CLI with user prompts and choices

### Backend Components

#### 1. Traditional RAG Pipeline
- **Framework**: LangChain with OpenAI integration
- **Vector Store**: FAISS (CPU) for similarity search
- **Embeddings**: OpenAI text-embedding-3-small
- **LLM**: OpenAI GPT-4o-mini or GPT-4-turbo
- **Text Splitting**: RecursiveCharacterTextSplitter with configurable chunk size and overlap
- **Retrieval**: Top-k similarity search with configurable k parameter

#### 2. Knowledge Graph RAG Pipeline
- **Graph Database**: Neo4j 5.18+ with Docker container
- **KG Framework**: Graphiti v0.3.6+ for automatic entity/relationship extraction
- **Entity Extraction**: Automatic LLM-based extraction
- **Relationships**: Automatically inferred and stored
- **Storage**: Neo4j graph database with nodes (Entity, Episode, Fact) and edges
- **Traversal**: Multi-hop reasoning via graph queries

#### 3. Comparison Module
- **Side-by-side Comparison**: Query both systems on same questions
- **Metrics Collection**: Performance and quality metrics
- **Visualization**: PyVis for interactive graph visualization
- **Charts**: Matplotlib for performance comparison plots

#### 4. Sample Data
- **Format**: Plain text documentation (api_documentation.txt)
- **Content**: Technical documentation with services, workflows, and relationships

---

## Project Structure (Complete)

```
KnowledgeGraph-RAG/
│
├── 📄 Configuration Files
│   ├── .env                          # Your secrets (not in git)
│   ├── .env.example                  # Template for .env
│   ├── .gitignore                    # Git ignore rules
│   ├── docker-compose.yml            # Neo4j container setup
│   ├── requirements.txt              # All Python dependencies
│   └── setup.py                      # Python package setup (if needed)
│
├── 📚 Documentation
│   ├── README.md                     # Main documentation
│   ├── QUICKSTART.md                 # 5-minute quick start
│   ├── PROJECT_SUMMARY.md            # Project overview
│   ├── PROJECT_STRUCTURE.txt         # Detailed structure
│   ├── PRESENTATION_GUIDE.md         # How to present demo
│   ├── TROUBLESHOOTING.md            # Common issues & fixes
│   └── BUILD_PROMPT.md              # This file
│
├── 🛠️ Setup Scripts
│   ├── setup.sh                      # Bash setup for macOS/Linux
│   └── setup.bat                     # PowerShell setup for Windows
│
├── 📊 Sample Data
│   └── sample_data/
│       ├── __init__.py               # Package marker
│       └── api_documentation.txt     # CloudStore API documentation (2400+ lines)
│
├── 🔵 Traditional RAG Module
│   └── traditional_rag/
│       ├── __init__.py               # Exports: TraditionalRAG
│       ├── rag_pipeline.py           # Core RAG system class
│       └── query.py                  # Query interface function
│
├── 🔴 Knowledge Graph Module
│   └── knowledge_graph/
│       ├── __init__.py               # Exports: KnowledgeGraphRAG
│       ├── kg_pipeline.py            # Core KG system class
│       └── query.py                  # Query interface function
│
├── 📈 Comparison & Visualization Module
│   └── comparison/
│       ├── __init__.py               # Exports: compare_systems, run_comparison_suite, etc.
│       ├── compare.py                # Comparison logic and display
│       └── visualize.py              # Graph visualization and charts
│
├── 🎯 Main Demo Application
│   └── demo.py                       # Interactive CLI demo with menu system
│
├── 📁 Runtime Directories (auto-created)
│   ├── llm_cache/                    # LLM response caching
│   ├── venv/                         # Python virtual environment
│   └── __pycache__/                  # Python bytecode cache
│
└── 📁 Git Repository
    └── .git/                         # Version control
```

---

## Detailed Module Specifications

### 1. Traditional RAG Pipeline (`traditional_rag/rag_pipeline.py`)

**Class: TraditionalRAG**

**Constructor Parameters:**
- `openai_api_key` (str): OpenAI API key
- `model_name` (str): Default "gpt-4o-mini" or "gpt-4-turbo-preview"
- `embedding_model` (str): Default "text-embedding-3-small"
- `chunk_size` (int): Default 1000 characters
- `chunk_overlap` (int): Default 200 characters

**Key Methods:**

1. `load_documents(file_path: str) -> List[Document]`
   - Load text file and chunk it
   - Create LangChain Document objects with metadata
   - Return list of document chunks

2. `build_index(documents: List[Document]) -> None`
   - Create FAISS vector index from documents
   - Initialize embeddings
   - Create QA chain with custom prompt template

3. `query(question: str) -> Dict[str, Any]`
   - Execute question against RAG system
   - Return answer, source documents, and metrics
   - Metrics: query_time, num_source_chunks, answer_tokens, retrieval_method

4. `similarity_search(query: str, k: int = 4) -> List[Document]`
   - Perform similarity search without generation
   - Return top-k similar documents

5. `save_index(path: str)` and `load_index(path: str)`
   - Persist FAISS index to disk
   - Load previously saved index

**Prompt Template:**
```
You are a helpful AI assistant answering questions about the CloudStore API documentation.

Use the following pieces of context to answer the question at the end. If you don't know the answer based on the context, say so - don't make up information.

Context:
{context}

Question: {question}

Answer:
```

---

### 2. Knowledge Graph RAG Pipeline (`knowledge_graph/kg_pipeline.py`)

**Class: KnowledgeGraphRAG**

**Constructor Parameters:**
- `neo4j_uri` (str): Neo4j connection URI (default: "bolt://localhost:7687")
- `neo4j_user` (str): Neo4j username (default: "neo4j")
- `neo4j_password` (str): Neo4j password
- `openai_api_key` (str): OpenAI API key
- `model_name` (str): Default "gpt-4o-mini" or "gpt-4-turbo-preview"

**Key Methods:**

1. `clear_graph() -> None`
   - Remove all nodes and relationships
   - Reset graph to empty state

2. `async add_documents_to_graph(documents: List[str], source: str = "api_documentation")`
   - Add document chunks as episodes to Graphiti
   - Automatically extract entities and relationships
   - Create graph structure
   - Runs in async to avoid blocking

3. `async query(question: str, max_facts: int = 10) -> Dict[str, Any]`
   - Search knowledge graph for relevant facts
   - Extract entities and relationships from results
   - Generate answer using LLM with facts as context
   - Return metrics: query_time, retrieval_time, generation_time, num_facts, num_entities, num_relationships, answer_tokens

4. `get_entity_relationships(entity_name: str) -> List[Dict[str, Any]]`
   - Query graph for relationships of specific entity
   - Return inbound and outbound relationships

5. `get_graph_statistics() -> Dict[str, int]`
   - Count total nodes, relationships, entities, episodes
   - Return statistics dictionary

6. `close()`
   - Close Neo4j driver connection

**Graph Schema:**
- **Nodes**: Entity, Episode, Fact
- **Relationships**: Auto-generated from content (e.g., "depends_on", "interacts_with", "uses")

---

### 3. Traditional RAG Query Interface (`traditional_rag/query.py`)

**Function: query_rag(rag_system, question, verbose=True) -> Dict[str, Any]**

- Query RAG system and format results
- Display answer and source documents
- Show metrics with 2 decimal precision
- Return structured result dictionary

---

### 4. Knowledge Graph Query Interface (`knowledge_graph/query.py`)

**Function: async query_kg(kg_system, question, verbose=True) -> Dict[str, Any]**

- Async function to query KG system
- Display answer and extracted facts
- Show entities and relationships
- Display detailed metrics
- Return structured result dictionary

---

### 5. Comparison Module (`comparison/compare.py`)

**Key Functions:**

1. `async compare_systems(rag_system, kg_system, question, verbose=True) -> Dict[str, Any]`
   - Query both systems on same question
   - Calculate comparison metrics (speedup, source counts, etc.)
   - Display side-by-side comparison using Rich library
   - Return comparison dictionary

2. `display_comparison(comparison: Dict[str, Any])`
   - Rich formatted comparison display
   - Panels for each answer
   - Table with metrics
   - Key insights list

3. `async run_comparison_suite(rag_system, kg_system, questions: List[str]) -> List[Dict]`
   - Run multiple questions through both systems
   - Collect all results
   - Return list of comparison results

4. `plot_comparison_metrics(results: List[Dict], output_file: str)`
   - Generate matplotlib charts comparing systems
   - Show query times, sources, entities, relationships
   - Save as PNG file

---

### 6. Visualization Module (`comparison/visualize.py`)

**Functions:**

1. `visualize_graph(neo4j_uri, neo4j_user, neo4j_password, output_file="knowledge_graph.html", max_nodes=100)`
   - Create PyVis interactive visualization
   - Query Neo4j for nodes and relationships
   - Color code by node type (Entity=red, Episode=green, Fact=orange)
   - Apply physics simulation (Barnes-Hut)
   - Save interactive HTML file

2. Node Color Coding:
   - Entity nodes: Red (#fb7e81)
   - Episode nodes: Green (#7be141)
   - Fact nodes: Orange (#ffa500)
   - Default: Blue (#97c2fc)

---

### 7. Main Demo Application (`demo.py`)

**Global Variables:**
```python
DEMO_QUESTIONS = [
    "How does the AuthenticationService relate to the UserManager?",
    "What services depend on the PermissionManager?",
    "Explain the file upload workflow and all the services involved.",
    "How are share links related to notifications?",
    "What is the relationship between QuotaManager and StorageManager?",
    "Which services interact with the FileManager?",
    "How does the search functionality work with permissions?"
]
```

**Key Functions:**

1. `setup_environment() -> bool`
   - Load .env file using python-dotenv
   - Validate required environment variables
   - Print error messages if any missing
   - Return True if valid, False otherwise

2. `async initialize_systems() -> Tuple[TraditionalRAG, KnowledgeGraphRAG]`
   - Create both RAG and KG system instances
   - Load documents
   - Build Traditional RAG index
   - Build Knowledge Graph (or use existing)
   - Show graph statistics
   - Return initialized system tuple

3. `async run_single_comparison(rag_system, kg_system)`
   - Display suggested demo questions
   - Accept user input (number or custom question)
   - Execute comparison on selected question

4. `async run_full_comparison_suite(rag_system, kg_system)`
   - Run all DEMO_QUESTIONS through both systems
   - Generate comparison metrics plot
   - Show progress to user

5. `visualize_knowledge_graph(kg_system)`
   - Call visualize_graph()
   - Open output HTML in browser (optional)

6. `async interactive_mode(rag_system, kg_system)`
   - Loop: Accept user questions
   - Query both systems
   - Display comparison
   - Exit on "exit" command

7. `async main()`
   - Main menu loop with Rich console
   - Menu options:
     1. Single question comparison
     2. Full comparison suite
     3. Visualize knowledge graph
     4. Interactive mode
     5. View graph statistics
     6. Exit

---

## Environment Variables (`.env`)

```env
# OpenAI Configuration
OPENAI_API_KEY=sk-your-key-here
OPENAI_MODEL=gpt-4o-mini
OPENAI_EMBEDDING_MODEL=text-embedding-3-small

# Neo4j Configuration
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=your-secure-password-here
```

---

## Dependencies (`requirements.txt`)

**Core Dependencies:**
- langchain==0.3.13
- langchain-openai==0.2.14
- langchain-community==0.3.13
- langchain-core==0.3.29
- langchain-text-splitters==0.3.5
- openai==1.58.1

**Knowledge Graph:**
- graphiti-core==0.3.6
- neo4j==5.27.0

**Vector Store:**
- faiss-cpu==1.9.0.post1
- tiktoken==0.8.0

**Visualization:**
- matplotlib==3.10.0
- pyvis==0.3.2
- networkx==3.4.2

**Utilities:**
- python-dotenv==1.0.1
- numpy==1.26.4
- pandas==2.2.3
- tqdm==4.67.1
- rich==13.9.4
- pydantic==2.10.5
- pydantic-settings==2.7.1

---

## Docker Setup (`docker-compose.yml`)

**Neo4j Service:**
- Image: neo4j:5.18.0
- Container name: neo4j-kg-demo
- Ports: 7474 (HTTP), 7687 (Bolt)
- Auth: neo4j/password (configurable)
- Plugins: APOC enabled
- Volumes: Persistent data and logs

---

## Data Flow

### Traditional RAG Flow:
```
Document → Load → Chunk → Embed → FAISS Index → Query → Top-k Similar Chunks → LLM → Answer
```

### Knowledge Graph Flow:
```
Document → Load → Chunk → Graphiti → Extract Entities & Relationships → Neo4j Graph → Query → Search Graph → LLM → Answer
```

### Comparison Flow:
```
Question → RAG Query → Results ─┐
                                 ├─→ Compare Metrics → Display Results → Visualize
Question → KG Query → Results ──┘
```

---

## Key Implementation Details

### 1. Async/Await Usage
- KG operations use async/await (add_documents_to_graph, query, etc.)
- Demo main function uses asyncio.run()
- Comparison functions are async

### 2. Error Handling
- Try-catch around Neo4j connections
- Environment variable validation
- File existence checks
- Graceful error messages to user

### 3. Caching
- FAISS index can be saved/loaded
- Neo4j persists data automatically
- LLM responses may be cached

### 4. Performance Metrics
- Query time: Total elapsed time
- Retrieval time: Time to fetch data
- Generation time: Time for LLM to produce answer
- Source/fact counts
- Entity and relationship counts

### 5. Rich Console Features Used
- Panels for formatted output
- Tables for metric comparison
- Colors for different information types
- Progress indicators

---

## Sample Data (`sample_data/api_documentation.txt`)

**Content Type:** Technical API documentation

**Typical Sections:**
- Service descriptions and roles
- API endpoints and parameters
- Workflow descriptions
- Entity relationships
- Dependency information

**Format:** Plain text with sections and subsections

---

## File I/O Operations

1. **Document Loading:** `sample_data/api_documentation.txt`
2. **Vector Index:** Can be saved to `faiss_index/` (optional)
3. **Visualizations:** 
   - `knowledge_graph.html` (interactive graph)
   - `comparison_metrics.png` (performance charts)
4. **Configuration:** `.env` file

---

## Setup & Installation Steps

### Prerequisites:
- Python 3.9+
- Docker & Docker Compose
- OpenAI API key
- 8GB RAM minimum

### Installation:
1. Clone repository
2. Create `.env` from `.env.example`
3. Run `setup.sh` (macOS/Linux) or `setup.bat` (Windows)
4. Or manually:
   - Create venv: `python -m venv venv`
   - Activate venv
   - Install dependencies: `pip install -r requirements.txt`
   - Start Docker: `docker-compose up -d`
   - Run demo: `python demo.py`

---

## Execution Flow

1. **Initialize:** Load environment, validate config
2. **Build Traditional RAG:** Load docs, chunk, embed, index
3. **Build Knowledge Graph:** Load docs, extract entities, build graph
4. **Interactive Menu:** Display options and handle user input
5. **Query:** Execute queries through both systems
6. **Compare:** Display results side-by-side with metrics
7. **Visualize:** Generate interactive graph visualization and charts
8. **Cleanup:** Close connections on exit

---

## Testing & Validation

**Unit Tests Should Cover:**
- Document loading and chunking
- Vector index creation
- Graph creation and queries
- Comparison functionality
- Metrics calculation

**Integration Tests:**
- Full demo flow
- Multiple questions
- Graph persistence
- Visualization generation

---

## Scalability & Future Enhancements

**Current Limitations:**
- Single local Neo4j instance
- Single LLM provider (OpenAI)
- FAISS in-memory vector store

**Potential Enhancements:**
1. Support multiple LLM providers (Claude, Ollama, etc.)
2. Replace FAISS with Pinecone, Weaviate, or Milvus
3. Distributed Neo4j deployment
4. Fine-tuned entity extraction prompts
5. Custom entity/relationship schemas
6. Advanced graph algorithms
7. Caching layer (Redis)
8. REST API wrapper
9. Web UI dashboard
10. Batch processing

---

## Summary of Implementation Requirements

### Must Have (MVP):
- ✅ TraditionalRAG class with FAISS
- ✅ KnowledgeGraphRAG class with Neo4j
- ✅ Query interfaces for both
- ✅ Comparison functionality
- ✅ Interactive demo CLI
- ✅ Environment configuration
- ✅ Docker Neo4j setup
- ✅ Sample data

### Should Have (Enhancement):
- ✅ Graph visualization
- ✅ Performance metrics
- ✅ Multiple demo questions
- ✅ Rich console UI
- ✅ Error handling
- ✅ Detailed documentation

### Nice to Have (Future):
- API endpoints
- Web dashboard
- Multiple data sources
- Custom entity schemas
- Advanced analytics

---

## Notes

- All timestamps should be in UTC
- Async operations required for KG (due to Graphiti API)
- Rich library provides polished terminal experience
- Neo4j must be running via Docker
- OpenAI API calls will incur costs
- Graph visualization saves as interactive HTML
- Comparison charts save as static PNG

---

This comprehensive prompt provides all necessary details for building the complete Knowledge Graph vs Traditional RAG project from scratch.

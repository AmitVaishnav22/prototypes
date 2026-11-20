# Building a RAG Knowledge Base: Embeddings, Search, and Chunking

How to give an AI agent a knowledge base: generating embeddings, searching with cosine similarity, understanding why the naive approach falls short, and fixing it with chunking and a persistent vector store.

## Mind map

```mermaid
mindmap
  root((RAG knowledge base))
    Why RAG
      Agents lack private organizational data
        e.g. company policies
      Retraining is expensive
      RAG fetches context from a knowledge base
        Augments the agent prompt
    Semantic search and embeddings
      Keyword matching is insufficient
        Users word the same intent differently
      Embeddings capture meaning
        Similar meaning gives similar vectors
      nomic-embed-text via Ollama
        Free embedding model
        768 dimensions by default
      Generating embeddings
        client.embeddings.create
        Tokenize input
        Pooling combines token embeddings
        One vector per text
    Cosine similarity
      Cosine of angle between vectors
      NumPy for calculation
      Close to 1 means similar
      Much lower means unrelated
      Queries and knowledge base
        Must use the same embedding model
    Naive RAG build
      Knowledge base folder of policy files
      Load files into list of dicts
        File name and text
      Embed each document
        Vector added to each dict
      Search function
        Embed the query
        Compare with cosine similarity
        Return top k documents
    Naive approach limitations
      Blurry embeddings
        One vector per whole document
        Loses granular detail
      Inefficient re-embedding
        Everything re-embedded on restart
      Context size limits
        Whole documents bloat the prompt
        Distracts the model
      False positives
        Top k always returns results
        Even when nothing is relevant
        Risk of hallucination
    Chunking
      Split into smaller focused pieces
      Split at blank lines
        Headings with their details
        7 files became 38 chunks
      Metadata per chunk
        Source filename
        Chunk ID
        Enables source references
    Vector store persistence
      Save text, metadata, vectors
        vector_store.json
      Load saved embeddings on restart
      Staleness risks
        Source documents change
        Embedding model changes
      Future fixes
        Store embedding model name in metadata
        Batch API calls
```

## Embedding and comparing text

```mermaid
flowchart TD
    A["Input text"] --> B["Tokenization"]
    B --> C["Token-level embeddings"]
    C --> D["Pooling<br/>Combine into a single vector"]
    D --> E["Text vector<br/>768 dimensions"]
    E --> F["Cosine similarity<br/>Compare with another vector"]
    F --> G["Score near 1: similar meaning<br/>Low score: unrelated"]
```

## Naive RAG pipeline

```mermaid
flowchart TD
    A["Knowledge base folder<br/>Policy text files"] --> B["Load files<br/>List of dicts: file name + text"]
    B --> C["Embed each whole document<br/>Vector added to each dict"]
    C --> D["Searchable index"]
    Q["User query"] --> E["Embed query<br/>Same embedding model"]
    E --> F["Cosine similarity against all documents"]
    D --> F
    F --> G["Return top k documents"]
    G --> H["Documents sent to the LLM as context"]
```

## Why the naive approach breaks down

```mermaid
flowchart LR
    A["Naive RAG"] --> B["Blurry embeddings<br/>One vector per document loses detail"]
    A --> C["Re-embedding on every restart<br/>Slow and costly"]
    A --> D["Whole documents sent to LLM<br/>Context bloat and distraction"]
    A --> E["Top k always returned<br/>False positives and hallucination risk"]
    B --> F["Fix: chunking"]
    D --> F
    C --> G["Fix: persist the vector store"]
```

## Improved pipeline: chunking and persistence

```mermaid
flowchart TD
    A["Source documents"] --> B["Split at blank lines<br/>Heading + details per chunk"]
    B --> C["Attach metadata<br/>Source filename + chunk ID"]
    C --> D{"vector_store.json exists?"}
    D -->|"yes"| E["Load saved text, metadata, vectors"]
    D -->|"no"| F["Embed every chunk"]
    F --> G["Save to vector_store.json"]
    G --> E
    E --> H["Query: embed, cosine similarity, top k chunks"]
    H --> I["Relevant chunks + source references sent to LLM"]
```

## Summary

### Why RAG

AI agents don't know about private organizational data such as company policies, and retraining a model to teach it that data is computationally expensive. Retrieval-Augmented Generation (RAG) avoids retraining by fetching relevant context from a knowledge base and adding it to the agent's prompt.

### Semantic search and embeddings

Keyword matching falls short because users often word the same intent in different ways. Semantic search solves this using embeddings: numerical representations of text that capture meaning, so text with similar meanings gets similar vectors.

### Generating embeddings

A free embedding model, `nomic-embed-text`, can be downloaded through Ollama. It converts text into high-dimensional vectors (768 dimensions by default). Calling `client.embeddings.create()` on an input string tokenizes it and then uses pooling to combine the token-level embeddings into a single vector representing the whole text.

### Cosine similarity

To measure how close two pieces of text are, cosine similarity computes the cosine of the angle between their vectors, easily done with NumPy. Text with similar meanings (for example, "Python is a programming language" and "Python is used for AI code") scores closer to 1, while unrelated text scores much lower. For this to work in a RAG pipeline, the knowledge base must be pre-embedded with the same model that embeds the user's queries.

### Building the naive knowledge base

The first version of the system works in four steps:

1. **Create a knowledge base**: a folder of text-based company policy documents, such as leave policies and hiring processes.
2. **Load the documents**: a Python function reads each file into a list of dictionaries holding the file name and text.
3. **Embed each document**: the text is converted to a vector, which is added to the document's dictionary, forming a searchable index.
4. **Search**: a function embeds the user's query, compares it against every document embedding using cosine similarity, and returns the top k most relevant documents.

### Limitations of the naive approach

Four flaws show why a more refined design is needed:

1. **Blurry embeddings**: representing a whole document with a single vector loses granular detail.
2. **Inefficient re-embedding**: every document is re-embedded each time the program restarts, which is expensive.
3. **Context size limits**: sending entire documents to the LLM can exceed context window limits and distract the model with irrelevant information.
4. **False positives**: the search always returns the top k results, even when nothing is truly relevant, which can lead the LLM to hallucinate an answer.

### Chunking

Chunking breaks documents into smaller, semantically focused pieces. This prevents context limit issues and reduces the risk of hallucination from excessive, irrelevant information. A simple strategy is to split at blank lines (double newlines), isolating each heading with its details. Applied to the sample knowledge base, this turned 7 files into 38 distinct chunks.

### Chunk metadata

Each chunk is stored with metadata: the source filename and a chunk ID. This lets the agent cite where an answer came from.

### Vector store persistence

To avoid re-embedding on every restart, the system saves the text, metadata, and vectors into a `vector_store.json` file. Later runs load the saved embeddings directly, saving time and cost.

### Remaining limitations and future fixes

A persisted vector store can become stale if the source documents change or the embedding model is updated. Proposed fixes include storing the embedding model name in the metadata to detect incompatibilities, and using batch processing for API calls to improve performance.

## Key takeaways

| Concept | In one line |
| --- | --- |
| RAG | Fetches relevant context from a knowledge base instead of retraining the model |
| Semantic search | Matches by meaning using embeddings, not exact keywords |
| nomic-embed-text | Free Ollama embedding model producing 768-dimension vectors |
| Pooling | Combines token-level embeddings into a single text vector |
| Cosine similarity | Measures the angle between vectors; near 1 means similar meaning |
| Same model rule | Queries and knowledge base must use the same embedding model |
| Naive RAG | Embed whole documents, search by cosine similarity, return top k |
| Blurry embeddings | One vector per document loses detail |
| Re-embedding cost | Re-embedding everything on every restart is slow and expensive |
| Context bloat | Whole documents can exceed context limits and distract the LLM |
| False positives | Top k always returns results, even irrelevant ones, risking hallucination |
| Chunking | Split documents into focused pieces, e.g. at blank lines |
| Chunk metadata | Source filename and chunk ID enable source references |
| vector_store.json | Persists text, metadata, and vectors to avoid re-embedding |
| Staleness | Stored vectors go out of date if documents or the embedding model change |
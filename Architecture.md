## Document Ingestion

```mermaid
graph LR
    A[Documents] -->|Preprocessing & Chunking| B[Text Chunks]
    A2[Code] -->|Preprocessing & Chunking| B
    B -->|Embedding Model| C[Vector Embeddings]
    C -->|Storage| D[Vector Database]
```

For ingesting new data into the vector database for later retrieval the files first get preprocessed and chunked in smaller parts. Then embeddings get created and ingested into the vector database (e.g. PGVector). 

## Retrieval

```mermaid
graph LR
    U[User Query] -->|Embedding Model| Q[Query Embedding]
    Q -->|Search in| DB[Vector Database]
    DB -->|Top-K Relevant Chunks| R[Retrieved Context]
    R -->|Passed to| LLM[Large Language Model]
    LLM -->|Generated Response| A[Final Answer]
```

During retrieval the user query gets embedded first. Then top K vectors in vector database gets returned and ingested with the question into a llm. The llm is now aware of the context of the question and can generate a proper answer according to the provided data from the vector database.
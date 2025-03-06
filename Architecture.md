## Ingestion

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

## Cli Userflow

```mermaid
flowchart TD
    n1["Start"] --> n2["Command?"]
    n2 -- init --> n3["Does Config exist?"]
    n3 -- yes --> n4["Info that Config exists"]
    n4 --> n5["Overwrite existing?"]
    n5 -- no --> n6(["Exit"])
    n5 -- yes --> n14["Delete DB"]
    n7["Ask for name with default parent folder"] --> n10["Ask for DB connection"]
    n10 --> n11["Onboard python dependencies"]
    n11 --> n12["Ingest vectors into DB"]
    n12 --> n6
    n3 -- no --> n7
    n2 -- sync --> n13["Does config exist?"]
    n14 --> n7
    n13 -- yes --> n15["Read dependencies"]
    n2 -- reset --> n16["Confirm reset"]
    n16 -- no --> n6
    n16 -- yes --> n17["Prune project"]
    n17 --> n6
    n15 --> n19["Empty DB"]
    n19 --> n20["Tokenize, chunk and ingest new data"]
    n20 --> n6
    n2 -- ask --> n21["Does config exist?"]
    n21 -- no --> n22["Error Message"]
    n22 --> n6
    n21 -- yes --> n23["Does LLM API key exist?"]
    n23 -- no --> n22
    n13 -- no --> n22
    n23 -- yes --> n24["Retrieve top N matches"]
    n24 --> n25["Ingest into LLM"]
    n25 --> n26["Return Answer"]
    n26 --> n6

    n1@{ shape: terminal}
    n2@{ shape: diam}
    n3@{ shape: diam}
    n5@{ shape: diam}
    n13@{ shape: diam}
    n16@{ shape: diam}
    n21@{ shape: diam}
    n23@{ shape: diam}
```
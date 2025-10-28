For  this project im going to use

Groq cloud
    High-performance AI inference platform developed by Groq Inc 
    Ultra fast
    Low-latency
    cost-efficient inference on large language models

    LPU
        Groq's custom built processor to handle the unique demands of AI inference
        LPU's are purpose-built for sequential, high-throughput AI tasks like:

            Natural language processing 
            real-time chatbots
            Speech-to-text and text-to-speech
            Autonomous systems

ChromaDB
    ChromaDB is a vector store that enables fast and efficient semantic search and retrieval-augmented generation (RAG). It’s built to work seamlessly with LLMs by storing embeddings and metadata, allowing models to retrieve relevant context dynamically.

    Uses advanced algorithms like HNSW graphs for fast similarity search in high-dimensional spaces 

    easy to use with a simple python API

    Supports filtering queries using metadata like categories, timestamps or tags.

    Can run entirely in memory for fast prototyping or store data locally for production use

    Rag support

    Multimodal support

    CLIENT: 
        Interface or object used to interact with the database programatically.

        What the ChromaDB Client Does
            The client allows you to:

            Create collections: Logical groupings of embeddings.
            Add documents or embeddings: Store vectors along with metadata.
            Query the database: Retrieve similar vectors using similarity search.
            Update or delete entries: Modify or remove stored data.


Vectorization 
    the embedding models uses self supervised learining and masked prediction to determine the vectors for the embeddings
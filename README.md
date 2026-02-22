Movie Recommendation RAG System

A Retrieval-Augmented Generation pipeline for movie recommendations using semantic search + metadata filtering.

Architecture 

Raw JSON Data  
→ Data Transformation  
→ Embedding Generation  
→ Vector Storage (ChromaDB)  
→ Hybrid Retrieval (Semantic + Filters)  
→ LLM Generation (Ollama) 

Data Loading 
    -  Data is loaded using `langchain_community.document_loaders.JSONLoader`
Data Transformation 
    - Each movie is converted into a `Document` with:
      - Page content
        A formatted summary including:
        - Title
        - Release Year
        - Genres
        - Director(s)
        - Writer(s)
        - Cast
        - Production Companies
        - Keywords
        - Plot
        This text becomes the embedding input.
      - Metadata
        We store structured attributes:
        - year
        - rating
        - certificate
        - Boolean genre flags (e.g. `genre_comedy=True`)
        - Boolean language flags 
Embedding  
    - Model used - BAAI/bge-small-en-v1.5
    - Library - SentenceTransformers
    - Embedding Dimension - 384
    - Parameters - ~33M
    - Size - ~130MB
Vectore DB  
    - ChromaDB
Query unerstanding 
    - User queries are parsed using regex to extract
    Exact year
    Year range
    Genre
    rating
    This is converted into a ChromaDB `where` clause.
Retrieval 
    - Parse structured filters from the query
    - Build metadata constraints
    - Perform vector search after applying filters
    - Apply treshold filtering
    - If no result fallback to pure semantic search
Generation 
    - Model - Gemma2:2b
    - Parameters - 2 billion




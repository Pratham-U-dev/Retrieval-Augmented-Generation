## Every RAG system is built around three essential components:
- An embedding model that represents text as vectors
- A vector store that searches those vectors
- An LLM that generates answers from retrieved context
  
The workflow has two main parts: **data ingestion and query processing,**

### for data ingestion, you’ll follow these steps:
 1. Split documents into smaller chunks.
 2. Generate embeddings for each chunk.
 3. Store vectors in a vector database.

### for query processing,
 1. Convert the user’s question into an embedding vector.
 2. Search the vector database for the closest matching vectors.
 3. Select the most relevant chunks.
 4. Send chunks together with the user’s question to the LLM
   
<img width="817" height="572" alt="Screenshot (294)" src="https://github.com/user-attachments/assets/1895b7d3-5d35-45dd-b613-52e69050fc97" />

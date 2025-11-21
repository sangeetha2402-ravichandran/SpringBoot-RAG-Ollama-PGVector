# RAG Spring Boot Project (Ollama + PGVector)

This project implements a complete Retrieval-Augmented Generation (RAG) backend using:

- **Spring Boot (Java 17)**
- **Ollama** for embeddings + LLM responses
- **PostgreSQL + PGVector** for vector storage
- **Cosine similarity search**
- **Document storing + querying API**

This README describes ONLY the project code you received earlier.

---

# 📂 Project Structure

```
rag-springboot-ollama/
│
├── pom.xml
├── src/main/java/com/rag/demo/
│   ├── RagApplication.java
│   ├── config/
│   │   └── AppConfig.java
│   ├── controller/
│   │   └── RagController.java
│   ├── model/
│   │   └── Document.java
│   ├── repository/
│   │   └── DocumentRepository.java
│   └── service/
│       └── RagService.java
│
└── src/main/resources/
    └── application.properties
```

---

# ⚙️ Requirements

- Java 17  
- Maven 3+  
- PostgreSQL with **pgvector** extension  
- Ollama installed and running  
- Models required:
  ```
  ollama pull nomic-embed-text
  ollama pull llama3
  ```

---

# 🗄️ Database Setup

Enable pgvector extension:

```
CREATE EXTENSION IF NOT EXISTS vector;
```

The project will auto-create the table:

```sql
CREATE TABLE documents (
  id SERIAL PRIMARY KEY,
  content TEXT,
  embedding vector(768)
);
```

---

# 🔧 Configuration (`application.properties`)

```
spring.datasource.url=jdbc:postgresql://localhost:5432/ragdb
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

Adjust as needed.

---

# 🚀 Running the Backend

```
mvn spring-boot:run
```

The API runs at:

```
http://localhost:8080
```

---

# 🔌 REST API Endpoints

## 1️⃣ Store Document

```
POST /api/rag/store
Content-Type: text/plain
Body: "This is the document text"
```

### What it does:
- Embeds the text using `nomic-embed-text`
- Stores text + embedding vector in PostgreSQL

---

## 2️⃣ Ask Question (RAG Query)

```
POST /api/rag/ask
Content-Type: text/plain
Body: "What does this document talk about?"
```

### What it does:
- Embeds the question
- Computes cosine similarity against stored vectors
- Selects the closest document
- Sends question + context to Ollama LLM (`llama3`)
- Returns final answer

---

# 🧠 RAG Flow Used in This Code

### 1. Get embedding  
via Ollama:

```
POST http://localhost:11434/api/embeddings
```

### 2. Store embedding in PGVector  
JPA stores `float[]` directly in `vector(768)` column.

### 3. Query:  
- Compute embedding of question  
- Compute cosine distance with each stored doc  
- Pick BEST document only

### 4. Generate final answer  

Sent to Ollama:

```
POST http://localhost:11434/api/chat
```

Prompt format:

```
Use the context to answer.
Question: {question}
Context: {best document content}
```

---

# 📘 Important Classes Explained

### **RagService**
Handles:
- Embedding generation  
- Cosine similarity  
- Storing documents  
- Querying documents  
- Calling Ollama  

### **RagController**
2 endpoints:
- `/store`
- `/ask`

### **Document.java**
JPA entity with:
- id  
- content  
- embedding (float[])  

---

# 🧪 How to Test

### Store a document:
```
curl -X POST http://localhost:8080/api/rag/store   -H "Content-Type: text/plain"   -d "New Zealand is a country in the Pacific."
```

### Ask a question:
```
curl -X POST http://localhost:8080/api/rag/ask   -H "Content-Type: text/plain"   -d "Where is New Zealand?"
```

---

# 📌 Notes

- This implementation uses **single-document retrieval** (best match).
- Embedding dimension = 768 (nomic-embed-text).
- Ollama must be running locally.
- No chunking or hybrid search (only cosine similarity).

---

# ✅ Summary

This Spring Boot project implements:
- Document ingestion
- Embedding generation
- Vector similarity search using PGVector
- LLM answer generation with context

It is a **simple and clean RAG backend** ready for:
- Experiments  
- Learning  
- Interview demonstrations  
- Extensions (chunking, hybrid search, caching)

---

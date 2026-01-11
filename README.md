# Movie Recommendations using Vector Database

A content-based movie recommendation system built using vector embeddings and similarity search.  
This project demonstrates how Vector Databases can be used to recommend movies based on semantic similarity rather than traditional rating-based approaches.

The system converts movie data into embeddings, stores them in a vector database, and retrieves similar movies based on user queries or selected titles.

---

## 🚀 Features

- 🎬 Content-based movie recommendation system  
- 🔢 Converts movie metadata into vector embeddings  
- 🔍 Uses vector similarity search for recommendations  
- ⚙️ Modular and extensible design  
- 🧪 Ideal for learning VectorDB and embedding-based search  

### Use Cases

- Movie recommendation engines  
- Personalized content discovery  
- Semantic search systems  
- Learning Vector Databases and embeddings  

---

## 🧠 How It Works

### 1. Data Preparation  
Movie information (such as title, genre, overview, or description) is collected and preprocessed.

### 2. Embedding Generation  
Each movie is converted into a numerical vector using an embedding model.

### 3. Vector Storage  
The embeddings are stored in a vector database for efficient similarity search.

### 4. Similarity Search  
When a movie or query is provided, the system retrieves the most similar movies using vector similarity metrics.

---

## 🧪 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/AakashB275/Movie-recommendations_VectorDB.git
cd Movie-recommendations_VectorDB
```
2. Install Dependencies
```
pip install -r requirements.txt
```

Recommended: Python 3.8+

▶️ Running the Project

Run the main script:
```
python main.py
```

You can customize:

Movie dataset

Embedding model

Vector database backend

Similarity metric (cosine, dot product, etc.)

Number of recommendations returned

🛠️ Dependencies

All dependencies are listed in requirements.txt.

You can extend the project by integrating:

Advanced embedding models

Different vector databases (FAISS, Chroma, Pinecone, etc.)

User preference modeling

Hybrid (content + collaborative) filtering

💡 Future Enhancements

Possible improvements include:

User-based personalization

Hybrid recommendation systems

Web or API interface

Genre-based filtering

Recommendation explainability

📦 Repository Structure
```
.
├── main.py                # Entry point for running the recommendation system
├── requirements.txt       # Project dependencies
├── data/                  # Movie dataset (if applicable)
├── .gitignore
└── README.md

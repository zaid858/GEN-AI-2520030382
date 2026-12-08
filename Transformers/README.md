# TF-IDF Query Similarity Search

This notebook demonstrates a basic information retrieval workflow using TF-IDF and cosine similarity.

## Objective

- Convert a collection of documents into TF-IDF vectors.
- Convert a user-entered search query into the same vector space.
- Calculate cosine similarity between the query and every document.
- Identify and display the most relevant document.

## Notebook

- `Transformers.ipynb` - contains the complete retrieval implementation.

## Requirements

- Python 3
- NumPy
- scikit-learn
- sentence-transformers
- rank-bm25
- faiss-cpu

## Setup

Install the required packages:

```powershell
pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu
```

The active retrieval example requires NumPy and scikit-learn.

## Running the Notebook

1. Open `Transformers.ipynb`.
2. Run the package installation cell if required.
3. Run the retrieval cell.
4. Enter a search query when prompted.
5. Review the document similarity scores and most relevant result.

## How It Works

The notebook uses five sample documents related to Python, Java, machine learning, artificial intelligence, neural networks, and data.

The workflow is:

1. Create a `TfidfVectorizer`.
2. Fit and transform the document collection into TF-IDF vectors.
3. Transform the user query using the same vocabulary.
4. Use cosine similarity to compare the query vector with every document vector.
5. Select the document with the highest similarity score.

TF-IDF represents text using word importance rather than raw word frequency. Cosine similarity measures how closely the query and document point in the same direction in the vector space.

## Transformer Context

The installed `sentence-transformers` package provides an alternative semantic search approach. Unlike TF-IDF, Sentence Transformers generate dense embeddings that capture contextual meaning.

Example semantic embedding workflow:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")
embeddings = model.encode(documents)
```

Sentence embeddings can then be compared using cosine similarity or indexed with FAISS for larger collections.

| Method | Representation | Search Type |
|---|---|---|
| TF-IDF | Sparse word-frequency vectors | Lexical similarity |
| Sentence Transformer | Dense contextual embeddings | Semantic similarity |

## Example Output

For a query, the notebook prints:

- A cosine similarity score for each document.
- The text of every document.
- The most relevant document selected by the highest score.

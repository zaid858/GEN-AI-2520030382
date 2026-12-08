# Sentence Transformer Embeddings

This notebook demonstrates how to convert text sentences into dense vector embeddings using the Sentence Transformers library.

## Objective

- Load a pre-trained Sentence Transformer model.
- Generate embeddings for a small set of sentences.
- Inspect embedding dimensions.
- View the numerical vector values for each sentence.

## Notebook

- `sentence_transformer.ipynb` - contains the complete embedding example.

## Model

The notebook uses:

```text
all-MiniLM-L6-v2
```

This pre-trained model produces dense sentence embeddings suitable for semantic search, clustering, classification, and similarity tasks.

## Requirements

- Python 3
- NumPy
- scikit-learn
- sentence-transformers
- rank-bm25
- faiss-cpu

## Setup

Install the notebook dependencies:

```powershell
pip install numpy scikit-learn sentence-transformers rank-bm25 faiss-cpu
```

The first run downloads the `all-MiniLM-L6-v2` model from Hugging Face. An internet connection is required.

## Running the Notebook

1. Open `sentence_transformer.ipynb`.
2. Run the package installation cell if required.
3. Run the model and embedding cells.
4. Review the sentence count, embedding dimensions, vectors, and sample values.

## How It Works

The notebook creates five sentences about machine learning, deep learning, Python, artificial intelligence, and computer science.

It then:

1. Loads `all-MiniLM-L6-v2`.
2. Encodes the sentences into dense numerical embeddings.
3. Prints the number of sentences.
4. Prints the embedding matrix shape.
5. Displays the complete embedding vector for each sentence.
6. Prints the first five values of every embedding.

## Example Sentences

```text
Machine learning is a branch of artificial intelligence
Deep learning uses neural networks
Python is a popular programming language
Artificial intelligence makes machines intelligent
Students are learning computer science
```

## Output

The notebook displays:

- The total number of encoded sentences.
- The embedding dimensions.
- One numerical embedding vector per sentence.
- The first five values of every embedding.

These embeddings can be used for cosine-similarity search, clustering, duplicate detection, semantic retrieval, and FAISS vector indexing.

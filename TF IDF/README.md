# TF-IDF Document Vectorization

This Week 11 notebook demonstrates how to convert text documents into numerical feature vectors using Term Frequency-Inverse Document Frequency (TF-IDF).

## Objective

- Create a small collection of text documents.
- Convert the documents into TF-IDF vectors.
- Examine the generated vocabulary.
- Display the TF-IDF matrix and each document's feature vector.

## Notebook

- `Week11.ipynb` - contains the TF-IDF implementation and generated output.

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

For the TF-IDF example, the required active dependency is scikit-learn.

## Running the Notebook

1. Open `Week11.ipynb`.
2. Run the dependency installation cell if needed.
3. Run the TF-IDF implementation cell.
4. Review the vocabulary and matrix printed in the output.

## How It Works

The notebook creates five documents related to artificial intelligence, machine learning, deep learning, Python, and neural networks.

It then creates a `TfidfVectorizer` and performs the following steps:

1. Learns the unique vocabulary from all documents.
2. Converts each document into a TF-IDF vector.
3. Prints the vocabulary and the complete matrix.
4. Prints the individual vector for each document.

TF-IDF assigns a weight to each word based on:

- **Term Frequency** - how often a word appears in a document.
- **Inverse Document Frequency** - how uncommon that word is across the document collection.

## Example Documents

The notebook uses documents such as:

```text
Machine learning is a branch of artificial intelligence
Deep learning uses neural networks
Artificial intelligence includes machine learning
Python is used for machine learning
Neural networks are useful in deep learning
```

## Output

The notebook displays:

- A vocabulary list containing all unique terms.
- A TF-IDF matrix with one row per document.
- The vector representation of every document.

The resulting matrix can be used as input to similarity search, text classification, clustering, or information retrieval systems.

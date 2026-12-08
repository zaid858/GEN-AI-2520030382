# BERT vs GPT-2 Attention Visualization

This Week 9 notebook compares the attention behavior of BERT and GPT-2 using real, post-softmax attention weights.

## Objective

- Load pre-trained `bert-base-uncased` and `gpt2` models.
- Enter a custom sentence for tokenization.
- Extract attention weights from the final model layer.
- Visualize one attention head from each model as a heatmap.
- Compare bidirectional BERT attention with autoregressive GPT-2 attention.

## Notebook

- `Week9.ipynb` - contains the complete implementation.

## Requirements

- Python 3
- PyTorch
- Hugging Face Transformers
- Matplotlib
- Seaborn

## Setup

Create or activate a virtual environment, then install the required packages:

```powershell
python -m pip install torch transformers matplotlib seaborn
```

Alternatively, open the notebook in Google Colab or Jupyter Notebook and run the first cell:

```python
!pip install torch transformers matplotlib seaborn
```

The notebook downloads `bert-base-uncased` and `gpt2` from Hugging Face the first time it is run. An internet connection is required.

## Running the Notebook

1. Open `Week9.ipynb`.
2. Run all cells from top to bottom.
3. Enter a sentence at the prompt.
4. Review the token lists and attention tensor shapes.
5. Inspect the generated BERT and GPT-2 heatmaps.

## How It Works

The notebook uses `attn_implementation="eager"` to ensure that the attention matrices are available. It then:

1. Tokenizes the input sentence.
2. Runs each model with `output_attentions=True`.
3. Extracts the final-layer attention tensor.
4. Selects the configured attention head.
5. Converts attention values to a NumPy array.
6. Plots the values with Seaborn as a heatmap.

The attention tensor has the shape:

```text
(number_of_heads, sequence_length, sequence_length)
```

## Configuration

The notebook defines these settings near the top:

```python
BERT_NAME = "bert-base-uncased"
GPT2_NAME = "gpt2"
LAYER_INDEX = -1
HEAD_INDEX = 0
```

- Change `LAYER_INDEX` to inspect a different transformer layer.
- Change `HEAD_INDEX` to inspect a different attention head.

## Output

The notebook prints:

- BERT and GPT-2 token lists.
- Attention tensor shapes.
- BERT and GPT-2 attention heatmaps.
- Classroom observations about their attention patterns.

In the heatmaps:

- Rows represent query tokens.
- Columns represent key tokens.
- Brighter or stronger values indicate greater attention.
- Each row contains attention weights that sum to approximately 1.

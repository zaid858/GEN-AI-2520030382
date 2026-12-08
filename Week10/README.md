# BERT vs GPT-2 vs FLAN-T5 Transformer Comparison

This Week 10 notebook compares three major Transformer architectures by applying them to fill-mask, text continuation, and summarization tasks.

## Objective

- Compare an encoder-only BERT model.
- Compare a decoder-only GPT-2 model.
- Compare an encoder-decoder FLAN-T5 model.
- Demonstrate that models are suited to different natural language processing tasks.
- Observe the strengths and limitations of each architecture.

## Models Used

| Model | Architecture | Hugging Face Model |
|---|---|---|
| BERT | Encoder-only | `bert-base-uncased` |
| GPT-2 | Decoder-only | `gpt2` |
| FLAN-T5 | Encoder-decoder | `google/flan-t5-small` |

## Notebook

- `Week10.ipynb` - loads the three models and runs the comparison tasks.

## Requirements

- Python 3
- PyTorch
- Hugging Face Transformers

## Setup

Create or activate a virtual environment, then install the required packages:

```powershell
python -m pip install torch transformers
```

The notebook downloads BERT, GPT-2, and FLAN-T5 from Hugging Face during the first run. An internet connection is required.

## Running the Notebook

1. Open `Week10.ipynb`.
2. Run all cells from top to bottom.
3. Wait for all three models to download and load.
4. Review the results for each task.

## Tasks

### Task A: Fill in the Missing Word

BERT uses masked-language modeling to predict the top five words for:

```text
The student studied hard for the [MASK].
```

GPT-2 continues the sentence, while FLAN-T5 follows the instruction and returns a short completion.

### Task B: Continue the Sentence

The models respond to:

```text
Artificial Intelligence is transforming education because
```

- BERT explains that it is not designed for open-ended continuation.
- GPT-2 generates a continuation using sampling.
- FLAN-T5 generates an instruction-following completion.

### Task C: Summarization

The notebook provides FLAN-T5 with a paragraph and asks it to summarize the text.

- BERT is not a text summarization generator.
- GPT-2 attempts summarization based on a text prompt.
- FLAN-T5 produces the concise summarization result.

## Key Comparison

- **BERT** is best suited to masked-token prediction and encoder tasks such as classification, extraction, and representation learning.
- **GPT-2** is designed for autoregressive text generation and continuation.
- **FLAN-T5** is instruction-tuned and performs sequence-to-sequence tasks such as completion and summarization.

## Example Output

The experiment prints:

- The top five BERT masked-word predictions and their scores.
- GPT-2 generated continuations.
- FLAN-T5 completions and summaries.
- A completion message after all tasks finish.

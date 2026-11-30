# SCALED DOT-PRODUCT AND MULTI-HEAD ATTENTION USING PYTORCH

The objective of this experiment is to implement and understand the fundamental attention mechanisms of Transformer architectures: **Scaled Dot-Product Attention** and **Multi-Head Attention (MHA)** using PyTorch.

Attention mechanisms enable neural networks to dynamically assign importance to different tokens in a sequence based on contextual relevance. This experiment covers:

1. **Scaled Dot-Product Attention**:
   - Calculates attention scores via the dot product of Query ($Q$) and Key ($K^T$).
   - Scales scores by $\frac{1}{\sqrt{d_k}}$ to prevent gradient vanishing caused by extremely large dot products in high dimensions.
   - Supports an optional causal mask (upper-triangular matrix filled with $-\infty$) to restrict tokens from attending to future tokens during autoregressive generation.
   - Applies the Softmax function to obtain normalized attention weights and multiplies them by the Value ($V$) matrix.

2. **Multi-Head Attention (MHA)**:
   - Uses linear projection layers ($W_Q, W_K, W_V$) to project input embeddings into multiple representation subspaces.
   - Computes attention across multiple heads in parallel, allowing the model to jointly attend to information from different positions and representational spaces.
   - Concatenates head outputs and projects them through an output linear layer ($W_O$) back to the embedding dimension.

### Required files

- `requirements.txt` – specifies the required Python library (`torch`).
- `main.py` – contains the implementation of the `scaled_dot_product_attention` function, the `MultiHeadAttention` module (`nn.Module`), and execution tests displaying tensor shapes, attention weights, and outputs.

### Running the program

First, activate the virtual environment:

```powershell
..\.venv\Scripts\Activate.ps1
```
*(or use `..\.myenv\Scripts\Activate.ps1` depending on your environment)*

Then install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

Run the program:

```bash
python main.py
```

### Output

The program executes both attention modules and displays:
- **Scaled Dot-Product Attention**: Query, Key, Value shapes, calculated attention weight matrix, and output tensor shape.
- **Multi-Head Attention**: Input shape, number of heads, multi-head attention weight tensor shape (`(batch_size, num_heads, seq_len, seq_len)`), and final projected output tensor shape.

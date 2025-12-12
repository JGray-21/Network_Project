---
title: Qwen Layer Explorer
sdk: streamlit
app_file: app.py
pinned: false
---

# Qwen Layer Explorer

**Qwen Layer Explorer** is a research-oriented web application for exploring how **token embeddings evolve across transformer layers** in large language models.  
The app computes **hidden states live** and visualizes them as an interactive **3D embedding graph**, enabling analysis of representational structure, clustering, and stability across depth.

This project demonstrates skills in **LLM internals, representation learning, graph-based analysis, and interactive visualization**.

---

## Project overview

Given a user-provided prompt, the pipeline:

1. Runs a forward pass with `output_hidden_states=True`
2. Extracts per-token embeddings from every transformer layer
3. Computes global anchor (LoT-style) features
4. Builds token similarity graphs (k-NN or threshold)
5. Clusters tokens independently at each layer
6. Fits a shared UMAP manifold
7. Renders an interactive 3D Plotly visualization  
   (UMAP X/Y, layer depth on Z)

All computations are performed **on demand**.

---

## Key features

- Live extraction of hidden states (no precomputation)
- Layer-wise token graph construction
- Anchor-based feature representations
- Per-layer clustering and percolation statistics
- Shared low-dimensional manifold across layers
- Fully interactive 3D visualization

---

## Models supported

- Qwen/Qwen1.5-0.5B  
- Qwen/Qwen1.5-1.8B  
- Qwen/Qwen1.5-4B  

Models are cached after first load to reduce latency.

---

## Technical stack

- **Frontend:** Streamlit  
- **Models:** Hugging Face Transformers (Qwen)  
- **Backend:** PyTorch  
- **Dimensionality reduction:** UMAP  
- **Graph analysis:** NetworkX  
- **Visualization:** Plotly (3D)  

The application uses caching for model loading and disables gradients for efficient inference-only execution.

---

## Performance considerations

- Hidden-state extraction is GPU-intensive
- Larger models increase latency
- Threshold-based graphs scale quadratically in token count
- Default parameters balance interpretability and performance

---

## Research motivation

Understanding how token representations evolve across layers is central to:
- model interpretability
- representation learning
- emergent structure in language models

This project provides an interactive framework for exploring these dynamics using **network-science-inspired techniques**.

---

## Notes

- Tokenization is deterministic
- Temperature does not affect embeddings (only generation)
- Intended for research, teaching, and portfolio demonstration

---

## License

This project uses open-source libraries and models under their respective licenses.

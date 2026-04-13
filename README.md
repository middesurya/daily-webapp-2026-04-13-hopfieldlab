# HopfieldLab — Interactive Modern Hopfield Network & Associative Memory Laboratory

An in-browser interactive laboratory exploring associative memory through Hopfield networks — from the classic 1982 model to modern continuous Hopfield networks, and their deep mathematical connection to transformer attention mechanisms.

## Live Demo

[**Try it live →**](https://daily-webapp-2026-04-13-hopfieldlab.vercel.app)

## Features

### 1. Classic Hopfield Network
- Draw binary patterns on an 8×8 grid
- Store multiple patterns as attractors
- Add noise and watch the network retrieve the closest memory
- Real-time energy descent visualization
- Hebbian weight matrix heatmap

### 2. 3D Energy Landscape Explorer
- Interactive 3D surface plot of the energy function (Three.js)
- Attractor basins visualized as valleys
- Drop a probe and watch it descend to an attractor
- Adjustable number of stored patterns and resolution

### 3. Modern Continuous Hopfield Network
- Softmax-based update rule with exponential storage capacity
- Side-by-side comparison: classic (linear ~0.138N) vs modern (exponential)
- Interactive β (inverse temperature) parameter control
- Animated retrieval dynamics

### 4. Attention ↔ Hopfield Bridge
- Side-by-side visualization showing the mathematical equivalence:
  - Left: Transformer self-attention (Q, K, V)
  - Right: Modern Hopfield update (query, stored patterns)
- Proves that `softmax(QK^T/√d)V = Hopfield retrieval`

### 5. Phase Transition Explorer
- Interactive plot: memory capacity vs number of stored patterns
- Shows the critical threshold αc ≈ 0.138 where retrieval collapses
- Classic vs modern capacity comparison with adjustable β

### 6. Memory Interference Lab
- Pattern similarity matrix (cosine similarity)
- Spurious state detector: run 200 probes to measure success rate
- Crosstalk visualization per stored pattern

## The Science

John Hopfield won the 2024 Nobel Prize in Physics for foundational work connecting physics to neural networks. Ramsauer et al. (2020) later showed that modern continuous Hopfield networks have a remarkable property: **their update rule is mathematically identical to transformer self-attention**. This means every attention head in GPT, Claude, or any transformer is performing associative memory retrieval.

## Tech Stack

- Single HTML file (zero dependencies except Three.js CDN)
- Three.js for 3D energy landscape visualization
- Canvas 2D for all other visualizations
- Vanilla JavaScript for neural network computation
- 100% client-side — no backend needed

## References

- Hopfield, J.J. (1982). "Neural networks and physical systems with emergent collective computational abilities"
- Ramsauer, H. et al. (2020). "Hopfield Networks is All You Need"
- Nobel Prize in Physics 2024 — John Hopfield & Geoffrey Hinton

## License

MIT

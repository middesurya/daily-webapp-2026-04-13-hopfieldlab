# BUILD REPORT — HopfieldLab
**Date:** April 13, 2026  
**Builder:** Claude (autonomous daily build)

## Idea Selection

### Sources Scraped
- Hacker News front page (April 13, 2026): "All elementary functions from a single binary operator", math/physics discussions
- X/Twitter AI trends: Mechanistic interpretability, SAE research, agent systems
- Web search: TurboQuant (Google's KV cache compression), neuro-symbolic AI, Modern Hopfield networks
- Product Hunt: AI agents, coding agents, LLM tools

### Scoring Matrix (Novelty×3, Feasibility×3, Wow×2, Learning×2, Utility×1)

| Idea | Nov | Feas | Wow | Learn | Util | Total |
|------|-----|------|-----|-------|------|-------|
| SAE Feature Explorer | 7 | 5 | 7 | 9 | 7 | 73 |
| TurboQuant Simulator | 8 | 6 | 6 | 8 | 6 | 73 |
| **HopfieldLab** | **9** | **8** | **9** | **10** | **7** | **93** |
| Neuro-Symbolic Playground | 8 | 5 | 7 | 8 | 6 | 72 |

**Winner: HopfieldLab** — Highest scores across the board due to:
- Nobel Prize connection (scientific gravitas)
- No existing interactive tool (high novelty)
- 3D energy landscape (visual wow factor)
- Transformer-Hopfield bridge (mind-blowing insight)
- Pure client-side computation (high feasibility)

### Duplicate Check
Checked all 40+ repos on github.com/middesurya. No Hopfield network, energy-based model, or associative memory projects exist. The closest is bifurx (dynamical systems) but covers a completely different domain.

## Technical Decisions

### Architecture
- Single HTML file with embedded JS/CSS (77KB total)
- Three.js for 3D energy landscape (CDN)
- Canvas 2D API for all other visualizations
- Zero backend — 100% client-side computation
- Modular JS using IIFE pattern for each section

### Key Technical Choices
1. **8×8 grid** for classic Hopfield — balances visual clarity with computational cost
2. **Float64Array** for weight matrices — performance for N×N operations
3. **Async update rule** (random neuron order) — more physically accurate
4. **Gram-Schmidt** for 2D energy landscape projection — proper orthonormal basis
5. **Mouse-driven 3D rotation** without OrbitControls — avoids CDN dependency issues

### Modules Built
1. Classic Hopfield: pattern editor, storage, noise injection, retrieval animation, weight heatmap
2. Energy Landscape: Three.js 3D surface, gradient descent probe, interactive controls
3. Modern Hopfield: continuous retrieval, capacity comparison chart, animated convergence
4. Attention Bridge: side-by-side transformer vs Hopfield visualization
5. Phase Transitions: Monte Carlo experiments, classic αc ≈ 0.138 threshold
6. Memory Interference: similarity matrix, spurious state detector, crosstalk viz

## Deployment

- **GitHub:** https://github.com/middesurya/daily-webapp-2026-04-13-hopfieldlab
- **Vercel:** https://hopfieldlab.vercel.app
- Topics: daily-webapp, ai-built, claude-code, hopfield-network, neural-networks, transformer-attention, associative-memory, interactive-visualization

## Lessons Learned

1. Three.js r128 works well but lacks OrbitControls on CDN — manual rotation is simple enough
2. Phase transition Monte Carlo needs careful N sizing — N=64 gives good visual results in <1s
3. The Hopfield-Attention equivalence is best shown with identical data displayed differently
4. Hebbian weight matrix heatmap is a powerful visualization for understanding pattern storage

## What Could Be Improved
- Add touch support for mobile 3D rotation
- WebGL shader-based energy landscape for higher resolution
- Animated particle trajectories on energy surface
- Historical context panel about Hopfield's 1982 paper
- Sound feedback during retrieval convergence

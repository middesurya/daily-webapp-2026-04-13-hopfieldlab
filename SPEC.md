# HopfieldLab — Interactive Modern Hopfield Network & Associative Memory Laboratory

## Overview
An in-browser interactive laboratory that lets users explore associative memory through Hopfield networks — from the classic 1982 model to modern continuous Hopfield networks, and their deep mathematical connection to transformer attention mechanisms.

## Why This Matters
- John Hopfield won the 2024 Nobel Prize in Physics for foundational work on neural networks
- Modern Hopfield networks (Ramsauer et al., 2020) revealed that transformer attention IS a Hopfield network update rule
- Mechanistic interpretability (MIT 2026 Breakthrough) relies on understanding how attention stores and retrieves information
- No accessible interactive tool exists to explore these connections

## Core Modules

### 1. Classic Hopfield Network
- Draw/load binary patterns (8x8 or 16x16 grids)
- Store multiple patterns as attractors
- Initialize with corrupted pattern and watch retrieval dynamics
- Visualize energy descent in real-time
- Show weight matrix heatmap

### 2. Energy Landscape Explorer (3D)
- 3D surface plot of the energy function
- Attractor basins visualized as valleys
- Animate the state trajectory as it descends to an attractor
- Interactive rotation/zoom
- Spurious states (mixture memories) shown as false minima

### 3. Modern Continuous Hopfield Network
- Continuous states with softmax-based update rule
- Exponential storage capacity demonstration
- Side-by-side comparison: classic (linear capacity) vs modern (exponential)
- Temperature/beta parameter control showing phase transitions

### 4. Attention-Hopfield Bridge
- Side-by-side visualization:
  - Left: Transformer self-attention (Q, K, V)
  - Right: Modern Hopfield update (query, stored patterns)
- Show mathematically that softmax(QK^T/√d)V = Hopfield retrieval
- Interactive: modify patterns and see both views update simultaneously
- "Aha moment" visualization connecting two paradigms

### 5. Phase Transition Explorer
- Plot memory capacity vs number of stored patterns
- Show the critical threshold where retrieval collapses
- Classic: ~0.138N patterns
- Modern: exponential in dimension
- Interactive slider to push past the phase transition

### 6. Memory Interference Lab
- Store similar patterns and observe interference
- Crosstalk visualization
- Mixture/spurious state detector
- Pattern similarity matrix

## Tech Stack
- Single HTML file with embedded JS/CSS
- Three.js for 3D energy landscape
- Canvas 2D for pattern grids and heatmaps
- Vanilla JS for all neural network computation
- No backend required — 100% client-side

## Design
- Dark theme with scientific aesthetic (think: Nature/Science paper figures)
- Smooth animations for state transitions
- Responsive layout with tabbed navigation
- Color palette: deep navy (#0a0e27), electric blue (#00d4ff), amber (#ffd700), coral (#ff6b6b)

## Deployment
- Static HTML → Vercel with cleanUrls
- GitHub: middesurya/daily-webapp-2026-04-13-hopfieldlab

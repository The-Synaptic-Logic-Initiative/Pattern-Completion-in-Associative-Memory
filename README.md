# Reconstructive Memory Simulator 🧠⚡ [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An interactive, browser-based Hopfield Network simulator designed to demonstrate **Bartlett's Schema Theory** of reconstructive memory. 

This application bridges cognitive psychology and computational neuroscience, allowing users to draw patterns, inject noise, and watch a recurrent artificial neural network asynchronously reconstruct the original "memory" (attractor state).

## 📸 Overview

The interface features an interactive 8x8 grid where memories (schemas) are stored as stable attractors. By degrading these memories with noise and running the network's convergence loop, you can observe how the system minimizes its internal energy to recover the original pattern.

## 📚 Conceptual Background

* **Bartlett's Schema Theory (1932):** Human memory is not a passive recording of events like a video camera. Instead, it is an active, reconstructive process. When recalling information from noisy or incomplete cues, we map them onto pre-existing mental templates called "schemas."
* **Hopfield Networks (1982):** A form of recurrent artificial neural network that serves as a content-addressable (associative) memory system. It mathematically models how a system can settle into a stable "attractor" state from a degraded input, providing a perfect computational metaphor for Bartlett's psychological theory.

## ✨ Key Features

* **Interactive 8x8 Canvas:** Draw or modify patterns directly on the grid using your mouse.
* **Preset & Custom Schemas:** Load default attractors (A, Smiley, Arrow, Cross) or save your own custom drawings into the network's weight matrix.
* **Noise Injection & Distortion:** Corrupt the current pattern by flipping a configurable percentage of pixels, or completely invert/randomize the grid.
* **Asynchronous Updates:** Watch the network update node-by-node (neuron-by-neuron) in real-time with adjustable animation speeds, or run it instantly to convergence.
* **Live Energy Monitor:** Track the Lyapunov Energy ($E$) of the system on a live thermometer-style bar as the network descends into local minima.
* **Hamming Distance Tracking:** Real-time calculation of the physical difference between the current grid state and all stored schemas.

## 🧮 Mathematical Foundation

The simulator implements the standard discrete Hopfield network equations under the hood:

1. **Hebbian Storage Rule (Weight Matrix Formulation):**
   $$w_{ij} = \frac{1}{N} \sum_{\mu} (\xi_i^\mu \xi_j^\mu)$$ 
   *(Note: The network enforces $w_{ii} = 0$ to prevent self-connections)*
2. **Asynchronous State Update Rule:**
   $$s_i = \text{sign}\left(\sum_j w_{ij} s_j\right)$$
3. **Network Energy Function (Lyapunov Function):**
   $$E = -0.5 \sum_{i,j} w_{ij} s_i s_j$$

## 🚀 Getting Started

This application is built as a self-contained, zero-build-step application. It runs entirely client-side.

### Prerequisites
* A modern web browser (Chrome, Firefox, Safari, Edge)
* An active internet connection (to load React and Google Fonts via CDN)

### Installation
1. Clone this repository or download the `index.html` file.
2. Double-click `index.html` to open it directly in your web browser.
3. Start exploring!

## 🛠️ Tech Stack

* **React 18** (loaded via CDN)
* **Babel Standalone** (for real-time, in-browser JSX compilation)
* **Vanilla HTML5 & CSS3** (Custom Glassmorphic UI, responsive grid, zero external CSS frameworks)

## 📝 License

This project is open-source. Feel free to fork, modify, and use it for educational purposes, cognitive science demonstrations, or personal learning!

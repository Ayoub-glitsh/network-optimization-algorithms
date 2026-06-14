# Network Optimization Algorithms 🚀

A comprehensive desktop application for learning and visualizing graph theory and network optimization algorithms. Built with Python, Tkinter, and NetworkX.

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-green.svg)
![NetworkX](https://img.shields.io/badge/Graphs-NetworkX-orange.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## ✨ Features

### 🎯 **Algorithms Implemented:**
- **Shortest Path:** 
  - Dijkstra's algorithm for shortest paths
  - Bellman-Ford algorithm (supports negative weights & detects negative cycles)
- **Maximum Flow:** 
  - Ford-Fulkerson algorithm with capacity constraints
- **Minimum Spanning Tree:** 
  - Prim's algorithm
  - Kruskal's algorithm
- **Graph Coloring:** 
  - Welsh-Powell algorithm
- **Transportation:** 
  - Nord-Ouest (Northwest Corner) method

### 🎨 **Interactive Visualization:**
- **Real-time graph rendering** with matplotlib integration
- **Directed graphs** with arrows positioned at edge midpoints (Ford-Fulkerson & Bellman-Ford)
- **Color-coded results** showing paths, flows, spanning trees, and colorations
- **Dynamic network configuration** (1-100 nodes, 1-100% density)
- **Resizable windows** with scrollable interfaces

### 🖥️ **Modern UI:**
- Clean, intuitive interface with entry fields (no sliders)
- Configuration panels for each algorithm
- Step-by-step result display with detailed statistics
- Real-time input validation
- Professional dark theme design

## 🛠️ **Tech Stack:**
- **Python 3.x** - Core language
- **Tkinter** - GUI framework
- **NetworkX** - Graph algorithms & data structures
- **Matplotlib** - Graph visualization & plotting
- **NumPy** - Mathematical computations

## 📋 **Requirements:**
```
networkx>=2.8
matplotlib>=3.5.0
numpy>=1.21.0
```

## 🚀 **Quick Start:**

### Installation:
```bash
git clone https://github.com/Ayoub-glitsh/network-optimization-algorithms.git
cd network-optimization-algorithms
pip install -r requirements.txt
```

### Run the application:
```bash
python app/main.py
```

## 📱 **Screenshots:**

### Dashboard
Main interface with algorithm selection and network configuration.

### Algorithm Views
Each algorithm has its dedicated interface with:
- Input parameter configuration
- Real-time network generation
- Results visualization
- Graph display with interactive features

## 🎓 **Educational Value:**
Perfect for:
- **Students** learning graph theory and algorithms
- **Researchers** working on network optimization
- **Professionals** in operations research
- **Educators** teaching algorithm visualization

## 🏗️ **Project Structure:**
```
app/
├── main.py              # Application entry point
├── algorithms/          # Algorithm implementations
│   ├── dijkstra.py     # Dijkstra shortest path
│   ├── bellman_ford.py # Bellman-Ford (negative weights)
│   ├── ford_fulkerson.py # Maximum flow
│   ├── prim.py         # Prim MST
│   ├── kruskal.py      # Kruskal MST
│   ├── welsh_powell.py # Graph coloring
│   └── nord_ouest.py   # Transportation method
├── models/             # Data models
│   └── reseau.py       # Network/Graph model
├── views/              # GUI components
│   ├── main_window.py  # Main dashboard
│   ├── graph_view.py   # Graph visualization
│   ├── theme.py        # UI theme & components
│   └── *_view.py       # Algorithm-specific views
└── services/           # Utilities
    └── logger.py       # Logging service
```

## 🔧 **Key Features:**

### Network Configuration:
- **Points:** 1-100 nodes (V1, V2, V3, ...)
- **Density:** 1-100% connectivity
- **Real-time reconfiguration** without restart

### Graph Types:
- **Undirected graphs** for MST, shortest path (Dijkstra), coloring
- **Directed graphs** with arrows for Ford-Fulkerson and Bellman-Ford
- **Capacity/weight labeling** for specialized algorithms

### Visualization:
- **Interactive matplotlib** integration
- **Zoom, pan, save** capabilities
- **Color-coded legends** for different graph elements
- **Step-by-step result breakdown**

## 🤝 **Contributing:**
Contributions are welcome! Please feel free to submit issues, feature requests, or pull requests.

## 📄 **License:**
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 **Acknowledgments:**
- Built with NetworkX for robust graph algorithms
- Matplotlib for beautiful visualizations
- Tkinter for cross-platform GUI support

---
**Perfect for learning graph theory and network optimization algorithms! 📚✨**
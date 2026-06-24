# Network Optimization Algorithms 🚀

A comprehensive desktop application for learning and visualizing graph theory and network optimization algorithms. Built with Python, Tkinter, and NetworkX.

## ✨ Features

### 🎯 **Algorithms Implemented:**
- **Shortest Path:** Dijkstra, Bellman-Ford (with negative weights & cycles detection)
- **Maximum Flow:** Ford-Fulkerson (with capacity constraints)
- **Minimum Spanning Tree:** Prim, Kruskal
- **Graph Coloring:** Welsh-Powell
- **Transportation:** Nord-Ouest method

### 🎨 **Interactive Visualization:**
- **Real-time graph rendering** with matplotlib integration
- **Directed graphs** with arrows positioned at edge midpoints
- **Color-coded results** (paths, flows, spanning trees, colorations)
- **Dynamic network configuration** (1-100 nodes, 1-100% density)

### 🖥️ **Modern UI:**
- Clean, scrollable interface with entry fields
- Configuration panels for each algorithm
- Step-by-step result display
- Real-time validation and error handling

## 🛠️ **Tech Stack:**
- **Python 3.x** - Core language
- **Tkinter** - GUI framework
- **NetworkX** - Graph algorithms & data structures
- **Matplotlib** - Graph visualization
- **NumPy** - Mathematical computations

## 📋 **Requirements:**
- Python 3.7+
- NetworkX
- Matplotlib
- NumPy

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

## 📁 **Project Structure:**
```
app/
├── algorithms/          # Algorithm implementations
│   ├── dijkstra.py
│   ├── bellman_ford.py
│   ├── ford_fulkerson.py
│   ├── prim.py
│   ├── kruskal.py
│   ├── welsh_powell.py
│   └── nord_ouest.py
├── models/             # Data models
│   └── reseau.py       # Network/Graph model
├── views/              # UI components
│   ├── main_window.py
│   ├── graph_view.py   # Graph visualization
│   ├── theme.py        # UI theming
│   └── [algorithm]_view.py
├── services/           # Utility services
│   └── logger.py
└── main.py            # Application entry point
```

## 🎮 **How to Use:**

1. **Launch the application** - Run `python app/main.py`
2. **Configure your network** - Set number of nodes (1-100) and density (1-100%)
3. **Choose an algorithm** - Select from the main menu
4. **Set parameters** - Choose source/destination nodes
5. **Calculate & Visualize** - View results and graph visualization

## 🔬 **Algorithms Details:**

### **Shortest Path Algorithms:**
- **Dijkstra:** Finds shortest path in weighted graphs (non-negative weights)
- **Bellman-Ford:** Handles negative weights and detects negative cycles

### **Maximum Flow:**
- **Ford-Fulkerson:** Computes maximum flow in directed networks with capacity constraints

### **Minimum Spanning Tree:**
- **Prim:** Grows MST from a starting vertex
- **Kruskal:** Builds MST by sorting edges

### **Graph Coloring:**
- **Welsh-Powell:** Colors vertices with minimum number of colors

### **Transportation:**
- **Nord-Ouest:** Solves transportation problems using northwest corner rule

## 🎨 **Visualization Features:**

- **Directed Graphs:** Arrows at edge midpoints for Ford-Fulkerson & Bellman-Ford
- **Color Coding:** Different colors for paths, flows, and graph components
- **Interactive:** Zoom, pan, and navigate through complex networks
- **Real-time Updates:** Dynamic reconfiguration and immediate visualization

## 📚 **Educational Value:**

Perfect for:
- **Students** learning graph theory and algorithms
- **Researchers** prototyping network optimization solutions
- **Professionals** visualizing network problems
- **Educators** demonstrating algorithmic concepts

## 🤝 **Contributing:**

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## 📄 **License:**

This project is open source and available under the MIT License.

## 🙏 **Acknowledgments:**

Built with modern Python libraries and designed for educational purposes. Special thanks to the NetworkX and matplotlib communities.

---

**Made with ❤️ for the graph theory community** 🌐
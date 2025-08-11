# Ant Colony Optimization (ACO) for Traveling Salesman Problem

## 🐜 Project Overview

This project implements and compares two algorithms for solving the Traveling Salesman Problem (TSP):
1. **Cheapest Link Algorithm** - A simple greedy approach
2. **Ant Colony Optimization (ACO)** - A sophisticated metaheuristic inspired by ant behavior

## 🎯 Problem Statement

The Traveling Salesman Problem is a classic optimization problem where the goal is to find the shortest possible route that visits each city exactly once and returns to the starting city. This is an NP-hard problem, making it computationally challenging for large instances.

## 🏙️ Real-World Application

The project demonstrates both algorithms on a real-world scenario with 10 major US cities:
- San Francisco, CA
- Los Angeles, CA
- Chicago, IL
- New York, NY
- Houston, TX
- Phoenix, AZ
- Philadelphia, PA
- San Antonio, TX
- San Diego, CA
- Dallas, TX

## 📊 Results

| Algorithm | Tour Cost | Improvement |
|-----------|-----------|-------------|
| Cheapest Link | 9,869.77 km | - |
| ACO | 9,594.91 km | **275 km (2.8%)** |

The ACO algorithm successfully found a better solution, reducing the tour length by approximately 275 km.

## 🚀 Features

### Core Algorithms
- **Cheapest Link Algorithm**: Simple greedy approach with guaranteed solution
- **Ant Colony Optimization**: Bio-inspired metaheuristic with iterative improvement

### Visualization Suite
- **8 High-Quality Visualizations** (300 DPI)
- Geographic maps and tour comparisons
- Performance analysis and parameter sensitivity
- Algorithm flow diagrams and convergence plots

### Technical Implementation
- Haversine formula for accurate distance calculations
- Configurable ACO parameters (α, β, ρ, Q)
- Real geographic coordinates for US cities
- Comprehensive performance metrics

## 📁 Repository Structure

```
├── README.md                           # This file
├── TSP.ipynb                          # Main Jupyter notebook with algorithms
├── create_visualizations.py            # Script to generate all visualizations
├── ACO_Project_Blog.md                # Comprehensive blog post about the project
├── ACO_Visualizations/                # Directory containing all visualizations
│   ├── README.md                      # Visualization documentation
│   ├── 01_us_cities_map.png          # US cities geographic map
│   ├── 02_tour_comparison.png        # Side-by-side tour comparison
│   ├── 03_performance_comparison.png # Algorithm performance bar chart
│   ├── 04_distance_matrix_heatmap.png # Distance matrix visualization
│   ├── 05_aco_flow_diagram.png       # ACO algorithm flow diagram
│   ├── 06_parameter_sensitivity.png  # Parameter sensitivity analysis
│   ├── 07_algorithm_summary.png      # Algorithm comparison summary
│   └── 08_convergence_plot.png       # Convergence comparison
├── Algo Explanation.docx              # Algorithm explanation document
├── Analysis of Algorithm Report.pdf   # Detailed analysis report
├── CS566 Project Requirements (1).docx # Project requirements
├── project proposal (1).docx          # Project proposal
└── Project Report Sample.docx         # Sample project report
```

## 🛠️ Installation & Usage

### Prerequisites
```bash
pip install numpy matplotlib seaborn pandas
```

### Running the Algorithms
1. Open `TSP.ipynb` in Jupyter Notebook
2. Run all cells to see both algorithms in action
3. Compare results and performance

### Generating Visualizations
```bash
python create_visualizations.py
```
This will create all 8 visualizations in the `ACO_Visualizations/` directory.

## 🔬 ACO Algorithm Details

### Key Parameters
- **α (alpha)**: Controls pheromone importance (default: 1.0)
- **β (beta)**: Controls distance importance (default: 5.0)
- **ρ (rho)**: Pheromone evaporation rate (default: 0.1)
- **Q**: Pheromone deposit factor (default: 100.0)

### Algorithm Flow
1. **Initialize** pheromone levels on all edges
2. **Ant Construction**: Each ant builds a tour probabilistically
3. **Probability Calculation**: Based on pheromone and distance
4. **Pheromone Update**: Evaporation + deposition
5. **Iteration**: Repeat until convergence

## 📈 Performance Analysis

### Advantages of ACO
- **Global Search**: Can escape local optima
- **Adaptive**: Learns from previous solutions
- **Robust**: Works well on various problem sizes
- **Parallelizable**: Multiple ants work simultaneously

### Limitations
- **Parameter Sensitivity**: Performance depends on tuning
- **Computational Cost**: More expensive than greedy algorithms
- **No Guarantee**: Doesn't guarantee optimal solutions

## 🎓 Educational Value

This project serves as an excellent learning resource for:
- **Optimization Algorithms**: Understanding metaheuristics vs. greedy approaches
- **Bio-inspired Computing**: Learning from nature's problem-solving strategies
- **Algorithm Design**: Parameter tuning and performance analysis
- **Data Visualization**: Creating informative and professional charts

## 🔗 Related Resources

- [Blog Post](ACO_Project_Blog.md) - Comprehensive project analysis
- [Visualizations](ACO_Visualizations/) - Complete visualization suite
- [Algorithm Report](Analysis%20of%20Algorithm%20Report.pdf) - Detailed technical analysis

## 👥 Contributing

This is a CS566 course project. For questions or suggestions, please refer to the course materials or contact the course instructor.

## 📄 License

This project is created for educational purposes as part of the CS566 course curriculum.

---

## 🎯 Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/ShubhG7/ACO.git
   cd ACO
   ```

2. **Run the algorithms**
   ```bash
   jupyter notebook TSP.ipynb
   ```

3. **Generate visualizations**
   ```bash
   python create_visualizations.py
   ```

4. **Explore results**
   - Check the `ACO_Visualizations/` directory
   - Read the comprehensive blog post
   - Review the algorithm analysis

---

*Built with ❤️ for CS566: Analysis of Algorithms* 
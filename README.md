# 🐜 Ant Colony Optimization vs Brute-Force for TSP

This Java project visualizes and compares two algorithms for solving the **Traveling Salesman Problem (TSP)** on a 2D plane:

- **Brute-Force Method**: Exhaustively checks all possible paths to find the optimal route.
- **Ant Colony Optimization (ACO)**: A bio-inspired probabilistic algorithm where virtual ants explore paths and reinforce good ones using simulated pheromones.

The coordinates of cities are read from a file, and two visualization modes are supported:
- Displaying the shortest path found
- Visualizing the pheromone levels on the graph

The project uses the `StdDraw` library for rendering the graph, path, and pheromone trails. Key features include:
- Adjustable hyperparameters for ACO (e.g., alpha, beta, evaporation, pheromone levels)
- Timing and comparison of the two approaches
- Real-time drawing of the results on a 2D coordinate space

This simulation serves as a visual and algorithmic demonstration of how heuristic optimization can approximate complex solutions much faster than brute-force, especially as the number of nodes increases.

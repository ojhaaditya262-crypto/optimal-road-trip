# Optimal Road Trip Across the United States Using Genetic Algorithm

## Project Overview

This project focuses on finding an optimized driving route across the United States by visiting 50 major landmarks located in different states.

The project uses a **Genetic Algorithm (GA)**, an evolutionary optimization technique inspired by natural selection, to determine an efficient sequence in which all destinations should be visited while minimizing the total driving distance.

Instead of checking every possible combination of routes, the algorithm starts with randomly generated routes and gradually improves them through selection and mutation.

The project also uses Google Maps Distance Matrix API data to calculate distances and travel durations between locations and generates an interactive HTML map to visualize the optimized route.

## Project Objectives

- Find an optimized driving route connecting 50 major landmarks across the United States.
- Minimize the total distance travelled between all destinations.
- Implement a Genetic Algorithm to solve a variation of the Travelling Salesman Problem (TSP).
- Process and store geographical distance and travel duration data.
- Visualize the optimized route using Google Maps.
- Explore how population size and number of generations affect optimization performance.

## Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data processing and manipulation |
| NumPy | Numerical operations |
| Google Maps API | Retrieving road distance and travel duration |
| Google Maps JavaScript API | Route visualization |
| Random | Random population generation and mutations |
| itertools | Generating waypoint combinations |
| Jupyter Notebook | Development and experimentation |
| HTML | Displaying the optimized route |

## Dataset Description

The project uses a dataset named `my-waypoints-dist-dur.tsv`.

It contains information about the driving distance and estimated travel duration between pairs of geographical locations.

**Dataset details:**

- Total unique locations: 50
- Total location pairs: 1,225
- File format: TSV (Tab-Separated Values)
- Distance unit: Meters
- Duration unit: Seconds

### Dataset Columns

| Column | Description |
|---|---|
| waypoint1 | First geographical location |
| waypoint2 | Second geographical location |
| distance_m | Driving distance between locations in meters |
| duration_s | Estimated driving duration in seconds |

The dataset contains all possible pairs of the 50 selected destinations:

\[
\frac{50(50-1)}{2}=1225
\]

The precomputed dataset allows the algorithm to calculate route fitness without repeatedly requesting information from the Google Maps API.

## Methodology

The project follows a Genetic Algorithm approach to optimize the driving route.

### 1. Data Collection and Preparation

The project initially defines 50 landmarks across the United States.

The Google Maps Distance Matrix API is used to retrieve the driving distance and estimated travel duration between every pair of destinations.

The collected information is stored in a TSV file for reuse.

If the dataset already exists, the program loads the saved information instead of making new API requests.

### 2. Initial Population Generation

The Genetic Algorithm begins by generating a population of randomly ordered routes.

Each route represents one possible sequence for visiting all 50 destinations.

The initial population size is set to:

- Population Size: 100
- Number of Generations: 5,000

### 3. Fitness Function

The fitness function calculates the total driving distance of a particular route.

It adds the distances between consecutive destinations, including the return journey from the final destination to the starting destination.

\[
Fitness(R)=\sum_{i=0}^{n-1}d(R_{i-1},R_i)
\]

Where:

- \(R\) represents a particular route.
- \(d\) represents the driving distance between two locations.
- \(n\) represents the total number of destinations.

A lower fitness value indicates a shorter and more efficient route.

### 4. Selection

The algorithm evaluates the fitness of all routes and selects the top 10% routes with the shortest total distances.

These selected routes become the parents for generating the next population.

### 5. Mutation

The project uses two mutation techniques to introduce variations into existing routes.

**Point Mutation:**

Two randomly selected destinations exchange their positions in the route.

**Shuffle Mutation:**

A randomly selected section of the route is removed and inserted at another position.

These operations help the algorithm explore different route combinations and potentially discover shorter routes.

### 6. Population Evolution

For each selected parent route, the algorithm generates:

- 1 unchanged copy of the original route.
- 2 offspring using point mutation.
- 7 offspring using shuffle mutation.

This produces a new population of 100 routes in each generation.

The process continues for 5,000 generations, with the objective of continuously improving the shortest route.

### 7. Route Visualization

Whenever the algorithm discovers a shorter route, it can generate an HTML file containing the updated route.

The Google Maps JavaScript API is used to visualize the destinations and driving directions.

The route visualization divides the destinations into smaller groups because of Google Maps waypoint limitations.

## Project Workflow

1. Define 50 geographical destinations.
2. Collect or load driving distance and duration information.
3. Generate an initial population of random routes.
4. Calculate the fitness of every route.
5. Select the top 10% shortest routes.
6. Apply mutation techniques to generate new routes.
7. Repeat the process for 5,000 generations.
8. Identify the best route discovered.
9. Generate an HTML file for route visualization.

## Project Structure

```text
Optimal-Road-Trip-Optimization/
│
├── Computing the optimal road trip across the U.S..ipynb
│
├── OptimalRoadTrip.py
│
├── my-waypoints-dist-dur.tsv
│
├── Output.html
│
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Optimal-Road-Trip-Optimization
```

### 3. Install Required Libraries

```bash
pip install pandas numpy googlemaps
```

### 4. Google Maps API Configuration

The project uses the Google Maps Distance Matrix API for collecting driving distances and travel durations.

If you already have the provided TSV dataset, you can run the optimization without making new API requests.

To collect fresh distance information:

1. Create a Google Cloud project.
2. Enable the required Google Maps API services.
3. Generate an API key.
4. Add the API key to the Python script.

```python
GOOGLE_MAPS_API_KEY = "YOUR_API_KEY"
```

**Important:** Never upload your actual API key to a public GitHub repository. Use environment variables or a `.env` file to protect it.

### 5. Run the Project

```bash
python OptimalRoadTrip.py
```

Alternatively, open the Jupyter Notebook:

```bash
jupyter notebook
```

Then execute the notebook cells.

## Algorithm Parameters

The project allows experimentation with the following parameters:

| Parameter | Default Value | Description |
|---|---:|---|
| Generations | 5,000 | Number of optimization iterations |
| Population Size | 100 | Number of routes in each generation |
| Selection Rate | 10% | Percentage of best routes selected |
| Point Mutations | 1–3 | Number of random position swaps |
| Shuffle Mutation | 1 | Number of shuffle operations per offspring |

These parameters can be modified to study their influence on route optimization.

## Expected Output

After execution, the program:

- Displays the best route discovered during the optimization process.
- Calculates the total driving distance of the route.
- Tracks improvements across generations.
- Generates HTML files when shorter routes are discovered.
- Provides a Google Maps-based visualization of the optimized route.

**Note:** The Genetic Algorithm searches for a good solution but does not guarantee the mathematically shortest possible route.

## Key Learning Outcomes

Through this project, the following concepts and skills are demonstrated:

- Understanding and implementation of Genetic Algorithms.
- Solving optimization problems using evolutionary computation.
- Understanding the Travelling Salesman Problem.
- Data collection using external APIs.
- Data cleaning, processing, and manipulation using Pandas.
- Working with geographical distance and travel duration data.
- Implementing selection and mutation techniques.
- Understanding population-based optimization.
- Visualizing geographical routes using Google Maps.
- Experimenting with algorithm parameters and evaluating optimization performance.

## Future Improvements

- Compare Genetic Algorithm results with other optimization techniques.
- Introduce crossover operations to improve genetic diversity.
- Add convergence plots to track improvements across generations.
- Compare route distance and estimated travel duration.
- Develop an interactive dashboard using Streamlit.
- Allow users to enter their own destinations.
- Add support for different transportation modes.
- Implement more advanced optimization methods such as Simulated Annealing.

## Acknowledgements and References

This project is based on the original work:

**Randal S. Olson:** Computing the Optimal Road Trip Across the U.S.

Original article:
http://www.randalolson.com/2015/03/08/computing-the-optimal-road-trip-across-the-u-s/

Original instructional notebook:
https://github.com/rhiever/Data-Analysis-and-Machine-Learning-Projects

Modified Python implementation by Andrew Liesinger:
https://github.com/AndrewLiesinger

Please refer to the original repository for licensing and usage terms.

---

**Project Category:** Data Science | Python | Optimization | Machine Learning

**Core Algorithm:** Genetic Algorithm

**Problem Type:** Travelling Salesman Problem (TSP)

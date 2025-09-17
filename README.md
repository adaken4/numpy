# Piscine AI NumPy Practical Exercises Project

## Overview

This project is dedicated to mastering the practical usage of NumPy, a fundamental Python library widely used for numerical computing, data analysis, and scientific computing. It covers essential NumPy concepts such as creating, slicing, and manipulating arrays while preparing for real-world data science and machine learning tasks. The exercises start from environment setup and basic array operations, progressing to more advanced concepts like broadcasting, handling missing data, and analyzing real datasets.

## Objectives

- Understand the basics of NumPy arrays and data types.
- Learn array creation including zeros, random values, and sequences.
- Master array indexing, slicing, and reshaping techniques.
- Perform statistical computations on numerical data.
- Handle missing data using NumPy functions.
- Perform array broadcasting and efficient computations without loops.
- Analyze real datasets with NumPy, such as the red wine quality dataset.
- Apply combinatorial logic to solve complex problems without explicit loops.

## Technologies and Tools

- Python 3.8 or above (suggested for the virtual environment)
- NumPy (latest stable version recommended, 1.18.1 used in exercises)
- Jupyter Notebook or JupyterLab for interactive code execution

## Project Structure

- `ex00`: Environment setup and basic library installation.
- Exercise notebooks or Python scripts for each numbered exercise (0 to 9).
- Data files:
  - Red Wine Quality dataset (`winequality-red.csv`)
  - Football model forecasts (`model_forecasts.txt`)

## Exercise Highlights

### Exercise 0: Environment Setup

- Create a Python 3.8 virtual environment.
- Install NumPy and Jupyter.
- Launch a Jupyter Notebook on port 8891.
- Practice basic notebook operations and output formatting.

### Exercise 1: Creating a NumPy Array

- Create arrays containing mixed Python data types.
- Iterate and print the type of each element.

### Exercise 2: Arrays of Zeros

- Generate a zero-filled array of 300 elements.
- Reshape to a 3x100 matrix.

### Exercise 3: Array Slicing and Indexing

- Create ordered integer arrays.
- Extract odd and reversed even values without loops.
- Modify elements based on slicing.

### Exercise 4: Random Data Generation

- Set random seed for reproducibility.
- Generate arrays following uniform and normal distributions.
- Create arrays of various dimensions and value ranges.

### Exercise 5: Concatenation and Reshaping

- Create sequential integer arrays.
- Concatenate and reshape arrays to specified forms.

### Exercise 6: Broadcasting and Advanced Slicing

- Create 9x9 arrays with complex slicing patterns.
- Utilize broadcasting to perform matrix operations without loops.

### Exercise 7: Handling Missing Data (NaN)

- Simulate datasets with missing values.
- Use `np.where` to fill missing data conditionally without loops.

### Exercise 8: Real Data Analysis (Wine dataset)

- Load and optimize dataset with `genfromtxt`.
- Perform slicing, condition checks, and statistics.
- Calculate percentiles and conditional means.
- Analyze wine quality based on features such as sulphates.

### Exercise 9: Football Tournament Matching

- Use permutations to identify interesting matchup pairs.
- Minimize sum of squared score differences.
- Avoid loops using libraries like `itertools`.

## How to Use

1. Clone this repository:  
   `git clone https://learn.zone01kisumu.ke/git/kada/numpy.git`
2. Create and activate the virtual environment for Python 3.8.
3. Install dependencies:  
   `pip install -r requirements.txt`
4. Launch Jupyter Notebook or JupyterLab on port 8891:  
   `jupyter notebook --port=8891`  
   or  
   `jupyter lab --port=8891`
5. Open and run notebooks corresponding to each exercise (`Notebook_ex00`, etc.).
6. Follow instructions within each notebook to complete the exercises.

## Resources

- [NumPy Documentation](https://numpy.org/doc/)
- [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/)
- [Jupyter Notebook Official Site](https://jupyter.org/)
- [Conda Documentation](https://docs.conda.io/)

This project is ideal for data science learners aiming to strengthen their understanding of NumPy and prepare for tasks involving numerical datasets and scientific computation with Python.

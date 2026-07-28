# MiniSparkRDD

## Overview
MiniSparkRDD is a Python-based implementation that demonstrates the basic concepts of Spark's Resilient Distributed Dataset (RDD). The project performs data loading, transformation, and processing operations using a simple project structure.

This project is intended for learning and understanding distributed data processing concepts inspired by Apache Spark.

## Features
- Load data from files
- Perform RDD-like transformations
- Execute actions on processed data
- Modular source code organization
- Easy to understand and extend

## Project Structure

```
MiniSparkRDD/
│
├── Data/              # Input dataset files
├── src/               # Source code modules
├── main.py            # Main program entry point
└── README.md          # Project documentation
```

## Requirements

- Python 3.8 or above

## Installation

1. Clone the repository

```bash
git clone https://github.com/your-username/MiniSparkRDD.git
```

2. Navigate to the project directory

```bash
cd MiniSparkRDD
```

3. Install required packages (if applicable)

```bash
pip install -r requirements.txt
```

## Running the Project

Execute the main program using:

```bash
python main.py
```

## Folder Description

### Data/
Contains the input datasets used for processing.

### src/
Contains Python modules implementing the core logic such as:
- Data loading
- Transformations
- Processing functions
- Utility functions

### main.py
The entry point of the application that initializes and executes the data processing workflow.

## Example Workflow

1. Read input data from the **Data** folder.
2. Apply RDD-like transformations.
3. Perform actions such as filtering, mapping, or aggregation.
4. Display or save the processed results.

## Technologies Used

- Python
- File Handling
- RDD Concepts
- Data Processing

## Future Enhancements

- Add more Spark-like transformations
- Support larger datasets
- Parallel data processing
- Data visualization
- Performance optimization

## Author

**Yoonus Jiyaad**

## License

This project is developed for educational and learning purposes.

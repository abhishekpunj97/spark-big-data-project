# Spark Big Data Project

This project contains scripts and data for analyzing movie ratings using Apache Spark.

## Structure

- `ratings-counter.py`: Python script to count movie ratings using Spark.
- `ml-100k/`: MovieLens 100K dataset and related files.

## Setup

1. Ensure Python 3.10 is installed.
2. Create a virtual environment:
   ```sh
   python3.10 -m venv .venv
   source .venv/bin/activate
   ```
3. Install dependencies (if any):
   ```sh
   pip install -r requirements.txt
   ```
4. Run the script:
   ```sh
   spark-submit ratings-counter.py
   ```

## Data

The `ml-100k` folder contains the MovieLens 100K dataset files used for analysis.

## License

Specify your license here.

# Bikeshare Data Exploration

A Python console application for exploring bikeshare usage statistics in Chicago, New York City, and Washington. The project prompts the user to choose a city, month, and day, then displays travel time, station, trip duration, and user demographic statistics.

## Project Files as below

- `bikeshare.py` — main application script
- `chicago.csv` — Chicago bikeshare dataset (expected)
- `new_york_city.csv` — New York City bikeshare dataset (expected)
- `washington.csv` — Washington bikeshare dataset (expected)

> Note: The CSV dataset files are not included in this repository by default. Download them from the original data source or the Udacity bikeshare project resources and place them in the project folder.

## Requirements of python as below

- Python 3.8 or higher
- `pandas`
- `numpy`

Install dependencies with:

```bash
pip install pandas numpy
```

## Usage

Run the application from the project folder:

```bash
python bikeshare.py
```

Follow the prompts to select:

1. City: `chicago`, `new york city`, or `washington`
2. Month: `all`, `january`, `february`, `march`, `april`, `may`, or `june`
3. Day: `all`, `monday`, `tuesday`, `wednesday`, `thursday`, `friday`, `saturday`, or `sunday`

The program will then calculate and display:

- Most frequent travel times
- Most popular stations and trips
- Total and average trip duration
- User type counts and demographic statistics

## Project Status

This repository currently holds a starter implementation of the Udacity Bikeshare project.

- `bikeshare.py` defines the data analysis function structure but has placeholder sections that still need to be completed.
- The application flow is in place, including the main loop and user prompt structure.
- Required dataset files are expected to be present in the working directory but are not included in the repository.
- The current script does not yet perform actual data loading, filtering, or display of calculated results.

Next steps for this project:

1. implement the missing logic inside `get_filters`, `load_data`, and the analysis functions
2. validate user input and handle invalid city/month/day entries
3. ensure the program can read CSV files and apply month/day filters correctly
4. add a raw data preview option or more detailed output formatting

## Contribution

If you want to improve this project:

- complete the missing sections in `bikeshare.py`
- add error handling for invalid user entries
- include automatic dataset download or dataset validation
- add unit tests for data processing functions

## Credits

Based on the Udacity Data Analyst Nanodegree Bikeshare project.

## Date created

May 3, 2026
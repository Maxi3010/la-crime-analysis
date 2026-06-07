# Los Angeles Crime Analysis

A small data exploration project analyzing crime incidents in Los Angeles with Python and a Jupyter notebook. The goal is to practice data cleaning, exploratory analysis, and clear communication of findings from a public-safety dataset.

## Project Status

This is a learning project. It is useful for showing basic data-analysis workflow, but it should be presented as an exploratory notebook rather than a production analytics system.

## Tech Stack

- Python
- pandas
- numpy
- matplotlib
- seaborn
- Jupyter Notebook

## Features

- Loads and inspects a modified LAPD crime dataset
- Cleans time and victim-age fields
- Identifies the hour with the highest crime frequency
- Finds the area with the most night crimes from 10 PM to 3:59 AM
- Groups victims into age ranges and calculates distributions
- Documents the process in a notebook

## Key Results

- Peak crime hour: 12 (noon)
- Night crime hotspot: Central
- Victim age groups analyzed: 0-17, 18-25, 26-34, 35-44, 45-54, 55-64, and 65+

## Project Structure

```text
.
|-- la-crime-analysis/
|   `-- data/
|       `-- notebooks/
|           `-- analysis.ipynb
|-- requirements.txt
`-- README.md
```

## How to Run

```bash
git clone https://github.com/Maxi3010/la-crime-analysis.git
cd la-crime-analysis
python -m venv .venv
python -m pip install -r requirements.txt
jupyter notebook
```

Open `la-crime-analysis/data/notebooks/analysis.ipynb` and run the notebook cells.

## Learning Focus

- Cleaning and transforming time-based fields
- Filtering invalid values before analysis
- Using `value_counts()` and `idxmax()` for quick insights
- Creating simple visual summaries
- Structuring a small reproducible data project

## License

No license file has been added yet.

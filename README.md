<<<<<<< HEAD
# Visualizations with Python

In this repository we will have a look at visualizations with Python.
=======
[![Shipping files](https://github.com/neuefische/ds-visualisation/actions/workflows/workflow-03.yml/badge.svg?branch=main&event=workflow_dispatch)](https://github.com/neuefische/ds-visualisation/actions/workflows/workflow-03.yml)

# Data Visualization with Python
>>>>>>> 6c4f2ce (update readme)

This repository provides a comprehensive introduction to data visualization in Python, covering the essential libraries and best practices for creating effective visual representations of data.

## 🎯 Learning Goals

<<<<<<< HEAD
We created a SQL Database that contains the data. In the [Fetching_the_data](3_Fetching_the_data.ipynb) notebook you will see how to fetch the data and save it in a csv file.
=======
By the end of this module, you will be able to:
>>>>>>> 6c4f2ce (update readme)

- **Understand visualization fundamentals**: Differentiate between exploratory and explanatory visualizations and know when to use each approach
- **Master multiple plotting libraries**: Create visualizations using Matplotlib, Seaborn, and Plotly with confidence
- **Apply best practices**: Design clear, accessible, and impactful visualizations that effectively communicate insights
- **Work with real data**: Fetch data from databases and prepare it for visualization
- **Choose appropriate chart types**: Select the right visualization method for different data types and analytical questions
- **Customize and style plots**: Enhance visualizations with proper labels, colors, annotations, and formatting

<<<<<<< HEAD
Your task for today is to create specific plots which meet the requirements of your stakeholder. You will find an extensive description of the task in the [Visualization_exercise](4_Visualization_exercise.ipynb) notebook.
=======
## 📂 Repository Structure
>>>>>>> 6c4f2ce (update readme)

```
├── 1_Fetching_the_data.ipynb           # Connecting to SQL database and data extraction
├── 2_Visualisation_Exercise.ipynb      # Hands-on visualization tasks with Kaggle data
├── plotting_intro.ipynb                # Comprehensive guide to Matplotlib, Seaborn, and Plotly
├── exploratory_vs_explanatory_viz.md   # Theory: Understanding different visualization purposes
├── data/
│   └── penguins_clean.csv             # Sample dataset for practice
├── images/                             # Supporting images and outputs
├── kaggle_survey_2020_methodology.pdf  # Kaggle survey documentation
├── kaggle_survey_2020_answer_choices.pdf
└── requirements.txt                    # Python dependencies
```

## 📊 Datasets

### Kaggle Survey 2020

The primary dataset comes from the 2020 Kaggle survey, containing insights about data science professionals worldwide. We use a subset of this data to create meaningful visualizations.

- **Source**: SQL Database (connection details in notebook 1)
- **Documentation**: See PDF files in the repository for survey methodology and answer choices

### Palmer Penguins

A supplementary dataset used for learning basic visualization techniques.

- **Location**: `data/penguins_clean.csv`
- **Purpose**: Practice exercises and examples

## 🚀 Getting Started

Follow the notebooks in order for the best learning experience:

1. **[1_Fetching_the_data.ipynb](1_Fetching_the_data.ipynb)** - Learn how to connect to a SQL database, query data, and save it as CSV
2. **[plotting_intro.ipynb](plotting_intro.ipynb)** - Comprehensive introduction to the three main plotting libraries with hands-on examples
3. **[exploratory_vs_explanatory_viz.md](exploratory_vs_explanatory_viz.md)** - Read about the theory and best practices for different visualization contexts
4. **[2_Visualisation_Exercise.ipynb](2_Visualisation_Exercise.ipynb)** - Apply your skills to create stakeholder-ready visualizations

## 📝 Main Task

Create specific visualizations that meet stakeholder requirements using the Kaggle survey data. You'll practice creating plots with all three libraries:

- **Matplotlib**: For fine-grained control and publication-quality static plots
- **Seaborn**: For statistical visualizations with beautiful default styles
- **Plotly**: For interactive, web-ready visualizations

See the [Visualisation_Exercise notebook](2_Visualisation_Exercise.ipynb) for detailed requirements.

## Set up your Environment
<<<<<<< HEAD
This repo contains a requirements.txt file with a list of all the packages and dependencies you will need. Before you can start with Plotly in JupyterLab you have to install node.js (if you haven't done it before).
=======

This repo contains a requirements.txt file with a list of all the packages and dependencies you will need. Before you install the virtual environment. Before you can start with plotly in Jupyter Lab you have to install node.js (if you haven't done it before).

>>>>>>> 6c4f2ce (update readme)
- Check **Node version**  by run the following commands:
  ```sh
  node -v
  ```

  If you haven't installed it yet, begin at `step_1`. Otherwise, proceed to `step_2`.

### **`macOS`** type the following commands :

- `Step_1:` Update Homebrew and install Node by following commands:

  ```sh
  brew update
  brew install node
  ```
- `Step_2:` Install the virtual environment and the required packages by following commands:

  ```BASH
  pyenv local 3.11.3
  python -m venv .venv
  source .venv/bin/activate
  pip install --upgrade pip
  pip install -r requirements.txt
  ```

### **`WindowsOS`** type the following commands :

- `Step_1:` Update Chocolatey and install Node by following commands:

  ```sh
  choco upgrade chocolatey
  choco install nodejs
  ```
- `Step_2:` Install the virtual environment and the required packages by following commands.

  For `PowerShell` CLI :

  ```PowerShell
  pyenv local 3.11.3
  python -m venv .venv
  .venv\Scripts\Activate.ps1
  python -m pip install --upgrade pip
  pip install -r requirements.txt
  ```

  For `Git-Bash` CLI :

  ```
  pyenv local 3.11.3
  python -m venv .venv
  source .venv/Scripts/activate
  python -m pip install --upgrade pip
  pip install -r requirements.txt
  ```

## 🎓 Learning Outcomes

After completing this module, you will:

- Be proficient in using Matplotlib, Seaborn, and Plotly for various visualization needs
- Understand when to use exploratory vs. explanatory visualizations
- Know how to select appropriate chart types for different data and audiences
- Be able to create professional, publication-quality visualizations
- Have practical experience working with real-world survey data
- Understand data visualization best practices and accessibility considerations

## 📚 Additional Resources

- **Matplotlib documentation**: [matplotlib.org](https://matplotlib.org/)
- **Seaborn documentation**: [seaborn.pydata.org](https://seaborn.pydata.org/)
- **Plotly documentation**: [plotly.com/python](https://plotly.com/python/)

## 💡 Tips for Success

- Start with exploratory visualizations to understand your data
- Iterate on your designs - the first plot is rarely the best
- Consider your audience when choosing visualization types
- Always label axes, add titles, and include units where appropriate
- Test your visualizations with others to ensure clarity

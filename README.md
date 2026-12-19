# Applied Statistics

This project uses Python to explore how petal length and width vary across three Iris species and how closely the two measurements are related.<br>
It is the final assessment for the Applied Statistics module of the Higher Diploma in Science in Computing for Data Analytics at ATU Galway-Mayo (2026–2027).

## 1. Getting started

### 1.1 Requirements

The notebook was developed with Python 3.12.7. You can run it in Jupyter Notebook or in VS Code with the Python and Jupyter extensions.

The project lists these packages in [requirements.txt](requirements.txt).

| Package | Purpose |
| --- | --- |
| NumPy | Numerical calculations |
| pandas | Data preparation and results tables |
| SciPy ≥ 1.16.0 | Statistical tests and linear regression |
| Matplotlib | Histograms, scatter plots and Q-Q plots |
| seaborn | Strip plots and box plots |
| scikit-learn | Access to the Iris dataset |
| Jinja2 | Formatting pandas results tables for display |

### 1.2 Running the notebook

1. Clone the repository and enter the project directory.

   ```sh
   git clone https://github.com/irenecelebrin/applied-statistics.git
   cd applied-statistics
   ```

2. Create and activate a virtual environment using the commands for your system.

   **Windows (PowerShell)**

   ```powershell
   py -3.12 -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   **macOS or Linux (Bash or Zsh)**

   ```sh
   python3.12 -m venv .venv
   source .venv/bin/activate
   ```

3. Install the project dependencies and Jupyter Notebook. The latter is installed separately because it is absent from `requirements.txt`.

   ```sh
   python -m pip install -r requirements.txt
   python -m pip install notebook
   ```

4. Launch the notebook from the activated environment.

   ```sh
   python -m notebook problems.ipynb
   ```

   If you prefer VS Code, open the project folder, open `problems.ipynb` and select the `.venv` Python environment as the notebook kernel.

5. Select **Run All** to execute the cells in order. Later sections reuse variables created in earlier cells.

## 2. About the notebook

[Open the notebook](problems.ipynb) to explore measurements from 150 flowers across three species, *setosa*, *versicolor* and *virginica*. The notebook loads the Iris dataset directly from scikit-learn, so no separate download is needed.

### 2.1 Exploring petal length distribution

Histograms and summary statistics show how petal length varies across the full dataset and within each species. Q-Q plots and the Shapiro–Wilk test assess how closely each distribution follows a normal distribution.

### 2.2 Correlation between petal length and petal width

Pearson’s correlation coefficient measures the strength and direction of the linear relationship between petal length and width. Scatter plots and fitted regression lines show how the relationship changes when each species is analysed separately.

### 2.3 Comparing species using t-tests

Strip plots show individual petal measurements for each species. Welch’s independent-samples t-tests compare mean petal length and mean petal width separately for each pair of species.

### 2.4 Comparing species using ANOVA

Box plots and tests for normality and equal variances help assess the assumptions of one-way ANOVA. The notebook compares standard and Welch’s ANOVA to investigate whether the three species have different means for either measurement.

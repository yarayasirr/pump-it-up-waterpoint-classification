# Pump It Up: Data Mining the Water Table

## Project Overview

This project focuses on predicting the operational condition of waterpoints in Tanzania using Machine Learning.

The project was developed as part of the **ECE5406 – Introduction to Data Mining** course at the Arab Academy for Science, Technology and Maritime Transport.

The objective is to classify waterpoints into three categories based on their operational status:

- **Functional:** The waterpoint is operational and requires no repairs.
- **Functional Needs Repair:** The waterpoint is operational but requires repairs.
- **Non Functional:** The waterpoint is not operational.

The project is based on the [Pump It Up: Data Mining the Water Table](https://www.drivendata.org/competitions/7/pump-it-up-data-mining-the-water-table/) competition hosted on DrivenData.

## Competition Performance

| Metric | Result |
|---|---|
| Competition | Pump It Up: Data Mining the Water Table |
| Platform | DrivenData |
| Classification Type | Multiclass Classification |
| Number of Classes | 3 |
| Competition Score | **0.8321** |
| Leaderboard Position | **Top 10** |

## Dataset Description

The dataset contains information about waterpoints across Tanzania, including:

- Geographic information (latitude, longitude, region, basin).
- Waterpoint characteristics.
- Construction information.
- Water source and quality.
- Management and installation information.
- Population and water availability.

The target variable is `status_group`, which represents the operational condition of each waterpoint.

## Project Workflow

The project follows a complete Machine Learning workflow:

1. **Exploratory Data Analysis (EDA)**
   - Understanding dataset structure and distributions.
   - Identifying missing values.
   - Analyzing categorical and numerical features.
   - Visualizing relationships between features and target classes.

2. **Data Preprocessing**
   - Handling missing values.
   - Encoding categorical variables.
   - Preparing numerical features.
   - Cleaning and transforming the dataset.

3. **Feature Engineering**
   - Exploring relevant features.
   - Creating alternative feature sets for model experiments.

4. **Model Development**
   - Training and evaluating multiple Machine Learning models.
   - Experimenting with different parameters and feature combinations.
   - Comparing model performance.

5. **Competition Submission**
   - Generating predictions for the test dataset.
   - Preparing the required CSV submission file.
   - Evaluating performance using the official DrivenData leaderboard.

## Results

The final competition submission achieved a score of **0.8321**, placing the team among the **Top 10 teams** in the competition.

Detailed model comparisons, experimental results, and visualizations are available in the notebooks and project report.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

*The technology list should be adjusted to reflect the actual libraries used in the implementation.*

## Repository Structure

```text
├── notebooks/       # Data exploration and experiments
├── src/             # Reusable Python scripts
├── results/         # Experimental results and figures
├── submissions/     # Competition submission files
├── paper/           # Academic project report
├── requirements.txt
└── README.md
```

## Running the Project

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/pump-it-up-waterpoint-classification.git
```

2. Navigate to the project directory:

```bash
cd pump-it-up-waterpoint-classification
```

3. Create a virtual environment:

```bash
python -m venv venv
```

4. Activate the environment:

```bash
# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

5. Install dependencies:

```bash
pip install -r requirements.txt
```

6. Open the notebooks:

```bash
jupyter notebook
```

## Competition Reference

[Pump It Up: Data Mining the Water Table – DrivenData](https://www.drivendata.org/competitions/7/pump-it-up-data-mining-the-water-table/)

## Academic Context

**Course:** ECE5406 – Introduction to Data Mining  
**Institution:** Arab Academy for Science, Technology and Maritime Transport

**Project Type:** Machine Learning Classification Project

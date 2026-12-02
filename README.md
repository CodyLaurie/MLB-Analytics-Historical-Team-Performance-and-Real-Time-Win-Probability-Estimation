
# MLB Analytics: Historical Team Performance and Real-Time Win Probability Estimation

## Project Overview

This project applies Big Data analytics and machine learning to investigate success in Major League Baseball (MLB) at both the season and individual game levels.

Using historical team statistics and play-by-play records, the project identifies statistical characteristics associated with team success and estimates dynamic in-game win probabilities. Apache Spark is used for large-scale data processing, feature engineering, model training, evaluation, and streaming inference.

The project was developed as part of COMP 644: Big Data.

## Project Objectives

- Identify team-level statistical characteristics associated with winning percentage.
- Develop an interpretable historical team-performance model.
- Estimate home-team win probability from individual game states.
- Evaluate predictive performance and probability calibration on held-out seasons.
- Integrate machine learning inference into Spark Structured Streaming.
- Verify consistency between offline and streaming predictions.

## Datasets

### Lahman Baseball Database

Source: https://sabr.org/lahman-database/

The Lahman dataset contains historical baseball statistics, including team performance, batting, pitching, and season outcomes.

- Original observations: 3,614
- Original variables: 60
- Final modeling observations: 1,970
- Selected features: 9
- Modeling period: 1947–2025
- Target variable: Team winning percentage

### Retrosheet

Source: https://www.retrosheet.org/

Retrosheet provides historical baseball play-by-play records used to reconstruct individual game states and outcomes.

- Original events: 16,756,076
- Original variables: 177
- Final modeling observations: 2,947,355
- Retained games: 37,607
- Modeling period: 2010–2025
- Original features: 7
- Engineered interaction features: 5
- Target variable: Home-team victory

The original play-by-play CSV file is approximately 8.63 GB.

## Technologies

- Python
- Apache Spark
- PySpark
- Spark MLlib
- Spark Structured Streaming
- Pandas
- NumPy
- Matplotlib
- Google Colab
- Google Drive
- LaTeX

## Methodology

### Historical Team Performance

Multiple linear regression is used to examine the relationship between team-season statistics and winning percentage.

The model incorporates nine predictors:

1. Runs scored per game
2. Home runs per game
3. Batting walks per game
4. Batting strikeouts per game
5. Stolen bases per game
6. Runs allowed per game
7. Earned run average
8. Pitching strikeouts per game
9. Pitching walks per game

Standardized regression coefficients are used to evaluate the relative magnitude and direction of statistical associations.

### Dynamic Win Probability

An interaction-enhanced logistic regression model estimates the probability that the home team will win based on the current game state.

The seven fundamental input features are:

1. Inning
2. Batting side
3. Number of outs
4. Score differential
5. First-base occupancy
6. Second-base occupancy
7. Third-base occupancy

Five additional interaction features represent relationships between score differential, game progression, batting side, base occupancy, and outs.

### Streaming Architecture

The trained win-probability model is integrated into Spark Structured Streaming through historical event replay.

The streaming pipeline consists of:

1. Historical Retrosheet event extraction
2. Sequential event replay
3. Spark Structured Streaming ingestion
4. Post-play game-state reconstruction
5. Interaction feature generation
6. Win-probability inference
7. Persistent prediction storage
8. Dynamic probability visualization

Terminal game events are handled separately and display observed outcomes rather than additional model predictions.

## Dataset Partitioning

All modeling experiments use chronological dataset partitions to preserve temporal consistency.

### Lahman

| Partition | Seasons | Observations |
|---|---|---:|
| Training | 1947–2018 | 1,760 |
| Validation | 2019–2022 | 120 |
| Testing | 2023–2025 | 90 |

### Retrosheet

| Partition | Seasons | Games | Game States |
|---|---|---:|---:|
| Training | 2010–2020 | 25,402 | 2,003,219 |
| Validation | 2021–2022 | 4,799 | 371,498 |
| Testing | 2023–2025 | 7,406 | 572,638 |

Individual games are not shared across dataset partitions.

## Experimental Results

### Historical Team Performance

| Metric | Constant Baseline | Linear Regression |
|---|---:|---:|
| R² | 0.000000 | 0.874652 |
| RMSE | 0.075579 | 0.026758 |
| MAE | 0.057625 | 0.021537 |

The regression model reduced RMSE by 64.60% and MAE by 62.63% relative to the constant baseline.

Runs scored and runs allowed per game exhibited the strongest standardized associations with team winning percentage.

### Dynamic Win Probability

| Metric | Constant Baseline | Logistic Regression |
|---|---:|---:|
| ROC-AUC | 0.500000 | 0.848665 |
| Log Loss | 0.692903 | 0.471077 |
| Brier Score | 0.249878 | 0.158088 |
| Expected Calibration Error | N/A | 0.009192 |

The selected model reduced log loss by 32.01% and Brier score by 36.73% relative to the constant baseline.

The model achieved an expected calibration error of approximately 0.92 percentage points using ten probability bins.

### Streaming Validation

| Validation Metric | Result |
|---|---:|
| Complete games evaluated | 4 |
| Processed micro-batches | 39 |
| Processed events | 374 |
| Verified predictions | 370 |
| Correct terminal outcomes | 4 |
| Duplicate events | 0 |
| Missing predictions | 0 |
| Feature mismatches | 0 |
| Maximum probability difference | 0.0 |

All streamed predictions matched their corresponding offline predictions exactly across the four evaluated games.

## Repository Structure

```text
Baseball data/
├── Big Data.ipynb
├── lahman_team_season.csv
├── plays.csv
├── models/
│   ├── lahman_regression_v1/
│   └── retrosheet_interaction_v1/
├── src/
│   └── win_probability.py
└── outputs/
    ├── lahman/
    ├── retrosheet/
    ├── streaming_test/
    └── summary/
```

The notebook contains the complete data processing, modeling, evaluation, and streaming implementation.

Large datasets may need to be downloaded separately from their original sources.

## Installation and Usage

The project was developed and executed in Google Colab using Google Drive for persistent storage.

### Install Dependencies

```bash
pip install pyspark pandas numpy matplotlib
```

### Configure Data Storage

Download the required datasets and organize them according to the project directory structure.

Mount Google Drive in Google Colab:

```python
from google.colab import drive

drive.mount("/content/drive")
```

Configure the project directory:

```python
PROJECT_ROOT = "/content/drive/MyDrive/Baseball data"
```

Update the notebook paths as necessary for your environment.

### Run the Project

Open the project notebook in Google Colab and execute the cells sequentially.

The notebook performs:

- Data ingestion and validation
- Data cleaning and exploratory analysis
- Feature engineering
- Model training and evaluation
- Model persistence
- Historical event replay
- Structured Streaming inference
- Streaming equivalence testing
- Visualization and results export

## Limitations

The historical regression model analyzes same-season statistical associations rather than forecasting future seasons or establishing causal relationships.

The win-probability model does not incorporate individual player abilities, pitching matchups, injuries, bullpen availability, or lineup composition.

Extra-inning situations remain more challenging because of simplified game-state representations and changes in baseball rules.

The streaming implementation uses historical event replay rather than a live MLB data feed. Concurrent game processing, fault recovery, and production-scale throughput were not independently evaluated.

The historical and dynamic modeling pipelines operate independently.

## Future Work

Potential extensions include:

- Integration of Statcast and player-level statistics
- Incorporation of historical team strength into in-game predictions
- Improved extra-inning feature representation
- Advanced machine learning and sequential modeling approaches
- Live MLB data ingestion
- Apache Kafka integration
- Concurrent game processing
- Interactive analytics dashboards
- Distributed scalability and throughput evaluation

## References

- Lahman Baseball Database: https://sabr.org/lahman-database/
- Retrosheet: https://www.retrosheet.org/
- Apache Spark: https://spark.apache.org/
- PySpark Documentation: https://spark.apache.org/docs/latest/api/python/
- Spark MLlib: https://spark.apache.org/mllib/
- Spark Structured Streaming: https://spark.apache.org/streaming/
- Pandas: https://pandas.pydata.org/
- NumPy: https://numpy.org/
- Matplotlib: https://matplotlib.org/

## Acknowledgments

We acknowledge the maintainers and contributors of the Lahman Baseball Database, Retrosheet, Apache Spark, and the open-source Python ecosystem for providing the datasets and computational tools that made this project possible.

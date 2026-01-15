# European Football Data Analysis & ML Prediction

![Python](https://img.shields.io/badge/Python-3.x-blue) ![Pandas](https://img.shields.io/badge/Library-Pandas-150458) ![scikit-learn](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange)

## Project Overview
This project explores a massive dataset of European soccer matches from **2008 to 2016**. The goal was not only to perform exploratory data analysis (EDA) but also to build **Machine Learning models** to predict season rankings.

 **[Read the Full Report (PDF)](./projet_traitement_de_donnees.pdf)**

## Key Analyses
Based on the SQL database provided by Kaggle (European Soccer Database), we answered complex questions using **Python** and **Pandas**:

* **Tactical Analysis:** identified the most used formations (4-2-3-1 dominates) and the best 4-4-2 lineup based on player attributes.
* **Physical Metrics:** Analyzed the evolution of player attributes (speed, stamina) based on age.
* **"Moneyball" Stats:** Identified teams with the most consistent players technically (Standard Deviation analysis).
* **Betting Insights:** Found the most unpredictable match results (highest betting odds upsets).

## Machine Learning & Predictions
We implemented and compared two models to predict league rankings:

1.  **Linear Regression:** Predicted match scores based on team attributes (defense pressure, passing speed, etc.).
    * *Limitation:* Scores are discrete integers, not continuous variables.
2.  **Poisson Regression:** Modeled the number of goals as a counting variable.
    * *Result:* Proved more reliable for score prediction with tighter confidence intervals.
    * *Performance:* Successfully predicted Villarreal's mid-table finish with a low RMSE.

## Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas (advanced filtering, aggregation).
* **Visualization:** Matplotlib.
* **Architecture:** Modular code structure with separated View/Controller logic (using InquirerPy for CLI).
* **Quality Assurance:** 68% Test Coverage using `pytest`.

## Authors
Mohamed Douzi
Alexandre Gasowski
Elhadj Fall
Chahid Elhamouti

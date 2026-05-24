[EDA.ipynb](https://github.com/user-attachments/files/28188283/EDA.ipynb)
# Earthquake Detection and Seismic Analysis

[![Python](https://img.shields.io/badge/Python-3.13-blue.svg?style=flat-square&logo=python)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Framework-Streamlit-FF4B4B.svg?style=flat-square&logo=streamlit)](https://streamlit.io/)
[![Library](https://img.shields.io/badge/Library-Scikit--Learn-F7931E.svg?style=flat-square&logo=scikit-learn)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](https://opensource.org/licenses/MIT)

An end-to-end Machine Learning project designed to analyze seismic patterns, perform exploratory data analysis, detect anomalies, and group geographic regions using clustering algorithms to assist in seismic monitoring.


## Table of Contents

* [Problem Statement](#problem-statement)
* [Features](#features)
* [Technologies Used](#technologies-used)
* [Dataset Information](#dataset-information)
* [Workflow](#workflow)
* [Model Architecture and Clustering](#model-architecture-and-clustering)
* [Accuracy and Evaluation Metrics](#accuracy-and-evaluation-metrics)
* [Streamlit App Explanation](#streamlit-app-explanation)
* [Installation Steps](#installation-steps)
* [Usage Steps](#usage-steps)
* [Screenshots Section](#screenshots-section)
* [Future Improvements](#future-improvements)
* [Conclusion](#conclusion)
* [Author Info](#author-info)


## Problem Statement

Seismic events pose severe threats to infrastructure and human life. Predicting the exact occurrence of an earthquake remains an open challenge, but historical seismic data contains underlying patterns that highlight high-risk zones and anomalous activities. 

Traditional methodologies often overlook multi-dimensional relationships between variables like depth, geographic gap, and magnitude. This project addresses these challenges by processing real-time seismic event tracking sheets, implementing unsupervised clustering to map dangerous fault lines, and applying anomaly detection to identify unexpected or high-intensity seismic outliers.


## Features

* **Exploratory Data Analysis (EDA):** Detailed statistical analysis and visualization of geological metrics including latitude, longitude, depth, and magnitude.
* **Feature Scaling & Dimensionality Reduction:** Data normalization using `StandardScaler` paired with Principal Component Analysis (PCA) for lower-dimensional density mapping.
* **Geographic Density Clustering:** Multi-algorithm clustering approaches utilizing K-Means and Density-Based Spatial Clustering of Applications with Noise (DBSCAN) to identify geographical earthquake hot zones.
* **Seismic Anomaly Detection:** Isolation Forest architecture implemented to separate minor everyday tectonic adjustments from extreme seismic anomalies.
* **Interactive Dashboard Deployment:** A clean, production-ready Streamlit interface providing users with real-time visual exploration capabilities.


## Technologies Used

* **Language:** Python 3.13
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning & Modeling:** Scikit-Learn
* **Data Visualization:** Matplotlib, Seaborn
* **Application Deployment:** Streamlit
* **Development Environment:** Visual Studio Code (Jupyter Notebooks)


## Dataset Information

The project utilizes automated seismic event logging registers containing multi-continent geological readings. The source dataset includes global monitoring metrics, with a focus on active regions including tracking baselines tied to the African plate boundaries and global networks.

### Features Description

| Feature Name | Data Type | Description |
| :--- | :--- | :--- |
| latitude | Float | Coordinate positioning north or south of the Equator |
| longitude | Float | Coordinate positioning east or west of the Prime Meridian |
| depth | Float | The depth where the earthquake begins in kilometers |
| mag | Float | The magnitude of the seismic event on the Richter scale |
| gap | Float | The residual azimuthal gap between monitoring stations in degrees |
| rms | Float | Root Mean Square error of the travel time residuals in seconds |

> **Dataset Source:** Global historical logs can be retrieved from the [USGS Earthquake Hazards Program](https://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php) or corresponding regional repositories.



## Workflow

1. **Data Ingestion:** Loading raw seismic record files (`all_month.csv`) into structured Pandas dataframes.
2. **Preprocessing:** Handling structural anomalies, isolating geographical coordinates, and cleaning missing observations.
3. **Feature Scaling:** Applying transformation matrices to standardize geographic variables with wide variations.
4. **Dimensionality Reduction:** Compressing high-dimensional data space into Principal Components (`PC1`, `PC2`) to interpret clustering visually.
5. **Model Training:** Fitting unsupervised clustering layouts and calculating dense distance thresholds.
6. **Web Interface Layout:** Developing front-end scripts within `app.py` to accept manual metric inputs and map prediction outputs.


## Model Architecture and Clustering

This project implements a multi-model unsupervised framework to analyze structural patterns from different algorithmic perspectives.

### K-Means Clustering
Used to categorize regional coordinates into distinct risk tiers based on coordinate distance and depth matrices. Principal Components are extracted to generate clear spatial boundaries.

### DBSCAN (Density-Based Spatial Clustering)
Implemented to group geographical clusters based on structural spatial density. This model naturally isolates sporadic, low-density seismic occurrences as noise elements (classified as `-1`).

### Isolation Forest
An anomaly detection model used to isolate highly unusual seismic signatures. It evaluates how easily data points can be separated, accurately flagging rare high-magnitude or shallow-depth events.


## Accuracy and Evaluation Metrics

Unsupervised models are validated using dense distance metrics to assess cluster separation and cohesion.

### Silhouette Analysis

The quality of the clustering configurations is verified using the Silhouette Coefficient, evaluated across different data variations:

* **Standard Multi-Feature K-Means Clustering:** Achieved a Silhouette Score of **0.4148**, indicating structural cluster separation.
* **Filtered Density DBSCAN Clusters:** Evaluating structured core coordinates (excluding isolated noise anomalies) yielded a Silhouette Score of **0.2908**.


## Streamlit App Explanation

The web dashboard provides an interactive interface for real-time model interaction:

* **Interactive Mapping:** Visualizes cluster zones and structural distribution models across global coordinate points.
* **Dynamic Parameter Tuning:** Features interactive sliders that allow users to adjust metrics such as magnitude, station gap filters, and depth.
* **Real-time Predictions:** Processes manual geological inputs to instantly classify the risk tier or mark the entry as an anomaly.


## Installation Steps

1. Clone the repository to your local machine:
```bash
git clone https://github.com/workkrishnpatel/earthquake-anomaly-detection.git
cd earthquake-anomaly-detection
---



2. Create a clean virtual environment:

```bash
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate



3. Install the required dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn streamlit

```



## Usage Steps

### Running the Notebooks

To explore the exploratory data analysis, feature engineering, and model training steps, open the Jupyter Notebooks using VS Code or a local server:

```bash
jupyter notebook EDA.ipynb

```

### Launching the Web Application

To start the interactive web application, run the following command in your terminal:

```bash
streamlit run app.py

```



## Screenshots Section

### 1. Exploratory Data Analysis & K-Means Clusters

The distribution of tectonic coordinates mapped using Principal Components (`PC1` and `PC2`), categorizing regional risks into distinct clusters.

### 2. Density-Based Spatial Clustering (DBSCAN)

Mapping structural geographic clusters along fault lines while identifying isolated regional points as noise anomalies.

### 3. Seismic Anomaly Boxplot Distributions

Statistical comparison highlighting variations between standard seismic activities and extreme anomalous variations.


## Future Improvements

* **Time-Series Forecasting:** Integrate Recurrent Neural Networks (RNNs) or Long Short-Term Memory (LSTM) blocks to incorporate historical time patterns into predictions.
* **Real-time API Ingestion:** Connect the processing engine directly to automated live feeds for up-to-the-minute anomaly alerts.
* **Interactive Mapping Enhancements:** Upgrade the visualization layer to utilize Folium maps for detailed geographical tracking.


## Conclusion

This project demonstrates the effective application of unsupervised machine learning to seismic data analysis. By combining clustering techniques with anomaly detection, the system successfully categorizes geographic risk zones and isolates extreme seismic events. This approach provides an objective framework for analyzing tectonic patterns and identifying critical anomalies.


## Author Info

* **Author:** Krishna Patel
* **GitHub Profile:** [workkrishnpatel](https://www.google.com/search?q=https://github.com/workkrishnpatel)
* **Email:** work.krishnpatel@gmail.com

# earthquake-anomaly-detection[readme.md](https://github.com/user-attachments/files/28188284/readme.md)
An end to end machine learning project that analyzes seismic data to map earthquake hot zones and detect critical anomalies. 

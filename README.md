# Social Influence Prediction & Network Analytics

## Project Overview
This project implements a dual-phase analytical framework to identify and quantify social media influence. The first phase involves building a supervised learning model to predict relative influence between users based on behavioral and network metadata. The second phase applies these findings to live Twitter (X) data, utilizing graph theory to map information flow and identify key opinion leaders.

## Technical Architecture

### 1. Influence Classification Pipeline
Using a Kaggle dataset of paired user comparisons, I developed a binary classification model to determine the more influential individual.
* **Feature Engineering:** Implemented differential feature extraction using **A-B transformations** to capture the relative gap between user profiles rather than absolute metrics.
* **Normalization:** Applied **Min-Max scaling** to ensure that high-variance features like follower counts did not bias the model.
* **Modeling:** Utilized **Logistic Regression** to maintain interpretability. Coefficients were used to derive a weighted influence score and to quantify the marginal financial value of an influencer.

### 2. Graph Theory & Network Analytics
The project constructs a directed network graph from retweet and mention interactions to move beyond surface-level metrics.
* **Metric Computation:** Used **NetworkX** to calculate several centrality measures to identify specific roles within the network:
    * **Degree Centrality:** Measures immediate reach and popularity.
    * **Betweenness Centrality:** Identifies "information brokers" or "bridges" who control the flow of data between disparate clusters.
    * **Closeness Centrality:** Measures how efficiently information from a node can reach the rest of the network.
* **Influencer Identification:** Applied the weights from the Logistic Regression model to the calculated network metrics of real-time data to rank the top 20 global influencers.

## Tech Stack
* **Language:** Python
* **Data Manipulation:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn` (Logistic Regression, Data Normalization)
* **Network Science:** `NetworkX`
* **Visualization:** `PyViz`, `Matplotlib`, `Seaborn`

## Key Insights
* **Network Metrics vs. Popularity:** Findings indicated that **Betweenness Centrality** is a more robust predictor of actual information diffusion than simple follower counts.
* **Strategic Targeting:** Identified "Hubs" (high degree) for immediate attention and "Bridges" (high betweenness) to reduce echo-chamber effects and propagate messages across different social clusters.


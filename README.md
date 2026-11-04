# AI-IoT-Botnet-Detection

AI Machine learning based detection of IoT Botnet Attacks using models - Decision Tree and Random Forest

Project Overview:

This project shows how machine learning a brach of Artificial Intelligence can be used to detect botnet attack in IoT devices. 

Two ML algorithms - Decision Tree and Random forest are used and compared in Google collab using python. 

Dataset:

The dataset used in this project is N-BaloT, developed by Meiden et al (2018), as it contains approximately 7 million

network observation collected from 9 IoT devices including attack from Mirai and BASHLITE botnets. 

For our investigation 12000 observations were selected from Danmini Doorbell device: 
       Normal traffic observation: 6000
       Mirai Scanning Observation: 3000
       BASHLITE scanning observation: 3000
       
The models were trained using 70% of the observation and rest 30% observations were used for testing.

An additional experiment was conducted using 2,000 UDP attack observations that were not included in the original
training data.

Original dataset: https://doi.org/10.24432/C5RC8J

CSV files accessed through Kaggle: https://www.kaggle.com/datasets/mkashifn/nbaiot-dataset

Machine Learning Models

Decision Tree: A supervised learning algorithm that classifies traffic using decision rules.

Random Forest: An ensemble-learning algorithm that combines multiple Decision Trees to produce predictions.

Experiments and Results

Two experiments were conducted.

Experiment 1: Original Scanning Traffic

Both models achieved 100% accuracy when tested on held-out observations from the original normal and scanning-attack categories.

Experiment 2: Additional UDP Attack Categories

The trained models were tested against Mirai and BASHLITE UDP attack traffic.

Metric     Decision Tree  Random Forest   
Accuracy     47.50%          73.79%
Recall       0.25%           50.20%

Dataset Reference

Meidan, Y. et al. (2018) Detection of IoT botnet attacks (N-BaIoT) [Dataset]. UCI Machine Learning Repository. Available at: https://doi.org/10.24432/C5RC8J




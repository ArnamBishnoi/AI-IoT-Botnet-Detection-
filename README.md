# AI-IoT-Botnet-Detection-
AI Machine learning based detection of IoT Botnet Attacks using models - Decision Tree and Random Forest
Project Overview:
This project shows how machine learning a brach of Artificial Intelligence can be used to detect botnet attack in IoT devices. Two ML algorithms - Decision Tree and Random forest are used and compared in Google collab using python. 
Dataset:
The dataset used in this project is N-BaloT, developed by Meiden et al (2018), as it contains approximately 7 million network observation collected from 9 IoT devices including attack from Mirai and BASHLITE botnets. 
For our investigation 12000 observations were selected from Danmini Doorbell device: 
       Normal traffic observation: 6000
       Mirai Scanning Observation: 3000
       BASHLITE scanning observation: 3000
The models were trained using 70% of the observation and rest 30% observations were used for testing.
An additional experiment was conducted using 2,000 UDP attack observations that were not included in the original training data.
Original dataset: https://doi.org/10.24432/C5RC8J
CSV files accessed through Kaggle: https://www.kaggle.com/datasets/mkashifn/nbaiot-dataset



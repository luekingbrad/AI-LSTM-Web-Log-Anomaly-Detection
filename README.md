# LSTM Web Log Anomaly Detection

A deep learning cybersecurity project using **Long Short-Term Memory (LSTM) neural networks** to analyze web-log activity and identify potentially anomalous events.

The project demonstrates a workflow for transforming web-server log data into machine-learning features, maintaining event sequence order, training an LSTM model, measuring prediction error, establishing a statistical detection threshold, and testing the model against simulated anomalous events.

## Project Overview

The objective of this project is to explore how an LSTM can be used to identify unusual behavior in sequential web-log data.

The model uses web-log events and focuses on detecting the occurrence of HTTP `POST` requests as the target behavior.

The project follows this general workflow:

```text
Web Log Data
      │
      ▼
Parse HTTP Request Data
      │
      ▼
Extract Time Features
      │
      ▼
Convert Time to Seconds
      │
      ▼
Encode Categorical Features
      │
      ▼
Normalize Continuous Features
      │
      ▼
Preserve Sequence Order
      │
      ▼
Train LSTM Model
      │
      ▼
Generate Predictions
      │
      ▼
Calculate Prediction Error
      │
      ▼
Establish Statistical Threshold
      │
      ▼
Test Simulated Events
      │
      ▼
Identify Anomalies
```

## Dataset

The project uses a local web-log dataset named:

```text
weblog.csv
```

The dataset contains web-server activity that is transformed into structured features for analysis.

The raw dataset is **not included in this repository**.

## Data Preparation

The web-log data is parsed into separate components including:

* HTTP command/method
* URL
* HTTP version
* Status
* Time information

The HTTP request information is separated into individual fields before being processed by the model.

### Time Feature Engineering

Time-of-day information is converted into seconds to create a numerical feature that can be used by the model.

The conversion follows:

```text
hours × 3600
+
minutes × 60
+
seconds
=
total seconds
```

This allows time-related behavior to be represented numerically.

## Feature Engineering

The project uses both categorical and continuous features.

Categorical features include:

* URL
* Status
* HTTP command

These categorical values are converted into numerical representations using one-hot encoding.

The continuous time feature is normalized using min-max scaling:

```python
(x - x.min()) / (x.max() - x.min())
```

The resulting features are combined into the model input matrix.

The completed dataset contained **15,788 processed observations** for the continuous time feature before the final train/test processing.

## Sequence Preservation

Because LSTMs process sequential data, the project maintains the original event order rather than randomly shuffling the observations.

The dataset is divided into sequential training and testing portions, with the first half used for training and the second half used for testing.

Maintaining sequence order is important when analyzing web activity because the relationship between events over time can contain information about abnormal behavior.

## LSTM Model

The project uses an LSTM-based neural network implemented with TensorFlow/Keras.

The model architecture includes:

* Input layer
* LSTM layer with 256 units
* Dropout layer
* RepeatVector layer
* Dense output layer
* Sigmoid activation

The model is compiled using:

* Adam optimizer
* Mean squared error (MSE) loss

The notebook records an initial TensorFlow/Keras compatibility error while constructing the model in the original environment. The subsequent training workflow was successfully executed and is preserved in the notebook.

## Model Training

The model is trained using the first half of the processed sequence data.

The recorded training run completed with:

```text
247/247 [==============================]
loss: 0.0761
```

The model was trained for one epoch in the original project execution.

## Prediction Error

After training, the model generates predictions against the test sequence.

Prediction error is measured using **mean squared error (MSE)**.

The recorded mean loss for the normal-data evaluation was approximately:

```text
0.03419
```

This error distribution is then used as a baseline for determining what constitutes an unusually high prediction error.

## Statistical Anomaly Threshold

The project establishes a statistical threshold based on the distribution of prediction errors.

A rolling window is applied to the error values before calculating the distribution statistics.

The threshold is then calculated using the distribution's mean, standard deviation, and a statistical Z-score.

The resulting threshold is used to distinguish typical prediction error from potentially anomalous behavior.

## Simulated Anomalies

To evaluate the detection approach, the project generates a set of simulated events by randomly selecting observations from the test dataset.

The simulation uses **200 events** to create a separate set of observations for anomaly evaluation.

The resulting simulated event matrix contained:

```text
200 events
274 features
```

The trained model generates predictions for these events and their prediction errors are compared against the previously established threshold.

## Results

The simulated anomaly evaluation produced **3 events exceeding the established prediction-error threshold**.

The notebook also includes visualizations of the prediction-error distributions and the statistical cutoff used for anomaly detection.

These visualizations provide a practical demonstration of how prediction error can be used as an indicator of unusual sequential behavior.

## Technologies Used

* Python
* Jupyter Notebook
* TensorFlow
* Keras
* LSTM Neural Networks
* NumPy
* Pandas
* Matplotlib
* SciPy
* scikit-learn
* Web-log analysis
* Feature engineering
* Statistical anomaly detection
* Mean squared error

## Project Structure

```text
LSTM-Web-Log-Anomaly-Detection/
│
├── .gitignore
├── README.md
├── requirements.txt
├── lstm_web_log_anomaly_detection.ipynb
│
└── screenshots/
```

### File Descriptions

**`lstm_web_log_anomaly_detection.ipynb`**

The primary Jupyter Notebook containing the web-log preprocessing, feature engineering, LSTM model, prediction-error analysis, statistical thresholding, and simulated anomaly detection.

**`requirements.txt`**

Contains the Python packages required to reproduce the project.

**`.gitignore`**

Prevents local datasets, Python cache files, virtual environments, Jupyter checkpoints, and other development files from being committed.

**`screenshots/`**

Contains selected screenshots documenting the major stages of the project.

## Dataset Considerations

The original `weblog.csv` dataset is intentionally **not included in this repository**.

The notebook expects the dataset to be available locally:

```text
weblog.csv
```

This keeps the GitHub repository focused on the analytical workflow and prevents unnecessary redistribution of the original dataset.

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd LSTM-Web-Log-Anomaly-Detection
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
```

Activate it on macOS/Linux:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Place the required dataset in the project directory:

```text
weblog.csv
```

### 5. Launch the notebook

```bash
jupyter notebook
```

Then open:

```text
lstm_web_log_anomaly_detection.ipynb
```

## Skills Demonstrated

This project demonstrates practical experience with:

* Python programming
* Deep learning
* LSTM neural networks
* TensorFlow/Keras
* Sequential data processing
* Web-log analysis
* Feature engineering
* Categorical feature encoding
* Feature normalization
* Prediction-error analysis
* Statistical thresholding
* Anomaly detection
* Cybersecurity analytics
* Jupyter Notebook development

## Future Development

Potential improvements could include:

* Training over additional epochs
* Using a dedicated validation dataset
* Testing different LSTM architectures
* Evaluating additional HTTP behaviors beyond `POST`
* Adding precision, recall, and F1-score measurements
* Comparing LSTM performance against traditional anomaly-detection techniques
* Testing the model against a larger collection of real-world web attacks
* Developing a real-time web-log monitoring pipeline

## Author

**Bradley Lueking**

Cybersecurity | AI | Machine Learning | Deep Learning | Security Operations | GRC

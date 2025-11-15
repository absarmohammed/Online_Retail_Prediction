# Online Retail Sales Volume Prediction

A time series forecasting project that predicts monthly sales volume for an online retail business using LSTM (Long Short-Term Memory) neural networks. The model uses a sequence of 6 months of historical data to predict the next month's sales volume.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Implementation Details](#implementation-details)
- [Model Architecture](#model-architecture)
- [Results](#results)
- [Visualizations](#visualizations)
- [Future Improvements](#future-improvements)

## 🎯 Overview

This project implements a deep learning solution for forecasting monthly sales volume in an online retail environment. Using historical transaction data, the model learns patterns and trends to predict future sales, enabling better inventory management, resource planning, and business decision-making.

**Key Highlights:**
- Time series forecasting using LSTM neural networks
- Sequence-based prediction (6 months → next month)
- Comprehensive data preprocessing and visualization
- Model evaluation with multiple metrics
- Future month prediction capability

## ✨ Features

- **Data Preprocessing**: Automated cleaning and validation of retail transaction data
- **Time Series Analysis**: Monthly aggregation and trend visualization
- **LSTM Model**: Deep learning architecture optimized for sequential data
- **Model Evaluation**: Comprehensive metrics (RMSE, MAE) for performance assessment
- **Visualizations**: Interactive plots for data exploration and model performance
- **Future Predictions**: Real-time next month sales volume forecasting

## 📊 Dataset

The project uses the **Online Retail** dataset containing:
- **541,909 transactions** from December 2010 to December 2011
- **13 months** of historical data
- **8 columns**: InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country

### Dataset Features:
- Transaction-level data with timestamps
- Product information and pricing
- Customer and geographic information
- Sales volume calculated as Quantity × UnitPrice

## 🔧 Requirements

### Python Version
- Python 3.7 or higher

### Required Libraries

```python
pandas >= 1.3.0
numpy >= 1.21.0
matplotlib >= 3.4.0
seaborn >= 0.11.0
scikit-learn >= 0.24.0
tensorflow >= 2.6.0
openpyxl >= 3.0.0  # For reading Excel files
```

## 📦 Installation

1. **Clone the repository** (or download the project):
```bash
git clone <repository-url>
cd Online_Retail_Prediction
```

2. **Create a virtual environment** (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow openpyxl
```

Or install from requirements file (if available):
```bash
pip install -r requirements.txt
```

## 🚀 Usage

### Running the Notebook

1. **Open Jupyter Notebook**:
```bash
jupyter notebook
```

2. **Navigate to the project directory** and open `next_moth_prediction.ipynb`

3. **Run cells sequentially**:
   - Execute all cells from top to bottom
   - Ensure the data file is in the `data/` directory
   - Wait for model training to complete (may take a few minutes)

### Quick Start

```python
# The notebook is organized into logical sections:
# 1. Data Loading (Cells 1-2)
# 2. Data Exploration (Cells 3-6)
# 3. Data Preprocessing (Cell 7)
# 4. Monthly Aggregation (Cell 8)
# 5. Visualization (Cell 9)
# 6. Model Preparation (Cell 10)
# 7. Train/Test Split (Cell 11)
# 8. Model Building (Cell 12)
# 9. Model Training (Cell 13)
# 10. Evaluation & Predictions (Cells 14-18)
```

## 📁 Project Structure

```
Online_Retail_Prediction/
│
├── data/
│   ├── Online Retail.xlsx          # Main dataset
│   └── online+retail.zip            # Compressed dataset
│
├── Artifacts/
│   ├── figures/                     # Saved visualizations
│   └── model/                       # Saved model files
│
├── Notebook/                        # Additional notebooks (if any)
│
├── next_moth_prediction.ipynb       # Main prediction notebook
└── README.md                         # This file
```

## 🔍 Implementation Details

### 1. Data Preprocessing (Cell 7)
- **Removes invalid records**: Filters out negative quantities and prices
- **Calculates sales volume**: `SalesVolume = Quantity × UnitPrice`
- **Handles missing data**: Removes rows with missing invoice dates
- **Data validation**: Ensures data quality before analysis

### 2. Monthly Aggregation (Cell 8)
- Groups transactions by month using `YearMonth` period
- Sums sales volume for each month
- Creates time series data structure
- Displays first and last months for verification

### 3. Visualization (Cell 9)
- Time series plot of monthly sales volume
- Identifies trends and patterns
- Helps understand data distribution over time

### 4. Sequence Preparation (Cell 10)
- **Sequence size**: 6 months (configurable)
- **Normalization**: MinMaxScaler for data scaling (0-1 range)
- **Sequence creation**: Sliding window approach
- **LSTM format**: Reshapes data to (samples, time_steps, features)

### 5. Train/Test Split (Cell 11)
- **Adaptive splitting**: Adjusts based on available data
- **Test size**: 2 months (ensures sufficient training data)
- **Training size**: 5 months (with 13 total months)
- Handles limited data scenarios gracefully

### 6. LSTM Model (Cell 12)
- **Architecture**: Two-layer LSTM with dropout
- **Input shape**: (6, 1) - 6 months, 1 feature
- **Optimizer**: Adam
- **Loss function**: Mean Squared Error (MSE)
- **Metrics**: Mean Absolute Error (MAE)

### 7. Model Training (Cell 13)
- **Epochs**: 100 (with early stopping)
- **Batch size**: Adaptive (8-16 based on data size)
- **Validation**: Conditional (only if sufficient data)
- **Early stopping**: Prevents overfitting
- **Callbacks**: Monitors loss and restores best weights

### 8. Training History (Cell 14)
- Plots training and validation loss
- Visualizes MAE during training
- Helps identify overfitting/underfitting
- Adapts to validation availability

### 9. Evaluation (Cell 15)
- **Metrics**: RMSE and MAE for train and test sets
- **Predictions**: Generates predictions for all data
- **Inverse transformation**: Converts normalized values back to original scale

### 10. Predictions Visualization (Cell 16)
- Compares predicted vs actual values
- Visualizes model performance
- Shows train/test split clearly
- Identifies prediction accuracy

### 11. Next Month Prediction (Cell 17)
- Uses last 6 months of data
- Predicts future month's sales volume
- Calculates percentage change
- Provides actionable business insights

### 12. Comparison Table (Cell 18)
- Detailed test set predictions
- Shows actual, predicted, error, and error percentage
- Easy-to-read formatted table
- Helps assess model accuracy per month

## 🏗️ Model Architecture

```
Input Layer: (6, 1) - 6 months of sales data
    ↓
LSTM Layer 1: 50 units, return_sequences=True
    ↓
Dropout: 0.2
    ↓
LSTM Layer 2: 50 units, return_sequences=False
    ↓
Dropout: 0.2
    ↓
Dense Layer: 25 units, ReLU activation
    ↓
Output Layer: 1 unit (predicted sales volume)
```

### Hyperparameters:
- **Sequence Size**: 6 months
- **LSTM Units**: 50 per layer
- **Dropout Rate**: 0.2
- **Learning Rate**: Default Adam (0.001)
- **Batch Size**: 8-16 (adaptive)
- **Epochs**: Up to 100 (with early stopping)

## 📈 Results

The model provides:
- **Training Metrics**: RMSE and MAE on training data
- **Testing Metrics**: RMSE and MAE on test data
- **Visual Comparisons**: Side-by-side actual vs predicted plots
- **Future Predictions**: Next month's sales volume forecast
- **Error Analysis**: Detailed error breakdown by month

### Model Performance:
- The model learns patterns from historical monthly sales
- Adapts to limited data scenarios (13 months total)
- Provides reasonable predictions for business planning
- Handles time series trends and seasonality

## 📊 Visualizations

The notebook includes several visualizations:

1. **Box Plots** (Cell 6): Distribution of Quantity and UnitPrice
2. **Monthly Sales Trend** (Cell 9): Time series of aggregated sales
3. **Training History** (Cell 14): Loss and MAE during training
4. **Predictions vs Actual** (Cell 16): Model performance visualization

## 🔮 Future Improvements

### Potential Enhancements:

1. **Feature Engineering**:
   - Add lag features (previous month's values)
   - Include seasonal indicators
   - Add trend components
   - Incorporate external factors (holidays, promotions)

2. **Model Improvements**:
   - Experiment with different sequence lengths
   - Try GRU or Transformer architectures
   - Implement ensemble methods
   - Add attention mechanisms

3. **Data Expansion**:
   - Include more historical data
   - Add product category features
   - Incorporate customer segmentation
   - Include geographic factors

4. **Advanced Techniques**:
   - Hyperparameter tuning (GridSearch/RandomSearch)
   - Cross-validation for time series
   - Multiple forecast horizons
   - Confidence intervals for predictions

5. **Deployment**:
   - Create API for real-time predictions
   - Build dashboard for visualization
   - Automated retraining pipeline
   - Model versioning and monitoring

## 📝 Notes

- **Limited Data**: With only 13 months of data, the model works with constraints. More data would improve accuracy.
- **Sequence Size**: The 6-month sequence size is a design choice. Experiment with different sizes for optimal results.
- **Normalization**: MinMaxScaler is used to scale data between 0-1, which is important for LSTM performance.
- **Adaptive Training**: The code adapts to limited data by adjusting batch size and validation strategy.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available for educational and research purposes.

## 👤 Author

Created as part of a time series forecasting project for online retail sales prediction.

---

**Happy Forecasting! 📊🚀**


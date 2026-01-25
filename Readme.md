# Beijing Air Quality Forecasting: Deep Learning Approach

## Project Overview
This project forecasts PM2.5 levels in Beijing using a Stacked Bidirectional LSTM model. 
The goal is to capture complex temporal patterns in meteorological data to achieve an 
RMSE below 3000 on the Kaggle competition leaderboard.

## Project Structure
- `notebooks/`: Contains the step-by-step data analysis and model training.
- `data/`: Training and testing datasets provided by the competition.
- `outputs/`: Contains the final prediction CSVs for Kaggle submission.

## Requirements
To reproduce the results, ensure you have the following installed:
- Python 3.12+
- TensorFlow / Keras
- Pandas, Numpy, Matplotlib, Seaborn
- Scikit-learn

## How to Reproduce Results
1. Clone this repository: `git clone https://github.com/your-username/your-repo.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Open `notebooks/Beijing_Air_Quality.ipynb`.
4. Run all cells. The notebook is idempotent and will handle data preprocessing, 
   training, and prediction automatically.

## Champion Model Performance
- **Architecture**: Stacked Bidirectional LSTM (128/64 units)
- **Internal RMSE**: [Your Best Internal Score]
- **Kaggle Private Score**: [Your Best Kaggle Score
# EquityInsights Dashboard

This Jupyter Notebook, `Dashboard.ipynb`, provides a comprehensive framework for financial market analysis and automated trading for both cryptocurrencies and stocks. It leverages a sophisticated machine learning pipeline to generate trading signals and manage a simulated portfolio.

## Key Features

- **Data Integration:** Fetches historical price data from `tvdatafeed` for a wide range of cryptocurrencies and stocks.
- **Advanced Feature Engineering:** Creates a rich feature set including:
    - Basic price/volume metrics (volatility, percentage changes, etc.).
    - Technical indicators (EMA, SMA, Bollinger Bands, RSI, ADX, DMI, etc.).
    - Mean-reversion analysis (Z-scores, trend categorization).
    - Correlation with market benchmarks (e.g., BTC for crypto, NIFTY for stocks).
- **Stacked Ensemble Modeling:** Utilizes a stack of machine learning models for robust predictions:
    - **Base Models:** LightGBM, CatBoost, a Multi-Layer Perceptron (MLP), and another Neural Network.
    - **Meta-Model:** An XGBoost model trained on the predictions of the base models.
- **Hyperparameter Optimization:** Employs `Optuna` and `KerasTuner (Hyperband)` for tuning the models to achieve optimal performance.
- **Automated Trading Signals:** Generates "Buy", "Sell", and "Hold" signals based on the model's predictions.
- **Portfolio Management Simulation:**
    - Uses Pareto optimization to select the most promising long and short candidates.
    - Simulates portfolio allocation, including cash management, position sizing, and stop-loss calculation.
- **In-depth Analysis and Visualization:**
    - Generates a variety of plots to analyze market trends, compare individual assets against the market, and evaluate model performance.
    - Includes detailed outcome analysis to understand the conditions under which the model performs best.

## Workflow

The notebook follows a structured workflow from data acquisition to portfolio management:

1.  **Initialization:** Sets up the environment and loads necessary dependencies.
2.  **Data Fetching & Processing:**
    - Fetches historical data for the specified symbols.
    - Applies a wide range of feature engineering techniques to create a comprehensive dataset.
3.  **Model Training:**
    - Trains the stack of base models on the engineered features.
    - Trains the XGBoost meta-model on the predictions from the base models.
4.  **Prediction:**
    - Uses the trained meta-model to make predictions on new data.
5.  **Signal Generation & Portfolio Management:**
    - Generates trading signals from the predictions.
    - Selects the top long and short positions using Pareto optimization.
    - Simulates portfolio allocation based on the selected positions and a predefined wallet configuration.
6.  **Analysis and Visualization:**
    - Produces a series of plots and dataframes to visualize the results, including:
        - Long and short portfolio compositions.
        - Trend and indicator comparisons for selected assets.
        - Backtesting results and performance metrics of the trading strategy.

## Machine Learning Models

The predictive power of this dashboard comes from a stacked ensemble of machine learning models:

- **Base Models:**
    - **LightGBM:** A gradient boosting framework that uses tree-based learning algorithms.
    - **CatBoost:** A high-performance open-source library for gradient boosting on decision trees.
    - **MLP (Multi-Layer Perceptron):** A class of feedforward artificial neural network.
    - **NN (Neural Network):** Another custom-defined neural network architecture.
- **Meta-Model:**
    - **XGBoost:** An optimized distributed gradient boosting library designed to be highly efficient, flexible, and portable. It takes the outputs of the base models as its inputs to make a final, more accurate prediction.

## Results and Outcomes

The primary outputs of the notebook are:

1.  **Portfolio Allocation:** A detailed breakdown of the simulated portfolio, including:
    - The assets selected for long and short positions.
    - The allocated value for each position.
    - The net trade amount.
    - Calculated stop-loss levels.
    - Expected return for each position.

2.  **Performance Analysis Visualizations:** A series of plots that provide insights into the market and the model's performance. These include:
    - **Trend Comparison Plots:** To visualize how individual assets are performing against the broader market trend.
    - **Signal Plots:** To see where "Buy" and "Sell" signals were generated on the price chart of an asset.
    - **Outcome Analysis Plots:** To understand the relationship between the model's predictions and the actual outcomes, helping to identify the most favorable conditions for trading.

This allows for a thorough evaluation of the trading strategy's effectiveness and provides a clear picture of the market's state.

## How to Use

1.  **Setup:**
    - Ensure all the dependencies listed in the notebook are installed.
    - Configure the `symbol_list` and `stock_symbol_list` with the assets you want to analyze.
    - Set up the file paths for saving data and models (`crypto_path`, `stock_path`).
2.  **Data Refresh:**
    - Run the `refresh_crypto()` or `refresh_stocks()` functions to fetch the latest data and update the predictions.
3.  **Analysis:**
    - The main part of the notebook will then run the analysis, generate the portfolio, and display the results.
4.  **Visualization:**
    - The final cells of the notebook will generate the various plots for analysis. You can customize the symbols and timeframes for these plots.

## Disclaimer

This notebook is for educational and informational purposes only. The trading signals and portfolio allocations generated are based on a simulation and should not be considered financial advice. Trading in financial markets involves substantial risk, and you should always do your own research and consult with a qualified financial advisor before making any investment decisions.

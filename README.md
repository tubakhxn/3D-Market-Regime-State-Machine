# 3D Market Regime State Machine

## Creator/Developer
**tubakhxn**

## What is this project about?
This project analyzes and visualizes stock market regimes (Bull, Bear, Sideways) using historical SPY data. It uses feature engineering, PCA for dimensionality reduction, and KMeans clustering to detect market states. The result is an animated 3D plot showing how market regimes evolve over time, with impressive visuals and clear regime transitions.

## How to fork
1. Click the "Fork" button at the top right of the GitHub repository page.
2. Clone your forked repository:
	```
	git clone https://github.com/<your-username>/3D-Market-Regime-State-Machine.git
	```
3. Navigate to the project directory and follow the setup instructions below.

## Workflow
1. **Download Data**: Fetches SPY historical prices using yfinance.
2. **Feature Engineering**: Computes rolling returns, volatility, momentum, and moving averages.
3. **Dimensionality Reduction**: Uses PCA to project features into 3D space.
4. **Clustering**: Applies KMeans to detect market regimes.
5. **Visualization**: Animated 3D scatter plot with colored points, smooth rotation, glowing effect, regime transitions, dark theme, legend, and real-time timestamp.

## PCA & Clustering Explained
- **PCA (Principal Component Analysis)**: Reduces feature space to 3D, capturing the most variance.
- **KMeans Clustering**: Groups data into 3 clusters, which are labeled as Bull, Bear, and Sideways based on mean returns.

## Structure
- `main.py`: Entry point
- `regime_model.py`: Data processing, feature engineering, PCA, clustering
- `visualization.py`: 3D animated visualization
- `requirements.txt`: Dependencies
- `README.md`: Project documentation

## Run
Install dependencies:
```
pip install -r requirements.txt
```
Run the project:
```
python main.py
```

## Customization
- Change ticker in `main.py` for other assets.
- Adjust feature windows in `regime_model.py`.

## License
MIT

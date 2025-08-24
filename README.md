# Multivariate Time Series Anomaly Detection

A comprehensive Python-based machine learning solution for detecting anomalies in multivariate time series data and identifying the primary contributing features for each anomaly.

## Project Overview

This project addresses the challenge of performance management in industrial systems by providing automated anomaly detection capabilities. The solution helps organizations transition from reactive to proactive and predictive maintenance strategies.

## Features

- **Multiple Detection Algorithms**: Isolation Forest, Autoencoders, PCA-based detection, and ensemble methods
- **Feature Attribution**: Identifies top contributing features for each anomaly
- **Scalable Architecture**: Modular design supporting various datasets and detection methods
- **Comprehensive Validation**: Built-in validation for training period performance
- **Detailed Reporting**: Extensive logging and result analysis capabilities

## Installation

1. **Clone or download the project**
2. **Install Python dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## Quick Start

### 1. Generate Sample Data (for testing)
```python
python utils.py
```
This creates a `TEP_Train_Test.csv` file with synthetic multivariate time series data.

### 2. Run Anomaly Detection
```python
python main.py TEP_Train_Test.csv output_anomalies.csv
```

### 3. Analyze Results
```python
from utils import analyze_results
analyze_results('output_anomalies.csv')
```

## Project Structure

```
honeywell/
├── main.py                 # Main execution script
├── anomaly_detector.py     # Core anomaly detection algorithms
├── data_preprocessor.py    # Data loading and preprocessing
├── feature_attribution.py # Feature contribution analysis
├── utils.py               # Utility functions and sample data generation
├── requirements.txt       # Python dependencies
├── README.md             # This file
└── logs/                 # Generated log files
```

## Usage Examples

### Basic Usage
```python
from main import main

# Detect anomalies in your data
main('your_data.csv', 'results.csv')
```

### Advanced Usage with Custom Configuration
```python
from anomaly_detector import AnomalyDetector
from data_preprocessor import DataPreprocessor
from feature_attribution import FeatureAttributor

# Initialize with specific method
detector = AnomalyDetector(method='autoencoder')
preprocessor = DataPreprocessor()
attributor = FeatureAttributor()

# Load and process data
df = preprocessor.load_data('your_data.csv')
train_data, analysis_data = preprocessor.split_data(df)

# Train and predict
detector.fit(train_data)
scores = detector.predict(analysis_data)
attributions = attributor.calculate_attributions(detector, analysis_data, scores)
```

## Output Format

The system adds 8 new columns to your original CSV:

1. **Abnormality_score**: Float values from 0.0 to 100.0
   - 0-10: Normal behavior
   - 11-30: Slightly unusual
   - 31-60: Moderate anomaly
   - 61-90: Significant anomaly
   - 91-100: Severe anomaly

2. **top_feature_1** through **top_feature_7**: String values containing original column names that contributed most to each anomaly

## Data Requirements

### Input Data Format
- CSV file with multiple numerical columns
- Each row represents a time point
- Missing values are handled automatically
- Minimum 72 hours of data required

### Training Period Definition
- Normal Period: 1/1/2004 0:00 to 1/5/2004 23:59 (120 hours)
- Analysis Period: 1/1/2004 0:00 to 1/19/2004 7:59 (439 hours)

## Algorithm Details

### Detection Methods

1. **Isolation Forest**
   - Good for global anomalies
   - Built-in feature importance
   - Fast training and prediction

2. **Autoencoders (Neural Networks)**
   - Learn complex patterns
   - Uses reconstruction error for anomaly scoring
   - Excellent for pattern deviations

3. **PCA-based Detection**
   - Dimensionality reduction approach
   - Reconstruction error based
   - Good for relationship changes

4. **Ensemble Method** (Default)
   - Combines all three methods
   - Weighted average of predictions
   - Most robust performance

### Anomaly Types Detected

1. **Threshold Violations**: Variables exceeding normal statistical ranges
2. **Relationship Changes**: Variables no longer following usual correlations
3. **Pattern Deviations**: Temporal sequences differing from normal patterns

## Configuration Options

### Detection Method Selection
```python
# Available methods: 'isolation_forest', 'autoencoder', 'pca', 'ensemble'
detector = AnomalyDetector(method='ensemble')
```

### Logging Configuration
```python
from utils import setup_logging
logger = setup_logging(log_level='DEBUG')
```

## Performance Validation

The system includes built-in validation:

- **Training Period Validation**: Mean score < 10, Max score < 25
- **Feature Attribution Validation**: Logical contributing features
- **Temporal Consistency**: No sudden score jumps between adjacent points
- **Runtime Performance**: < 15 minutes for typical datasets

## Error Handling

The system gracefully handles:
- Missing values (forward-fill/backward-fill)
- Invalid data (replacement with last good values)
- Constant features (small noise addition)
- Insufficient data (minimum requirement validation)
- Memory constraints (efficient processing up to 10,000 rows)

## Troubleshooting

### Common Issues

1. **"Insufficient data" error**
   - Ensure dataset has at least 72 rows
   - Check data loading and preprocessing

2. **Poor training period scores**
   - Verify data quality in training period
   - Check for outliers in normal data

3. **Memory issues with large datasets**
   - Consider data sampling
   - Use batch processing for very large datasets

4. **All scores near zero**
   - Check if data has sufficient variation
   - Verify anomaly injection in test periods

## Contributing

1. Follow PEP8 style guidelines
2. Add type hints to all functions
3. Include comprehensive docstrings
4. Add unit tests for new features
5. Update documentation for API changes

## License

This project is developed for the Honeywell Hackathon and is intended for educational and evaluation purposes.

## Contact

For questions or issues related to this project, please refer to the hackathon documentation or contact the development team.

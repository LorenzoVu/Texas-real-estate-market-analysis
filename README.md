# Texas Real Estate Market Analysis 🏠📊

A comprehensive data analysis project examining real estate market trends, pricing patterns, and investment opportunities across Texas metropolitan areas.

## Overview

This project provides in-depth analysis of the Texas real estate market using various data sources to uncover insights into housing prices, market trends, demographic factors, and investment opportunities. The analysis covers major Texas cities including Houston, Dallas, Austin, San Antonio, and Fort Worth.

## Features

- **Market Trend Analysis**: Historical price trends and market performance metrics
- **Geographic Analysis**: City-by-city and neighborhood-level market comparisons  
- **Investment Insights**: ROI calculations and property value predictions
- **Demographic Correlation**: Population growth, income, and housing demand relationships
- **Interactive Visualizations**: Dynamic charts and maps for data exploration
- **Predictive Modeling**: Machine learning models for price forecasting

## Data Sources

- **MLS Data**: Multiple Listing Service data for property listings and sales
- **Census Bureau**: Demographic and economic indicators
- **Zillow API**: Property valuations and market metrics
- **Texas A&M Real Estate Center**: Market reports and statistics
- **Economic Data**: Employment rates, GDP, and regional economic indicators

## Project Structure

```
Texas-real-estate-market-analysis/
├── data/
│   ├── raw/                    # Original datasets
│   ├── processed/              # Cleaned and transformed data
│   └── external/               # External data sources
├── notebooks/
│   ├── exploratory/            # Initial data exploration
│   ├── analysis/               # Main analysis notebooks
│   └── modeling/               # Predictive modeling
├── src/
│   ├── data_processing/        # Data cleaning and transformation
│   ├── analysis/               # Analysis functions
│   ├── visualization/          # Plotting and visualization utilities
│   └── modeling/               # ML models and predictions
├── reports/
│   ├── figures/                # Generated plots and charts
│   └── final_report.md         # Comprehensive analysis report
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.8 or higher
- pip package manager
- Git

### Installation

1. Clone the repository:
```bash
git clone https://github.com/LorenzoVu/Texas-real-estate-market-analysis.git
cd Texas-real-estate-market-analysis
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set up environment variables (create `.env` file):
```bash
ZILLOW_API_KEY=your_zillow_api_key
CENSUS_API_KEY=your_census_api_key
```

## Usage

### Data Collection

Run the data collection scripts to gather the latest market data:

```bash
python src/data_processing/collect_data.py
```

### Analysis

Execute the main analysis pipeline:

```bash
python src/analysis/run_analysis.py
```

### Jupyter Notebooks

Explore the interactive analysis notebooks:

```bash
jupyter notebook notebooks/
```

Start with `notebooks/exploratory/01_initial_exploration.ipynb` for an overview of the data and key findings.

### Generate Reports

Create the final analysis report:

```bash
python src/generate_report.py
```

## Key Findings

*This section will be updated with major insights from the analysis*

- Market trends and seasonal patterns
- Regional price variations and growth rates  
- Correlation between economic indicators and housing prices
- Investment opportunity recommendations

## Methodology

### Data Processing
1. **Data Collection**: Automated scripts to gather data from multiple sources
2. **Data Cleaning**: Remove duplicates, handle missing values, standardize formats
3. **Feature Engineering**: Create derived metrics and indicators
4. **Data Validation**: Quality checks and consistency verification

### Analysis Approach
1. **Exploratory Data Analysis**: Statistical summaries and initial insights
2. **Trend Analysis**: Time series analysis of price movements
3. **Geographic Analysis**: Spatial analysis of market variations
4. **Predictive Modeling**: Machine learning models for forecasting
5. **Visualization**: Interactive charts and dashboards

## Technologies Used

- **Python**: Main programming language
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib/Seaborn**: Data visualization
- **Plotly**: Interactive visualizations
- **Scikit-learn**: Machine learning models
- **Jupyter**: Interactive development environment
- **Folium**: Geographic visualization

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Follow PEP 8 style guidelines
- Add docstrings to all functions
- Include unit tests for new features
- Update documentation as needed

## Data Privacy and Ethics

This project adheres to data privacy best practices:
- All personal information is anonymized
- Public datasets are used where possible
- Data usage complies with source terms of service
- No individual property owner information is disclosed

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

**Lorenzo Vu**
- GitHub: [@LorenzoVu](https://github.com/LorenzoVu)
- Email: [Your Email]
- LinkedIn: [Your LinkedIn Profile]

## Acknowledgments

- Texas A&M Real Estate Center for market data and insights
- U.S. Census Bureau for demographic data
- Zillow for property valuation data
- Open source community for tools and libraries

## Roadmap

- [ ] Add more Texas cities to the analysis
- [ ] Implement real-time data updates
- [ ] Create interactive web dashboard
- [ ] Add commercial real estate analysis
- [ ] Develop mobile app for insights
- [ ] Integration with additional data sources

---

*Last updated: [Current Date]*
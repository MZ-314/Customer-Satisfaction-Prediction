# Customer Satisfaction Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-App-red.svg)
![Status](https://img.shields.io/badge/Status-Complete-success.svg)

## 📋 Project Overview

This project develops machine learning models to **predict customer satisfaction ratings (1-5)** for support tickets using ticket metadata and customer demographics. Built on a dataset of **8,469 customer support tickets** (2,769 with satisfaction ratings), the study employs Random Forest and Logistic Regression to uncover patterns in customer experience.

Additionally, an interactive **Streamlit web application** enables real-time satisfaction predictions for new support tickets.

## 🎯 Objectives

- **Predict Satisfaction**: Build ML models to forecast customer ratings (1-5 scale)
- **Identify Key Drivers**: Determine which factors most influence satisfaction
- **Enable Proactive Service**: Provide actionable insights for improving customer experience
- **Deploy Interactive Tool**: Create user-friendly prediction interface
- **Compare Algorithms**: Evaluate Random Forest vs Logistic Regression performance

## 🔬 Key Findings

### Model Performance
- **Random Forest**:
  - Training Accuracy: **100%**
  - Testing Accuracy: **19.74%**
  - Severe overfitting detected (80% gap)
  
- **Logistic Regression**:
  - Training Accuracy: **24.25%**
  - Testing Accuracy: **19.86%**
  - Better generalization (4.4% gap)

### Critical Insights
- **Low Accuracy (~20%)** indicates satisfaction depends on factors beyond basic ticket metadata
- Both models perform near **random chance baseline** for 5-class problem
- **Feature limitations** prevent accurate predictions with current data

### Feature Importance (Random Forest)
1. **Customer Age**: 23.50% - Most predictive demographic factor
2. **Product Purchased**: 22.76% - Product-specific patterns detected
3. **Ticket Subject**: 18.53% - Issue type influences satisfaction
4. **Ticket Priority**: 15.67% - Urgency affects outcomes
5. **Ticket Type**: 10.49% - Category provides some signal
6. **Ticket Channel**: 5.33% - Communication medium less important
7. **Customer Gender**: 3.71% - Minimal gender-based differences

### Dataset Characteristics
- **Total Tickets**: 8,469
- **Tickets with Ratings**: 2,769 (32.7%)
- **Satisfaction Distribution**: Balanced across all 5 ratings
- **Most Common Channels**: Email (25.3%), Phone, Chat, Social media
- **Top Issues**: Technical problems, Refund requests, Billing inquiries
- **Age Range**: 18-80 years (mean: 44 years)

## 🛠️ Technologies & Tools

**Core Technologies:**
- **Language**: Python 3.8+
- **Framework**: Streamlit (Web App)
- **ML Libraries**: Scikit-learn
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn

**Machine Learning:**
- RandomForestClassifier
- LogisticRegression
- StandardScaler
- LabelEncoder

**Development:**
- Jupyter Notebook
- Google Colab
- VS Code

## 📂 Project Structure

```
Customer-Satisfaction-Prediction/
├── charts/                          # Visualizations
│   ├── Customer_satisfaction_rating_distribution.png
│   ├── confusion_matrix_random_forest.png
│   ├── confusion_matrix_logistic_regression.png
│   ├── feauture_importance_ranodm_forest.png
│   ├── model_comparison.png
│   ├── customer_age_distribution.png
│   ├── customer_gender_distribution.png
│   ├── ticket_channel_distribution.png
│   ├── ticket_type_distribution.png
│   ├── ticket_priority_distribution.png
│   ├── ticket_status_distribution.png
│   ├── top10_products_with_support_tickets.png
│   ├── top10_common_ticket_issues.png
│   ├── Average_customer_satisfaction_by_gender.png
│   ├── gender_wise_product_preferences.png
│   ├── number_of_tickets_raised_by_age_group.png
│   └── distribution_of_ticket_types_by_customer.png
├── codes/                           # Source code
│   ├── Customer_Satisfaction_Prediction.ipynb
│   └── app.py                       # Streamlit application
├── data/                            # Dataset
│   └── customer_support_tickets.csv
├── models/                          # Trained models
│   ├── random_forest_model.pkl
│   ├── logistic_regression_model.pkl
│   ├── scaler.pkl
│   └── label_encoders.pkl
├── docs/                            # Documentation
│   ├── Customer Satisfaction Prediction.pdf
│   └── Customer_Satisfaction_Prediction_report.pdf
├── .gitignore
├── README.md
└── requirements.txt
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- pip package manager
- Git

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/MZ-314/Customer-Satisfaction-Prediction.git
cd Customer-Satisfaction-Prediction
```

2. **Create a virtual environment** (recommended)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

### Usage

#### Running the Jupyter Notebook

```bash
jupyter notebook codes/Customer_Satisfaction_Prediction.ipynb
```

Execute cells sequentially to:
- Perform exploratory data analysis
- Train machine learning models
- Generate visualizations
- Evaluate model performance

#### Running the Streamlit Web App

```bash
cd codes
streamlit run app.py
```

The application will open in your browser at `http://localhost:8501`

**Using the Web App:**
1. Enter customer and ticket information in the form
2. Click "Predict Customer Satisfaction"
3. View predictions from both Random Forest and Logistic Regression
4. See ensemble average and interpretation

## 📊 Methodology

### 1. Data Collection
- **Source**: Customer support ticketing system
- **Records**: 8,469 total tickets
- **Labeled Data**: 2,769 tickets with satisfaction ratings (closed tickets only)

### 2. Exploratory Data Analysis
- Distribution analysis across all features
- Satisfaction patterns by demographics
- Ticket characteristics exploration
- Gender and age-based preferences
- Product and issue frequency analysis

### 3. Data Preprocessing
- **Filtering**: Retained only closed tickets with ratings
- **Feature Selection**: 7 key features identified
- **Categorical Encoding**: Label encoding for categorical variables
- **Feature Scaling**: StandardScaler normalization
- **Train-Test Split**: 70-30 stratified split

### 4. Model Development
- **Random Forest**: Ensemble of 100 decision trees
- **Logistic Regression**: Multinomial classification
- **Cross-validation**: Stratified sampling maintained

### 5. Evaluation Metrics
- Accuracy score
- Precision, Recall, F1-score
- Confusion matrix analysis
- Feature importance ranking
- Overfitting assessment

## 📈 Visualizations

The project includes 17 comprehensive visualizations:

**Distribution Analysis:**
- Customer satisfaction rating distribution
- Customer age and gender distributions
- Ticket status, type, priority, channel distributions

**Business Insights:**
- Top 10 products with most tickets
- Top 10 common issues
- Satisfaction by gender
- Gender-based product preferences
- Tickets by age group
- Ticket types by customer age

**Model Performance:**
- Confusion matrices (both models)
- Feature importance chart
- Model comparison (accuracy & overfitting)

## 💡 Key Insights & Recommendations

### Business Insights
1. **Age Matters**: Customer age is the strongest predictor - tailor communication styles
2. **Product-Specific**: Certain products (Canon EOS, GoPro Hero) need focused support
3. **Channel Neutral**: Email, phone, chat perform similarly - prioritize quality over medium
4. **Gender Equity**: Satisfaction is gender-neutral - maintain consistent service

### Model Insights
1. **Feature Limitation**: Current metadata insufficient for accurate prediction
2. **Overfitting Risk**: Complex models memorize without richer features
3. **Baseline Challenge**: ~20% accuracy barely exceeds random chance (5-class problem)

### Recommendations for Improvement

**Data Enrichment:**
- Add resolution quality metrics
- Capture customer effort scores
- Include agent performance data
- Implement sentiment analysis on ticket text
- Track resolution time vs expectations
- Monitor interaction count per ticket

**Advanced Features:**
- Customer history and lifetime value
- Previous satisfaction ratings
- Product usage patterns
- Seasonal and temporal trends
- Multi-touch interaction analysis

**Model Enhancements:**
- Gradient boosting (XGBoost, LightGBM)
- Neural networks for text analysis
- Ensemble methods combining multiple models
- Ordinal classification techniques
- Natural Language Processing for descriptions

**Business Actions:**
1. Focus on age-appropriate communication strategies
2. Improve documentation for high-ticket products
3. Invest in agent training over channel expansion
4. Implement proactive intervention for predicted low satisfaction
5. Collect richer quality and outcome metrics

## 🔍 Challenges & Limitations

### Data Limitations
- **Limited Features**: Only basic ticket metadata available
- **Sample Size**: 2,769 labeled samples may be insufficient
- **Missing Context**: No resolution quality or agent performance data
- **Text Exclusion**: Ticket descriptions not analyzed (NLP required)

### Model Limitations
- **Low Accuracy**: ~20% performance near random baseline
- **Overfitting**: Random Forest memorizes training data
- **Linear Constraints**: Logistic Regression too simple for complex patterns
- **Class Difficulty**: 5-class prediction inherently challenging

### Practical Constraints
- Satisfaction only available for closed tickets
- Cannot predict during active ticket handling
- Limited temporal feature engineering
- No customer history integration

## 🔮 Future Scope

### Short-term Improvements
- Implement sentiment analysis on ticket descriptions
- Add temporal features (resolution time, response speed)
- Incorporate customer history metrics
- Optimize hyperparameters extensively

### Long-term Enhancements
- Real-time prediction during ticket handling
- Multi-modal analysis (text + structured data)
- Integration with CRM systems
- Automated intervention triggers
- A/B testing of support strategies
- Longitudinal satisfaction tracking

### Research Directions
- Ordinal regression approaches
- Deep learning for text analysis
- Reinforcement learning for intervention strategies
- Causal inference for support practices
- Transfer learning across product lines

## 🎓 Educational Value

This project demonstrates:
- End-to-end ML pipeline development
- Handling imbalanced and limited data
- Model comparison and evaluation
- Overfitting detection and mitigation
- Feature importance interpretation
- Deployment with Streamlit
- Real-world business problem solving

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Mustafiz Ahmed**
- UMID: 05072548678
- Project Period: July 2025 - January 2026
- Organization: Unified Mentor Private Limited

## 🙏 Acknowledgments

- Unified Mentor for project guidance and support
- Customer support ticketing system for data access
- Scikit-learn and Streamlit communities
- Open-source Python ecosystem

## 📧 Contact

For questions, suggestions, or collaboration opportunities, please open an issue in this repository.

---

⭐ **Note**: While model accuracy is currently low (~20%), this project provides valuable insights into the complexity of predicting customer satisfaction and highlights the critical importance of feature engineering and comprehensive data collection in machine learning applications.

⭐ If you find this project useful or educational, please consider giving it a star!
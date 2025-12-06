# Stroke Risk Assessment - Complete Package

A complete machine learning pipeline for stroke risk prediction with a professional Streamlit web application.

## 📁 Package Contents

- **`cerebral-stroke-combined.ipynb`** - Complete Jupyter notebook with ML pipeline
- **`app.py`** - Streamlit web application
- **`*.pkl`** - Trained model files
- **`requirements.txt`** - Python dependencies
- **`README.md`** - This documentation

## 🚀 Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Run the App
```bash
streamlit run app.py
```

### 3. Open Your Browser
Go to `http://localhost:8501`

## 📊 Features

### **Machine Learning Pipeline:**
- ✅ **Complete EDA** - Exploratory data analysis with visualizations
- ✅ **Data Preprocessing** - Missing value handling, encoding, scaling
- ✅ **Feature Engineering** - Age groups, BMI categories, interaction terms
- ✅ **Model Training** - Multiple algorithms with cross-validation
- ✅ **Model Evaluation** - Comprehensive metrics and visualizations
- ✅ **Threshold Optimization** - Medical-grade sensitivity tuning

### **Web Application:**
- ✅ **Interactive Interface** - Professional medical UI
- ✅ **Real-time Predictions** - Instant stroke risk assessment
- ✅ **Risk Categorization** - Low/Medium/High risk levels
- ✅ **Feature Importance** - Top risk factors analysis
- ✅ **Medical Recommendations** - Actionable health advice
- ✅ **Responsive Design** - Works on desktop and mobile

## 🏥 Medical Features

### **Risk Categories:**
- 🟢 **Low Risk**: < 30% probability
- 🟡 **Medium Risk**: 30-70% probability
- 🔴 **High Risk**: > 70% probability

### **Risk Factors Analyzed:**
- Age (most important factor)
- Hypertension
- Heart disease
- Smoking status
- BMI categories
- Glucose levels
- Gender differences
- Lifestyle factors

### **Model Performance:**
- **Algorithm**: Logistic Regression with balanced class weights
- **ROC-AUC**: ~0.83 (realistic and trustworthy)
- **Threshold**: 0.3 (optimized for medical sensitivity)
- **Features**: 16 engineered features

## 🔧 Technical Details

### **Model Architecture:**
- **Preprocessing**: Missing value imputation, categorical encoding
- **Feature Engineering**: Derived features, interaction terms
- **Model**: Logistic Regression with class balancing
- **Validation**: Stratified k-fold cross-validation
- **Deployment**: Scikit-learn Pipeline with joblib serialization

### **Data Pipeline:**
1. **Data Loading** - CSV import with validation
2. **EDA** - Comprehensive exploratory analysis
3. **Preprocessing** - Systematic data cleaning
4. **Feature Engineering** - Domain-specific feature creation
5. **Model Training** - Multiple algorithm comparison
6. **Evaluation** - Medical-grade performance metrics
7. **Deployment** - Production-ready pipeline

## 📱 Usage Instructions

### **For Healthcare Professionals:**
1. Input patient demographics and medical history
2. Enter health metrics (BMI, glucose levels)
3. Click "Assess Stroke Risk"
4. Review risk category and probability
5. Check top risk factors
6. Follow medical recommendations

### **For Researchers:**
1. Run the complete notebook for model development
2. Modify parameters for different datasets
3. Experiment with different algorithms
4. Analyze feature importance
5. Validate on external datasets

## 🛡️ Medical Disclaimer

This tool is for educational and research purposes only. It should not replace professional medical advice, diagnosis, or treatment. Always consult with qualified healthcare professionals for medical decisions.

## 🔄 Workflow

### **Development Workflow:**
1. **Notebook** → Train and evaluate models
2. **Model Saving** → Export trained models
3. **App Development** → Create Streamlit interface
4. **Testing** → Validate predictions
5. **Deployment** → Run production app

### **Usage Workflow:**
1. **Input** → Patient information
2. **Processing** → ML pipeline execution
3. **Prediction** → Risk assessment
4. **Output** → Risk category and recommendations
5. **Action** → Medical decision support

## 📈 Performance Metrics

- **Accuracy**: Balanced across classes
- **Sensitivity**: Optimized for stroke detection
- **Specificity**: Maintained for false positive control
- **ROC-AUC**: Cross-validated performance
- **Precision-Recall**: Medical decision support

## 🔧 Troubleshooting

### **Common Issues:**
- **Model not found**: Ensure notebook is run completely
- **Import errors**: Install all requirements
- **Prediction errors**: Check input data format
- **Performance issues**: Verify model files exist

### **Solutions:**
- Run the complete notebook first
- Install requirements: `pip install -r requirements.txt`
- Check file permissions
- Verify Python version compatibility

## 📞 Support

For technical issues or questions about the medical model, please refer to the notebook documentation or consult with healthcare professionals for medical guidance.

---

**Version**: 1.0  
**Last Updated**: 2025  
**License**: Educational Use  
**Medical Disclaimer**: For research and education only
"# Stroke-Predication-System" 

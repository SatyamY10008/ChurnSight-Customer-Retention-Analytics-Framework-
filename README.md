# ChurnSight: Customer Churn Analysis & Prediction

## Project Overview

This application helps businesses predict customer churn, enabling targeted retention strategies to improve satisfaction and reduce revenue loss. It uses a Gradient Boosting model for prediction and provides an analytic dashboard for actionable insights. Interactive visualizations are deployed through Streamlit for a user-friendly web app interface.

## Data Source
The Customer Churn dataset is used as the data source. [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Technologies Used

* Power BI
* Python
* Streamlit
* Pandas
* Plotly
* Scikit-learn
* SMOTEENN
* Joblib

## Key Features

- Comprehensive customer insights and churn analysis
- Transparent churn comparison and model accuracy assessment
- Streamlined prediction process via Streamlit
- Clear explanations of churn predictions and influential factors
- Actionable recommendations for retention
- Data security measures
- Interactive visualization for dynamic exploration

# Data Visualization
## Dashboard Summary

Analyze customer segmentation, usage patterns, and contract types to gain insights into churn behavior. For full experience, see the dashboard: [Power BI Dashboard](https://www.novypro.com/project/telecom-customer-churn-analysis---power-bi)

- 🎯 **Customer Segmentation:** Utilize Power BI's advanced analytics to segment customers based on various criteria such as demographics, usage behavior, and contract types, enabling targeted marketing campaigns and personalized retention strategies.
- 📈 **Churn Trend Analysis:** Employ interactive visualizations to identify trends and patterns in churn behavior over time, enabling businesses to anticipate potential churn spikes and take proactive measures to mitigate customer attrition.
- 🔒 **Data Security Measures:** Implement role-based access control, data encryption, and regular security audits to ensure the confidentiality and integrity of customer data, fostering trust and compliance with data protection regulations.
- 📊 **Performance Metrics Tracking:** Track key performance indicators (KPIs) such as churn rate, customer lifetime value (CLV), and customer acquisition cost (CAC) to evaluate the effectiveness of retention efforts and optimize resource allocation.

<img width="1283" alt="D1" src="https://github.com/Vatanak8/Telecom-Customer-Churn-Analysis-Prediction/assets/95983559/358b66f7-d7b9-439f-ad14-60cdc9c13ae1">

## Customer Profile Overview

- 👤 **Customer ID:** Unique identifier facilitating personalized engagement and loyalty programs for enhanced customer experience.
- 🔄 **Churn Index:** Dynamic metric gauging the propensity of customers to churn, enabling proactive retention measures and revenue protection.
- 💰 **Total Charge:** Financial indicator reflecting customer value and profitability, guiding pricing strategies and targeted promotions.
- 🛡️ **Risk Level:** Visualize churn risk levels to prioritize retention efforts and allocate resources effectively for maximum impact.
- 📝 **Personal Details:** Dive into demographic insights such as age, gender, and location to tailor offerings and communication channels to specific customer segments.
- 📄 **Contract Details:** Understand contract specifics like type, duration, and terms to optimize renewal strategies and minimize churn risk.
- 💼 **Additional Insights:** Explore service usage patterns, feedback, and engagement metrics to craft personalized retention strategies and foster long-term loyalty.

<img width="1097" alt="D2" src="https://github.com/Vatanak8/Telecom-Customer-Churn-Analysis-Prediction/assets/95983559/ebf72061-41a8-4171-a359-29c5d0b51e85">

## Customer Churn Reasons Overview

- 💰 **Total Charge Analysis:** Understand how spending habits influence churn, aiding in pricing adjustments and retention planning.
- 💵 **Total Charge of Risk Customers:** See how much revenue is at stake from high-risk customer churn, guiding targeted retention efforts.
- 🛡️ **Risk Group Distribution:** Get a clear picture of customer risk levels to prioritize retention resources effectively.
- 📈 **Number of Risky Customers:** Know the number of customers at risk and their financial impact, aiding in resource allocation.
- 🔄 **Churn Reason Analysis:** Identify why customers churn to address underlying issues and improve retention strategies.

<img width="1100" alt="D3" src="https://github.com/Vatanak8/Telecom-Customer-Churn-Analysis-Prediction/assets/95983559/9bc78c2d-3d32-4bd1-a08f-0d6f43051d05">

###### See Full Dashboard: [Power BI Dashboard](https://www.novypro.com/project/telecom-customer-churn-analysis---power-bi)

# Model Prediction - Streamlit Web App

Explore the Streamlit web app featuring a robust churn prediction model. Predict churn probabilities and optimize retention strategies with a user-friendly interface and actionable insights.

**Try it out! [Churn Prediction App](https://telecom-customer-churn-analysis-prediction.streamlit.app/)**

#### Prediction Options
*Choose between online prediction for individual customers or batch prediction for multiple customer records. Get real-time insights or analyze churn in bulk, with detailed explanations and recommendations provided for both modes.*
![WA1 - 2 Prediction Option](https://github.com/Vatanak8/Telecom-Customer-Churn-Analysis-Prediction/assets/95983559/96aecb33-c24c-45e8-b7e6-e23144b5a00c)

## Benefits

- Improved customer retention
- Enhanced decision making
- Cost savings
- Competitive advantage

## Challenge & Limitations

Potential bias in model predictions, challenges in interpreting complex model decisions, and the need for continuous updates to address evolving customer behavior.

## How It Works

1. Choose prediction mode: online or batch
2. Input customer data
3. View prediction results
4. Take action based on insights
5. Download results if needed

**[Let's test it together!!](https://telecom-customer-churn-analysis-prediction.streamlit.app/)**

#### I. Online Prediction
*Predict churn for individual customers in real time.*
![WA2 - Online Prediction](https://github.com/Vatanak8/Telecom-Customer-Churn-Analysis-Prediction/assets/95983559/a6284582-db9c-49a2-8193-fd54fca9c09d)

#### Online Explanation & Recommendation
*Receive detailed explanations and actionable recommendations based on individual predictions.*
![WA3 - Online Result Explanation   Recommendation](https://github.com/Vatanak8/Telecom-Customer-Churn-Analysis-Prediction/assets/95983559/7dfbc100-ab69-45cc-a0e4-29eeb410c900)

#### II. Batch Prediction & Predicted Report Download (.csv)
*Bulk churn prediction with the option to download the results in CSV format.*
![WA4 - Batch Prediction + Download](https://github.com/Vatanak8/Telecom-Customer-Churn-Analysis-Prediction/assets/95983559/319e3e88-a8c1-4f3a-8399-36c7e7175167)

#### Batch Explanation & Recommendation
*Get comprehensive insights and recommendations for multiple customer records simultaneously.*
![WA5 - Batch Result Explanation](https://github.com/Vatanak8/Telecom-Customer-Churn-Analysis-Prediction/assets/95983559/ec6c6007-51c1-418d-8200-b0128014358e)

## Installation

1. Clone Repository:
    ```bash
    git clone <your-repo-url>
    ```
2. Environment Setup:
    ```bash
    pip install -r requirements.txt
    ```
3. Launch App:
    ```bash
    streamlit run app.py
    ```

## Project Structure

*   `data/`: Raw telecom datasets
*   `models/`: Gradient Boosting model files
*   `code/`: Scripts for data processing and modeling
*   `app.py`: Core Streamlit application code

---

For questions or feedback, please open an issue in the repository.

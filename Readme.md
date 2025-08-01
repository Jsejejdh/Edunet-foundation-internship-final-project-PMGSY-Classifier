# PMGSY-Classifier 

##  Project Title
**Intelligent Classification of Rural Infrastructure Projects under PMGSY Schemes using IBM Watsonx.ai Studio AutoAI**

##  Problem Statement
The Pradhan Mantri Gram Sadak Yojana (PMGSY) is a rural road development initiative launched by the Government of India. Over the years, it has evolved through multiple schemes like PMGSY-I, PMGSY-II, PMGSY-III, and RCPLWEA. Efficient classification of road/bridge construction projects into these schemes is vital for monitoring, budget allocation, and policy analysis. Manual classification is slow and error-prone.

This project aims to **train and deploy a machine learning model** that can automatically classify infrastructure projects into their correct PMGSY scheme using physical and financial attributes.

##  Proposed Solution
Using IBM Watsonx.ai Studio’s AutoAI, a multi-class classification model was trained on the official PMGSY dataset. The system allows users to input new project data and receive:
- Predicted scheme (e.g., PMGSY-II)
- Confidence score for the prediction

##  System Requirements
- IBM Cloud Lite Account
- IBM Watsonx.ai Studio (AutoAI enabled)
- AI Kosh PMGSY Dataset (CSV)

##  Dataset
**Source:** [AI Kosh – PMGSY Dataset](https://aikosh.indiaai.gov.in/web/datasets/details/pradhan_mantri_gram_sadak_yojna_pmgsy.html)  
The dataset includes:
- State and District
- Number of road works and bridges sanctioned
- Project cost and year

##  Model & Deployment
- **Model Type:** Multi-Class Classification
- **Best Algorithm Chosen:** Random Forest Classifier
- **Platform:** IBM Watsonx.ai AutoAI
- **Deployment:** Successful — Predict interface enabled for testing

##  How It Works
1. Upload or enter project data in the test interface.
2. Click **Predict**.
3. View the predicted PMGSY scheme and confidence score.

##  Sample Result

| Input Example                          | Predicted Scheme | Confidence |
|----------------------------------------|------------------|------------|
| Bihar, Gaya, 3 roads, ₹10L, 1 bridge   | PMGSY-II         | 92.4%      |

##  Future Scope
- Add web or mobile interface for broader usage.
- Use real-time data from government portals.
- Integrate explainable AI for decision transparency.
- Extend model to other government schemes.

##  References
- [AI Kosh Dataset](https://aikosh.indiaai.gov.in/web/datasets/details/pradhan_mantri_gram_sadak_yojna_pmgsy.html)
- [IBM Watsonx.ai](https://www.ibm.com/products/watsonx-ai)
- [PMGSY Official Portal](https://pmgsy.nic.in/)
- [IndiaAI Initiative](https://indiaai.gov.in/)

##  Author

**Shreya Pandey**  
3rd year, B.Tech CSE  
Feel free to reach out for collaboration or queries!

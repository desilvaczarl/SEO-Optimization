# AI-Driven SEO Optimization Framework

## 🚀 Project Overview

This repository presents a comprehensive AI-powered SEO optimization framework developed in collaboration with **La Magnética**, a digital strategy agency based in Barcelona. The project aims to enhance organic search engine rankings through predictive modeling using machine learning and deep learning techniques.

The solution was deployed for the **VisitNavarra.es** tourism website to estimate the Google search ranking positions of web pages for specific keyword queries. This predictive approach supports smarter decision-making in keyword targeting, content strategy, and technical SEO improvements.

---

## 📈 Key Objectives

- Predict the **ranking position** of webpages in Google search results.
- Use **AI and Machine Learning** to automate SEO analysis and simulate optimization scenarios.
- Provide **interpretable, actionable insights** using SHAP for model transparency.
- Enhance strategic SEO decision-making for clients of La Magnética.

---

## 🧠 Technologies & Tools Used

- **Python** (pandas, scikit-learn, XGBoost, TensorFlow)
- **SentenceTransformers** for semantic embeddings
- **Google Search Console (GSC)** data
- **Screaming Frog SEO Spider** crawl data
- **SHAP** (SHapley Additive exPlanations)
- Evaluation metrics: RMSE, MAE, Spearman Correlation, NDCG, CTR-weighted accuracy

---

## 🏗️ Models Developed

1. **Baseline Models**  
   - Random Forest  
   - XGBoost (Standard)

2. **Advanced Models**  
   - XGBoost with **Custom Loss Function** emphasizing top-rank prediction  
   - XGBoost with **Rank-Based Correction**  
   - **Neural Network** (proof of concept for deep learning integration)

3. **Post-Model Enhancements**  
   - Residual correction using Linear Regression  
   - Custom predictor class for streamlined deployment  

---

## 🔍 Key Findings

- Semantic similarity and keyword presence in the **title**, **H1**, and **meta description** significantly improve search ranking.
- **Over-optimization** (e.g., keyword stuffing) can harm rankings.
- SHAP analysis provided detailed interpretability into how individual features affect prediction outcomes.

---

## 📌 Strategic Recommendations

- Optimize semantic alignment between keywords and page elements (Title, H1, Meta).
- Avoid excessive repetition of keywords (especially in H2 and URL).
- Prioritize **content structure**, **readability**, and **metadata quality**.
- Use predictive SEO to test potential changes before deployment.

---

## 🔮 Future Work

- Develop a full **end-to-end neural network** for integrated content embedding and prediction.
- Implement **competitor benchmarking** using tools like Ahrefs and SEMrush.
- Scale the model to support **multi-client architecture** with CI/CD deployment.
- Integrate predictions via **API endpoints** for real-time business usage.

---

## 🏢 About La Magnética

La Magnética is a digital consulting agency providing services across SEO, SEM, data analytics, e-commerce, and digital transformation. With a presence in Spain, Germany, USA, Netherlands, Portugal, and Greece, the agency is known for its agile, data-driven, and human-centered approach.

Learn more: [lamagnetica.com](https://www.lamagnetica.com)

---

## 📄 License

This project is for academic and professional collaboration purposes. For licensing inquiries, please contact the repository owner.

---

## 🤝 Contributors

- Project by EADA students and collaborators in partnership with La Magnética  


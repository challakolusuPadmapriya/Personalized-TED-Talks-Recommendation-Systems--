# 🎤 Personalized TED Talks Recommendation System Using Machine Learning

## 📌 Project Overview

The **Personalized TED Talks Recommendation System** is a machine learning-based application developed as part of the Infosys Springboard Internship.

The system recommends TED Talks based on their content, including titles, descriptions, tags, and transcripts. It uses Natural Language Processing (NLP), TF-IDF Vectorization, and Cosine Similarity to identify talks with similar content.

The application provides an interactive interface using Streamlit, allowing users to explore TED Talks and discover relevant recommendations.

## 🎯 Project Objectives

- Develop a personalized TED Talks recommendation system.
- Collect, clean, and preprocess TED Talks dataset.
- Perform Exploratory Data Analysis (EDA).
- Apply feature engineering and text vectorization.
- Implement content-based recommendation techniques.
- Evaluate recommendation performance using standard metrics.
- Develop an interactive Streamlit web application.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| NLP | TF-IDF Vectorization |
| Similarity Measurement | Cosine Similarity |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Web Framework | Streamlit |
| Model Storage | Joblib, SciPy |
| Development Tools | VS Code, Git, GitHub |

## ⚙️ Project Modules

### Module 1: Data Collection
- Collect TED Talks dataset.
- Understand dataset structure and features.

### Module 2: Exploratory Data Analysis and Preprocessing
- Analyze dataset characteristics.
- Handle missing values and duplicates.
- Clean textual data.
- Prepare data for feature extraction.

### Module 3: Feature Engineering and Vectorization
- Extract relevant features.
- Apply TF-IDF Vectorization.
- Generate numerical text representations.
- Calculate Cosine Similarity.

### Module 4: Recommendation Engine
- Develop content-based recommendation functionality.
- Experiment with recommendation approaches.
- Generate relevant TED Talks recommendations.

### Module 5: Model Evaluation
Evaluate recommendation performance using:

- Precision@K
- Recall@K
- Normalized Discounted Cumulative Gain (NDCG)
- Mean Average Precision (MAP)

### Module 6: Streamlit Application Development
- Develop an interactive web interface.
- Provide TED Talks exploration functionality.
- Display recommended talks.
- Present talk information and relevant links.

### Module 7: Testing and Documentation
- Test dataset loading and preprocessing.
- Test recommendation functionality.
- Verify application workflow.
- Prepare project documentation and presentation.

## 🧠 Recommendation Methodology

The project primarily uses **Content-Based Filtering**.

The recommendation process follows these steps:

1. Select a TED Talk.
2. Extract its textual information.
3. Convert text into numerical features using TF-IDF.
4. Calculate similarity using Cosine Similarity.
5. Identify similar TED Talks.
6. Display the top recommended talks.

## 📂 Project Structure

```text
Personalized-TED-Talks-Recommendation-System/
│
├── dashboard/
│   └── dashboard.py
│
├── feature_output/
│   ├── ted_features.csv
│   └── feature_columns.txt
│
├── vectorization_output/
│   ├── talk_metadata.csv
│   ├── tfidf_vectorizer.joblib
│   ├── tfidf_matrix.npz
│   └── similarity_matrix.npz
│
├── recommendation/
│   ├── content_based.py
│   ├── collaborative_filtering.py
│   ├── hybrid_recommender.py
│   ├── create_user_data.py
│   └── prepare_train_test.py
│
├── module5_evaluation/
│   ├── model_comparison.csv
│   ├── detailed_evaluation.csv
│   ├── evaluation_report.txt
│   ├── precision_10.png
│   ├── recall_10.png
│   ├── ndcg_10.png
│   └── map.png
│
├── testing/
│   └── testing.py
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

*Note: This is the documented project layout. Update filenames if your final uploaded folders differ.*

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/challakolusuPadmapriya/Personalized-TED-Talks-Recommendation-System.git
```

### 2. Navigate to the Project Directory

```bash
cd Personalized-TED-Talks-Recommendation-System
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Streamlit Application

```bash
python -m streamlit run dashboard/dashboard.py
```

## 📊 Evaluation Metrics

The recommendation system is evaluated using:

- **Precision@K:** Measures the relevance of recommended talks.
- **Recall@K:** Measures how many relevant talks are retrieved.
- **NDCG@K:** Measures recommendation relevance and ranking quality.
- **MAP:** Measures average precision across recommendations.

## 🌟 Key Features

- TED Talks exploration.
- Content-based recommendations.
- TF-IDF text processing.
- Cosine similarity-based matching.
- Interactive Streamlit interface.
- Recommendation performance evaluation.

## 🔮 Future Enhancements

- Integrate advanced NLP techniques.
- Improve recommendation personalization.
- Introduce user feedback-based recommendations.
- Enhance user authentication.
- Deploy additional analytics and visualization features.

## 👩‍💻 Project Information

**Project Title:** Personalized TED Talks Recommendation System Using Machine Learning

**Internship:** Infosys Springboard Internship

**Domain:** Machine Learning and Natural Language Processing

**Programming Language:** Python

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

⭐ If you find this project useful, consider giving the repository a star on GitHub.



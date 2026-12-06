# Machine Learning: Exploring Three Data Modalities

**The University of Lahore**  
Department of Intelligent Systems  
**Course:** Introduction to Artificial Intelligence (AI-101)  
**Session:** Fall 2026

## 1. Student Details

| Information | Details |
|---|---|
| Name | Nabia Imran |
| Roll Number | 70177794 |
| Section | B |
| Course | Introduction to Artificial Intelligence |
| Instructor | Dr. Muhammad Awais |

## 2. About This Project

This repository presents a practical implementation of Machine Learning techniques across three categories of data. The main purpose is to understand how different types of information can be processed and used to develop predictive models.

The assignment covers nine individual machine learning problems, organized into three groups:

- Numerical Data
- Combined Numerical and Textual Data
- Unstructured Sequence-to-Sequence Data

Each problem involves data exploration, preparation, model development, testing, and performance evaluation.

## 3. Dataset Categories and Tasks

### Pool A – Numerical Machine Learning

This section focuses on datasets containing numerical measurements and attributes.

**A1 – Breast Cancer Classification**
- Dataset: Breast Cancer Wisconsin Diagnostic
- Goal: Determine whether a breast tumour is benign or malignant.
- Learning Approach: Binary Classification
- Algorithms: Logistic Regression, Support Vector Machine, Random Forest.
- Performance Measures: Recall, Precision, F1-score, Accuracy, ROC-AUC.

**A2 – Concrete Strength Estimation**
- Dataset: UCI Concrete Compressive Strength
- Goal: Estimate concrete strength based on material composition and curing age.
- Learning Approach: Regression
- Algorithms: Linear Regression, Polynomial/Ridge Regression, Random Forest.
- Performance Measures: MAE, RMSE, R².

**A3 – Dry Bean Classification**
- Dataset: UCI Dry Bean Dataset
- Goal: Recognize different bean varieties through their physical shape characteristics.
- Learning Approach: Seven-Class Classification
- Algorithms: Logistic Regression, SVM, Random Forest.
- Performance Measures: Macro-F1, Weighted-F1, Accuracy.

### Pool B – Combined Numerical and Textual Data

This category uses structured information together with text-based features to make predictions.

**B1 – Identification of Fake Job Advertisements**
- Dataset: EMSCAD Real or Fake Job Postings
- Goal: Distinguish genuine employment advertisements from fraudulent ones.
- Learning Approach: Binary Classification
- Algorithms: Logistic Regression, Linear SVM, Random Forest.
- Performance Measures: Fraud Precision, Recall, F1-score, PR-AUC.

**B2 – Wine Quality Score Estimation**
- Dataset: WineEnthusiast Wine Reviews
- Goal: Estimate critic ratings by examining wine descriptions and related information.
- Learning Approach: Regression
- Algorithms: Ridge Regression, Linear SVR, Gradient Boosting.
- Performance Measures: MAE, RMSE, R².

**B3 – Customer Clothing Review Analysis**
- Dataset: Women's E-Commerce Clothing Reviews
- Goal: Predict customer star ratings from written feedback and product details.
- Learning Approach: Five-Class Classification
- Algorithms: Logistic Regression, Linear SVM, Random Forest.
- Performance Measures: Macro-F1, Weighted-F1, Accuracy.

### Pool C – Sequence-to-Sequence Learning

This category explores models that generate language outputs from text or visual inputs.

**C1 – English to Urdu Language Translation**
- Dataset: OPUS-100 English–Urdu
- Goal: Convert English sentences into their Urdu equivalents.
- Learning Approach: Neural Machine Translation
- Models: GRU/LSTM Encoder-Decoder with Attention and MarianMT.
- Evaluation: BLEU and chrF.

**C2 – Automatic News Article Summarization**
- Dataset: XSum BBC News
- Goal: Produce concise summaries from lengthy news articles.
- Learning Approach: Text-to-Text Generation
- Models: LSTM/GRU Encoder-Decoder and T5.
- Evaluation: ROUGE-1, ROUGE-2 and ROUGE-L.

**C3 – Generating Captions from Images**
- Dataset: Flickr8k
- Goal: Create descriptive sentences representing the content of images.
- Learning Approach: Image-to-Text Generation
- Models: CNN Encoder and LSTM Decoder.
- Evaluation: BLEU-1, BLEU-2, BLEU-3 and BLEU-4.

## 4. Tools and Libraries

The following technologies support the implementation of this project:

- Python for programming
- Jupyter Notebook for experimentation
- Pandas and NumPy for data processing
- Scikit-learn for traditional ML algorithms
- Matplotlib and Seaborn for graphical analysis
- PyTorch / TensorFlow for neural networks
- Hugging Face for pretrained models
- GitHub for project management and version control

## 5. Implementation Process

The experiments follow a common machine learning development process:

1. Obtain and inspect the selected datasets.
2. Examine data patterns and distributions.
3. Handle missing values, duplicates and inconsistent records.
4. Convert raw information into suitable model inputs.
5. Select appropriate learning algorithms.
6. Train models using designated training data.
7. Optimize model parameters.
8. Measure performance using relevant evaluation metrics.
9. Compare predictions and interpret the outcomes.

## 6. Repository Organization

The project is divided into nine directories according to their dataset identifiers.

```text
AI101-ML-Assignment-70177794/
│
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
│
├── A1_Breast_Cancer/
├── A2_Concrete_Strength/
├── A3_Dry_Bean/
│
├── B1_Fake_Job_Postings/
├── B2_Wine_Reviews/
├── B3_Clothing_Reviews/
│
├── C1_English_Urdu_Translation/
├── C2_News_Summarisation/
└── C3_Image_Captioning/
```

Individual directories contain their corresponding notebooks, experimental outputs, report documents, visualizations and dataset retrieval instructions.

## 7. Running the Experiments

To execute the project:

**Step 1:** Download or clone this repository.

**Step 2:** Install the required dependencies.

```bash
pip install -r requirements.txt
```

**Step 3:** Retrieve the relevant datasets using the instructions provided in their respective folders.

**Step 4:** Launch Jupyter Notebook and open the required `.ipynb` file.

**Step 5:** Execute the notebook cells in their correct order to reproduce the experiments.

## 8. Project Objective

Through these experiments, the project aims to develop practical understanding of different machine learning approaches, compare their predictive capabilities, and explore how numerical, textual and visual information can be transformed into meaningful outputs.

## 9. Student and Repository Information

- **Student:** Nabia Imran
- **Registration Number:** 70177794
- **University:** The University of Lahore
- **Department:** Intelligent Systems
- **Course:** AI-101

**GitHub Repository:**https://github.com/nabiam28/A1-assignment-ML/edit/main/README.md.# A1-assignment-ML
NINE MODALITIES

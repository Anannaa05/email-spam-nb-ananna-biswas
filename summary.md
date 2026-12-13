# Email Spam Classification Using Naive Bayes

### 1. Problem and Dataset
The goal of this project is to classify emails as Spam or Ham using Naive Bayes algorithms. The dataset contains 5,640 email messages, including 4,072 Ham and 1,568 Spam emails.

### 2. Preprocessing
The email texts were converted to lowercase, URL fragments were replaced with a common token, and punctuation was removed. The texts were tokenized, and common stopwords were removed while keeping negation words. The dataset was divided into 80% training data and 20% testing data.

### 3. Models Used
Four Naive Bayes experiments were performed:

- Model A: CountVectorizer + MultinomialNB
- Model B: TF-IDF + MultinomialNB
- Model C: Binary CountVectorizer + BernoulliNB
- Model D: Numerical features + GaussianNB

### 4. Best Result
Model A performed best overall, achieving:

- Accuracy: 97.78%
- Precision: 98.01%
- Recall: 93.95%
- F1-score: 95.94%
- ROC-AUC: 0.9876

### 5. Three Key Findings
1. Model A achieved the highest F1-score, while Model B achieved the highest ROC-AUC and PR-AUC.
2. Word frequency was more useful than binary word presence for this dataset.
3. GaussianNB performed poorly because numerical features could not capture detailed information from email text.

### 6. Limitation
The dataset may not represent modern spam emails because spam language and techniques change over time. Also, the dataset contains more Ham emails than Spam emails.

### 7. Conclusion
Overall, CountVectorizer with MultinomialNB was the most effective model for this email spam classification project.
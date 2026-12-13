# Email Spam Classification Using Naive Bayes

## Project Description
This project focuses on classifying emails into two categories: Spam and Ham using four Naive Bayes models.

## Author
Ananna Rani Biswas

## Dataset

- **Dataset Name:** Emails for Spam or Ham Classification
- **Dataset Page:** SpamAssassin (Kaggle)
- **File Used:** email_text.csv
- **Original Source:** Apache SpamAssassin Public Mail Corpus
- **Total Emails:** 5,640
  - Ham: 4,072 (72.20%)
  - Spam: 1,568 (27.80%)
- **Columns:** label, text
- **Labels:** 0 = Ham, 1 = Spam
- **License:** Apache 2.0

The dataset contains processed email text used for spam and ham classification.

Dataset Source: https://www.kaggle.com/datasets/bayes2003/emails-for-spam-or-ham-classification-spamassassin

## Target Labels
- 0 = Ham (Not Spam)
- 1 = Spam

## Methods Used

### Data Preprocessing
- Converted text to lowercase.
- Replaced URL fragments with a common token.
- Removed punctuation and unnecessary symbols.
- Removed common stopwords while keeping negation words.
- Split the dataset into 80% training and 20% testing data.

### Models
1. CountVectorizer + MultinomialNB
2. TF-IDF + MultinomialNB
3. Binary CountVectorizer + BernoulliNB
4. Numerical Features + GaussianNB

## Results

Model A (CountVectorizer + MultinomialNB) achieved the best F1-score.

| Metric | Score |
|---|---:|
| Accuracy | 97.78% |
| Precision | 98.01% |
| Recall | 93.95% |
| F1-score | 95.94% |
| ROC-AUC | 0.9876 |

## Project Files
- `notebook.ipynb` – Complete project code and analysis.
- `summary.md` – One-page project summary.
- `README.md` – Project information and instructions.
- `requirements.txt` – Required Python packages.

## How to Run
1. Clone or download this repository.
2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Keep `email_text.csv` in the project folder.
4. Open the Jupyter Notebook.
5. Run the cells from top to bottom.

## Note
This project is developed for educational purposes as part of a machine learning assignment.
# Movie Genre Classification

Predicts the genre of a movie from its title and plot summary.

## Dataset
IMDb Genre Classification dataset with 27 genres.
The data is imbalanced: drama has 13,613 movies, war has only 132.

## Approach
1. Combine title and plot into one text field
2. Split the training data: 80% train, 20% validation (stratified)
3. Convert text to TF-IDF features (unigrams and bigrams)
4. Train and compare three classifiers
5. Evaluate the best model on the test data

## Results
| Model | Validation Accuracy |
|---|---|
| Naive Bayes | 54.19% |
| Logistic Regression | __% |
| Linear SVM | __% |

Best model: __
Test accuracy: __%

## How to Run
1. Install: `pip install pandas scikit-learn joblib`
2. Put `train_data.txt` and `test_data_solution.txt` in the same folder
3. Run: `python movie_genre.py`

## Tech Stack
Python, pandas, scikit-learn, joblib
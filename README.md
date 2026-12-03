# COM5508 Media Data Analytics — Tutorials

Seven hands-on Python notebooks for **COM5508 Media Data Analytics**, a postgraduate course in the [Department of Media and Communication](https://www.cityu.edu.hk/com/), [City University of Hong Kong](https://www.cityu.edu.hk/) (Spring 2019). I designed and taught these weekly tutorials as the course's Teaching Assistant.

The tutorials follow one real dataset, the [IMDB 5000 movies](https://www.kaggle.com/carolzhangdc/imdb-5000-movie-dataset), through exploration, regression, classification and clustering. They then move to text: topic models of journal abstracts and sentiment in film reviews. A closing demo puts the whole pipeline together.

## Tutorials

| Notebook | Topic | What students do | Libraries |
| --- | --- | --- | --- |
| [L4 · NumPy, Pandas and Matplotlib](L4-Tutorial-Numpy%2C%20Pandas%20and%20Matplotlib.ipynb) | Exploring data | Load the IMDB 5000 table, log-transform skewed counts, plot distributions, compare mean scores across categories | pandas, numpy, matplotlib |
| [L5 · Regression](L5-Tutorial-Regression.ipynb) | Regression | Linear regression on raw vs. logged and standardized features, OLS summaries, SGD with and without scaling, logistic regression and LDA | scikit-learn, statsmodels |
| [L6 · Classification](L6-Tutorial-Classification.ipynb) | Classification | Bin scores into five bands, set a majority-class baseline, train decision trees, compare with a neural network, logistic regression and random forest under 10-fold CV | scikit-learn, graphviz |
| [L7 · Clustering](L7-Tutorial-Clustering.ipynb) | Clustering | Segment films with K-means and DBSCAN, compare solutions with the Davies–Bouldin index | scikit-learn, matplotlib |
| [L9 · Topic Modeling with LDA](L9-Tutorial-Topic%20Modeling%20with%20LDA.ipynb) | Topic modeling | Fit a 10-topic LDA model on *Journal of Computer-Mediated Communication* abstracts and read its topic–word and document–topic tables | scikit-learn |
| [L10 · Semantic Analysis](L10-Tutorial-Semantic%20Analysis.ipynb) | Sentiment analysis | Train a Naive Bayes classifier on NLTK's `movie_reviews` corpus and inspect its most informative words | nltk |
| [Demo · Predicting IMDB Scores](COM5508-Demo-Predicting%20IMDB%20Scores.ipynb) | End-to-end capstone | Frame the problem, preprocess, tune a random forest with grid-search CV, and test whether more features help | scikit-learn |

## Running the notebooks

1. Install [Anaconda](https://www.anaconda.com/) (Python 3) and start Jupyter Notebook.
2. Download `movie_metadata.csv` from the [IMDB 5000 Movie Dataset](https://www.kaggle.com/carolzhangdc/imdb-5000-movie-dataset) on Kaggle and place it beside the notebooks.
3. For L6, install Graphviz:

   ```bash
   conda install python-graphviz
   ```

4. For L10, download the NLTK corpus from Python:

   ```python
   import nltk
   nltk.download('movie_reviews')
   ```

## Repository contents

- `*.ipynb` — the seven tutorial notebooks
- `index.html` — the course page, served with GitHub Pages

## Reuse

Instructors are welcome to adapt these tutorials for their own courses.

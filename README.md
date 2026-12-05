# 📚 Book Recommender System (Notebook)

A Jupyter notebook that builds a book recommender with **collaborative filtering** and **k-nearest neighbours**: it suggests books that were rated similarly by the same readers.

> Looking for the version with a web app? See [Book-_recommender](https://github.com/JinxWycman/Book-_recommender).

## What the notebook does

1. Loads the **Book-Crossing** books, users and ratings tables.
2. Keeps readers with more than 200 ratings and books with at least 50 ratings.
3. Builds a **book × user** rating matrix and converts it to a sparse matrix.
4. Fits scikit-learn's `NearestNeighbors` model.
5. `recommend_book(title)` returns the 5 most similar books.
6. Saves the fitted model to `book_recommender.pkl`.

## Tech stack

Python · pandas · NumPy · SciPy · scikit-learn · Matplotlib · Seaborn · Jupyter

## Getting started

```bash
git clone https://github.com/JinxWycman/Book-Recommender-System.git
cd Book-Recommender-System

pip install pandas numpy scipy scikit-learn matplotlib seaborn jupyter
jupyter notebook "Book Recommender.ipynb"
```

**Data:** download the [Book-Crossing dataset](https://www.kaggle.com/datasets/arashnic/book-recommendation-dataset). The notebook expects `Desktop/DATA/BOOKS 2.csv`, `Users.csv` and `Ratings.csv`, so update the paths in the loading cells to where you saved them.

## Example

```python
book_pivot.index[:10]          # see which titles are available
recommend_book(book_pivot.index[65])
# -> five books that the same readers rated similarly
```

## Author

[JinxWycman](https://github.com/JinxWycman)

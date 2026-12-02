# Movie Recommendation System

A Python-based movie recommendation project built in Google Colab. The notebook explores movie and user-rating data, analyzes movie genres and ratings, and generates personalized movie recommendations for a selected user.

## Project Overview

The project works with movie metadata and user-rating information to explore viewing preferences and recommend movies. It includes:

- Loading and inspecting movie and rating datasets.
- Checking dataset structure, missing values, and unique users and movies.
- Exploring movie genres and rating patterns.
- Creating a user–movie ratings matrix.
- Using the `scikit-surprise` recommendation library as part of the recommendation workflow.
- Generating a list of recommended movies for a user.
- Exploring highly rated movies and genre distributions.

## Technologies Used

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-surprise

## Repository Structure

```text
movie-recommendation-system/
│
├── netflix_dataset.ipynb    # Main project notebook
├── movies.csv               # Movie information (if included)
├── ratings.csv              # User ratings (if included)
└── README.md
```

> The notebook shown in the project demonstration is named `netflix_dataset.ipynb`. Update the filenames above if your uploaded dataset files use different names.

## Dataset

The notebook uses movie information and user-rating data. The visible columns include:

**Movie information**
- `movieId`
- `title`
- `genres`

**Ratings information**
- `userId`
- `movieId`
- `rating`
- `timestamp`

Make sure the dataset files required by the notebook are available in the same working directory or update the file paths in the notebook.

## Installation

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-surprise
```

If you are using Google Colab, run the installation command in a notebook cell:

```python
!pip install scikit-surprise
```

## How to Run

1. Clone or download this repository.
2. Open `netflix_dataset.ipynb` in Jupyter Notebook or upload it to Google Colab.
3. Upload the required movie and ratings CSV files.
4. Check that the dataset paths in the notebook are correct.
5. Run the notebook cells from top to bottom.

## Example Output

The notebook demonstrates recommendation output for a selected user, including a list of movie titles and their genres. It also explores genre counts and highly rated movies.

## Project Goal

The goal is to understand how movie-rating data can be used to identify viewing preferences and build a recommendation workflow that suggests movies a user may enjoy.

## Future Improvements

- Add a simple interface using Streamlit.
- Allow users to enter a user ID and receive recommendations.
- Compare different recommendation approaches.
- Evaluate recommendation quality with suitable metrics.
- Improve handling of new users and movies (the cold-start problem).

## Author

**Sourabh**

GitHub: [Add your GitHub profile link here](https://github.com/)

---

If you find this project useful, feel free to ⭐ the repository.

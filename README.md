# Movie Recommendation System

## Overview

This project demonstrates a **Movie Recommendation System** using **Collaborative Filtering** techniques. It leverages two primary approaches:
1. **User-based Collaborative Filtering**
2. **Item-based Collaborative Filtering**

Additionally, the project employs **Matrix Factorization** using **Singular Value Decomposition (SVD)** for improving recommendations.

The system is evaluated using two metrics:
- **RMSE** (Root Mean Squared Error)
- **Precision@k** (For different values of k, such as 1, 2, and 3)

## Methodology

### Collaborative Filtering:
- **User-based Collaborative Filtering**: This method finds users who are similar to the target user and recommends items based on their preferences.
- **Item-based Collaborative Filtering**: This method finds items similar to the ones the user has rated highly and recommends those.

### Matrix Factorization (SVD):
- **SVD** decomposes the user-item interaction matrix into singular values and matrices, which can then be used to make predictions for unrated items.

### Evaluation:
- **RMSE**: Measures the difference between actual ratings and predicted ratings for the system.
- **Precision@k**: Evaluates how many of the top-k recommended movies are rated by the user, helping to assess the relevance of the recommendations.

## Dataset

### Sample Data:
The dataset consists of a small set of ratings by users for movies, along with movie details such as the title and genre.

| user_id | movie_id | rating | title              |
|---------|----------|--------|--------------------|
| 1       | 10       | 4.0    | The Matrix (1999)  |
| 1       | 20       | 3.5    | Inception (2010)   |
| 2       | 10       | 4.5    | The Matrix (1999)  |
| 2       | 30       | 2.0    | The Notebook (2004)|
| 3       | 10       | 5.0    | The Matrix (1999)  |

### File Structure:
- `Movie_Recommendation_System.ipynb`: Jupyter notebook with code for building the recommendation system.
- `README.md`: Documentation explaining the project methodology.

## How to Run

1. Clone the repository:
    ```bash
    git clone https://github.com/your-repo/movie-recommendation-system.git
    cd movie-recommendation-system
    ```

2. Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```

3. Open the Jupyter notebook:
    ```bash
    jupyter notebook Movie_Recommendation_System.ipynb
    ```

4. Run the notebook to build the movie recommendation system and evaluate the results.

## Evaluation

The model is evaluated using:
- **RMSE**: Provides a measure of how well the system predicts ratings.
- **Precision@k**: Evaluates how many of the top-k recommendations are actually rated by the user.

## Future Work

- You can expand the dataset to include more users and movies to see how the model performs on a larger scale.
- You can experiment with different numbers of SVD components to find the optimal setting for matrix factorization.


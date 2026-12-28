# Movie Recommender using Collaborative Filtering

## 1. Overview
This project recommends movies from the rating behaviour of many users, using matrix factorisation with Truncated Singular Value Decomposition (SVD). It predicts ratings for unseen movies and produces top-N lists for existing and new users.

| Item | Detail |
|---|---|
| Dataset | MovieLens (`Movie_Ratings.xlsx`) |
| Movies | 1,682, with 18 genre flags |
| Users | 943, with age, gender and occupation |
| Ratings | 100,000, on a scale of 1 to 5 |
| Sparsity | 93.7% of the user-item matrix is empty |

## 2. Files
| File | Purpose |
|---|---|
| `Movie_Recommender_Collaborative_Filtering.ipynb` | Complete notebook with code and outputs |
| `README_Movie_Recommender.md` | This document |

## 3. How to run in Google Colab
1. Open https://colab.research.google.com and upload the notebook.
2. Select Runtime > Run all.
3. Upload `Movie_Ratings.xlsx` when prompted.

## 4. Work done

### 4.1 Core project
1. **Data loading:** read the movies, users and ratings sheets.
2. **User-item matrix:** pivoted the ratings and filled missing values with 3.
3. **SVD:** fitted models with 2, 500 and 250 components and examined the U, Sigma and VT matrices.
4. **Explained variance:** 208 components reach 80%, and 250 components reach 84.7%.
5. **New user:** projected a user with five ratings into the latent space and listed recommendations.

### 4.2 Four new features added
| Feature | What it does |
|---|---|
| Top-N for any user with genre filter | `recommend_for_user(196, n=5, genre='Thriller')` |
| "Because you liked" explanation | Links each suggestion to a similar movie the user rated highly |
| Similar movies | `similar_movies('Star Wars')` finds movies with similar audiences |
| Improved new user onboarding | `recommend_new_user()` handles a few ratings, or none at all |

### 4.3 Other additions
- Exploratory charts for ratings, genres and activity.
- A train, validation and test evaluation with RMSE, Precision@10 and Recall@10.
- Comparison against two simple baselines.
- Tuning of the number of components.

### 4.4 Code refinements
| Earlier script | Refined version | Reason |
|---|---|---|
| No test of accuracy | Hidden ratings used for testing | Explained variance does not measure recommendation quality |
| 250 components | 10 for ranking, 5 for rating prediction | Chosen on validation data |
| One model for everything | One model ranks, another predicts stars | Each does its own job better |
| Missing values always 3 | Zero-filled for ranking, biases removed for rating | Better results on test data |
| `ratings` reused for the new user's list | Renamed to `new_ratings` | The rating table was being overwritten |

## 5. Results (test data)
| Model | RMSE | Precision@10 | Recall@10 |
|---|---|---|---|
| Original: fill 3, 250 components | 1.221 | 0.058 | 0.069 |
| Fill 3, tuned to 10 components | 1.068 | 0.221 | 0.215 |
| Baseline: averages and biases only | 0.944 | 0.078 | 0.053 |
| Bias + SVD, 5 components | **0.929** | 0.094 | 0.060 |
| Zero-filled SVD, 10 components | not applicable | **0.263** | **0.271** |
| Baseline: most popular movies | not applicable | 0.141 | 0.129 |

- RMSE: typical size of the rating error in stars. Lower is better.
- Precision@10: share of the ten suggestions that the user went on to rate 4 or 5 in the hidden data.
- Recall@10: share of the user's hidden liked movies that appear in the ten suggestions.
- Zero-filled SVD produces ranking scores, not star ratings, so it has no RMSE.

### Example: new user
The user rated The Usual Suspects (5), Mr. Holland's Opus (3), Batman Forever (5), The Shawshank Redemption (5) and Ace Ventura (4).

| Rank | Original method | Refined method |
|---|---|---|
| 1 | Reservoir Dogs | Schindler's List |
| 2 | Clerks | Pulp Fiction |
| 3 | Tommy Boy | Seven |
| 4 | Schindler's List | Forrest Gump |
| 5 | Sleepers | Braveheart |

## 6. Conclusion
SVD-based collaborative filtering can give useful movie recommendations from ratings alone, without using plot, cast or genre to choose them.

The main lesson is that explaining more variance did not mean better recommendations. With 250 components the model mostly rebuilt the filled-in values, and only about 6% of its top ten were hits on the test data. A much smaller zero-filled model reached about 26%, nearly twice the popularity baseline.

Rating prediction and ranking are different tasks. Bias + SVD gave the lowest rating error, although it improved only slightly on simple averages (0.929 against 0.944), and it was weak at building top ten lists. Using one model to rank and another to estimate stars gives a better system than either alone.

## 7. Limitations
- Completely new movies cannot be recommended until someone rates them.
- New users with very few ratings receive less personal results.
- Ratings were split at random, not by date, so real future performance may be lower.
- A movie the user never rated counts as a miss, even if they would have liked it.
- Lists may lean towards well-known movies.
- The dataset is old and contains no recent films.

## 8. Future improvements
- Try other factorisation methods such as ALS or SVD++.
- Combine with genre and user details in a hybrid model.
- Split by time and measure diversity of the recommendations.
- Deploy as a small web application.

## 9. Data reference
F. Maxwell Harper and Joseph A. Konstan. 2015. The MovieLens Datasets: History and Context. ACM Transactions on Interactive Intelligent Systems 5, 4, Article 19. http://dx.doi.org/10.1145/2827872

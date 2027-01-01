# Task 1: Netflix Content Recommendation System

## Objective
To build a content-based recommendation system that suggests similar Netflix titles based on content attributes.

## Dataset
The Netflix dataset contains information about movies and TV shows, including:
- Title
- Type
- Director
- Country
- Release year
- Rating
- Duration
- Genres

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Methodology

1. Loaded and explored the Netflix dataset.
2. Checked and removed duplicate content records.
3. Prepared content-related features using genres, director, country, type, and rating.
4. Applied TF-IDF Vectorization to convert text features into numerical representations.
5. Used cosine distance with Nearest Neighbors to identify similar titles.
6. Developed a recommendation function to suggest five similar titles.
7. Evaluated recommendations using average similarity scores.

## Results
The system successfully generates five similar Netflix title recommendations for a selected title.

Test titles:
- Midnight Mass
- Ganglands
- The Great British Baking Show

## Output Files
- `recommendation_results.csv`
- `evaluation_results.csv`
- `recommendation_evaluation.png`

## Conclusion
The content-based recommendation system successfully identifies and recommends similar Netflix titles using TF-IDF Vectorization and cosine distance.


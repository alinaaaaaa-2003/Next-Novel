# Next-Novel

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/Numpy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-000000?style=for-the-badge&logo=Matplotlib&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

## Your Personal Librarian: A Book Recommendation System

Your personal librarian, `next-novel` is a book recommendation system that uses the power of machine learning to predict and recommend your next great read. Leveraging collaborative filtering and a k-nearest neighbors algorithm, this project is a fusion of data science and literary passion, designed to delight every book lover and tech enthusiast.

### Project Overview

This project builds a recommendation engine to suggest books to users based on their reading preferences and ratings. By analyzing a massive dataset of book ratings, the system identifies similar users and provides book recommendations that are likely to be of interest.

### Features

- **Collaborative Filtering:** Identifies users with similar book preferences.
- **k-Nearest Neighbors (KNN):** Uses a powerful machine learning algorithm to find the most relevant recommendations.
- **Data Preprocessing:** Cleans and processes large datasets to prepare them for model training.
- **Interactive Notebook:** The project is fully documented within a Jupyter Notebook, making it easy to follow the data analysis and model-building steps.

### Technologies Used

- **Python:** The core programming language for the project.
- **Pandas:** Used for data manipulation and analysis, particularly for handling the book, user, and rating datasets.
- **NumPy:** Provides support for numerical operations and array processing.
- **Matplotlib:** Utilized for data visualization and plotting, as shown in the notebook.
- **Scikit-learn:** The primary library for implementing the KNN machine learning algorithm.

### Datasets

This project uses three main datasets to build the recommendation engine:

- `BX-Books.csv`: Contains book information, including title, author, and publisher.
- `BX-Users.csv`: Contains user information, such as user ID, location, and age.
- `BX-Book-Ratings.csv`: Contains user ratings for books.

***Note:** The `BX-Books.csv` file is quite large. It is recommended to use [Git LFS](https://git-lfs.github.com/) for proper version control of this file.*

### How to Run the Project

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/alinaaaaaa-2003/Next-Novel.git](https://github.com/alinaaaaaa-2003/Next-Novel.git)
    ```
2.  **Install the required libraries:**
    ```bash
    pip install pandas numpy matplotlib scikit-learn
    ```
3.  **Download the datasets:** Make sure you have the `BX-Books.csv`, `BX-Users.csv`, and `BX-Book-Ratings.csv` files in your project directory.
4.  **Launch the Jupyter Notebook:**
    ```bash
    jupyter notebook "Book Recommendation System.ipynb"
    ```
5.  **Run the cells:** Follow the notebook from top to bottom to see the data processing, model training, and book recommendation in action.

### Contribution

Feel free to open issues or submit pull requests if you have suggestions or improvements!

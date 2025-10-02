# 🎵 RadioJavan-Music-Data-Analysis

Exploratory Data Analysis (EDA) on Radio Javan's top songs data, focused on feature correlation and developing a basic **Content-Based Music Recommender System**.

---

## ✨ Key Insights & Features

* **EDA:** Analysis of music feature distributions (Danceability, Energy, Acousticness) in top-ranking songs.
* **Feature Correlation:** Investigating relationships between popularity metrics and audio features.
* **Recommender System:** Logic for suggesting new songs based on the feature profile of a user's favorite music.
* **Visualization:** Advanced data visualization, including custom Spider Charts, to represent song features.

---

## 🛠️ Technologies Used

| Technology | Role |
| :--- | :--- |
| **Python** | Core language for analysis. |
| **Jupyter Notebook** | Environment for documentation and execution. |
| **Pandas / NumPy** | Data cleaning, manipulation, and numerical operations. |
| **Matplotlib / Seaborn** | Data visualization and plotting. |
| **Scikit-learn** | Feature normalization (`MinMaxScaler`). |

---

## 🚀 Getting Started

### Prerequisites
* Python 3.x
* Pip

### Installation

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter

Execution
Clone the repository:

Bash

git clone [https://github.com/YOUR_USERNAME/RadioJavan-Music-Data-Analysis.git](https://github.com/YOUR_USERNAME/RadioJavan-Music-Data-Analysis.git)
cd RadioJavan-Music-Data-Analysis
Run the Notebook:

Bash

jupyter notebook P1.ipynb
Execute cells in P1.ipynb sequentially to see the analysis and the recommender system logic.

📂 File Structure
P1.ipynb: Main Jupyter Notebook containing all code for EDA and the recommender system.

RadioJavan_Top.csv: Raw dataset of top Radio Javan songs and their audio features.

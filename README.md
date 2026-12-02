# 🛍️ Customer Segmentation using K-Means Clustering

An unsupervised machine learning project that groups mall customers into distinct segments based on their **annual income** and **spending score**, so a business can understand who its customers are and target each group differently.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Methodology](#-methodology)
- [Results: Customer Segments](#-results-customer-segments)
- [Installation & Usage](#-installation--usage)
- [Tech Stack](#-tech-stack)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)
- [Author](#-author)

---

## 🔎 Overview

Not every customer is the same, so a single marketing strategy rarely works for all of them. Customer segmentation splits customers into groups with similar behaviour so that marketing, promotions and services can be tailored to each group.

In this project, I:

1. Explore the Mall Customers dataset (EDA)
2. Use the **Elbow Method (WCSS)** to find the optimal number of clusters
3. Train a **K-Means** model (`k-means++` initialisation)
4. Visualise the resulting customer groups and their centroids

## 📊 Dataset

**File:** `data/Mall_Customers.csv` — 200 customers, no missing values.

| Column | Description |
|---|---|
| `CustomerID` | Unique ID of the customer |
| `Gender` | Male / Female (112 female, 88 male) |
| `Age` | Age of the customer (18 – 70) |
| `Annual Income (k$)` | Annual income in thousands of dollars (15 – 137) |
| `Spending Score (1-100)` | Score assigned by the mall based on customer behaviour and spending nature |

The clustering uses **Annual Income** and **Spending Score**.

## 📁 Project Structure

```
Customer-Segmentation-Project/
│
├── data/
│   └── Mall_Customers.csv     # Dataset
├── Model.ipynb                # EDA, elbow method, K-Means and visualisation
├── requirements.txt           # Python dependencies
├── .gitignore
└── README.md
```

## 🧠 Methodology

1. **Data loading & EDA** – inspect shape, data types, null values and summary statistics.
2. **Feature selection** – select `Annual Income (k$)` and `Spending Score (1-100)`.
3. **Choosing K with the Elbow Method** – run K-Means for K = 1 to 10 and plot the WCSS (Within-Cluster Sum of Squares). The curve bends at **K = 5**.
4. **Model training** – fit `KMeans(n_clusters=5, init='k-means++')`.
5. **Visualisation** – scatter plot of the five clusters with their centroids.

K = 5 is also supported by the silhouette score, which peaks at **≈ 0.55** for five clusters.

## 🎯 Results: Customer Segments

The model finds five clear customer groups:

| Segment | Income | Spending | Size* | Suggested strategy |
|---|---|---|---|---|
| **Standard / Average** | Medium (~55k) | Medium (~50) | ~81 | Loyalty programs, regular offers |
| **Target / Premium** | High (~87k) | High (~82) | ~39 | VIP perks, early access, premium products |
| **Young Spenders** | Low (~26k) | High (~79) | ~22 | Trendy products, discounts, social media campaigns |
| **Careful Rich** | High (~88k) | Low (~17) | ~35 | Personalised offers to convert them into big spenders |
| **Budget Conscious** | Low (~26k) | Low (~21) | ~23 | Low-cost deals, value bundles |

\*Approximate counts from a run with `random_state=42`. Cluster numbering (Cluster 1–5) can change between runs, but the groups themselves stay the same.

## ⚙️ Installation & Usage

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/Customer-Segmentation-Project.git
cd Customer-Segmentation-Project
```

**2. (Optional) Create a virtual environment**

```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Launch the notebook**

```bash
jupyter notebook Model.ipynb
```

Run all cells from top to bottom. Make sure `Mall_Customers.csv` is inside the `data/` folder.

## 🛠️ Tech Stack

- **Language:** Python 3
- **Data handling:** Pandas, NumPy
- **Visualisation:** Matplotlib, Seaborn
- **Machine learning:** Scikit-learn (K-Means)
- **Environment:** Jupyter Notebook

## 🚀 Future Improvements

- [ ] Add feature scaling and include **Age** (3-D clustering)
- [ ] Compare K-Means with Hierarchical Clustering and DBSCAN
- [ ] Validate K using Silhouette and Davies-Bouldin scores
- [ ] Save the trained model with `joblib` for reuse
- [ ] Build a **Streamlit** web app to predict a new customer's segment
- [ ] Add per-segment profile charts (age, gender mix)

## 🤝 Contributing

Contributions, issues and feature requests are welcome. Feel free to fork the repo and open a pull request.

## 👤 Author

**Your Name**
GitHub: [@your-username](https://github.com/your-username)
LinkedIn: [your-profile](https://www.linkedin.com/in/your-profile)

---

⭐ If you found this project useful, please consider giving it a star!

<div align="center">

# 🛍️ Customer Segmentation using K-Means

### Discover who your customers really are, and how to reach each of them.

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-K--Means-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

<img src="images/customer_segments.png" alt="Customer segments plot" width="650"/>

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Dataset](#-dataset)
- [Methodology](#-methodology)
- [Results](#-results)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Tech Stack](#-tech-stack)
- [Contributing](#-contributing)
- [Author](#-author)

---

## 🔎 Overview

Not every customer is the same, so one marketing strategy rarely works for everyone. **Customer segmentation** splits customers into groups with similar behaviour so that promotions, products and services can be tailored to each group.

This project uses **K-Means clustering** (an unsupervised machine learning algorithm) to group mall customers by their **annual income** and **spending score**.

**What this project does**

- 🔍 Explores the dataset (EDA)
- 📉 Finds the optimal number of clusters with the **Elbow Method (WCSS)**
- 🤖 Trains a K-Means model with `k-means++` initialisation
- 🎨 Visualises the customer groups and their centroids

---

## 📊 Dataset

**File:** `data/Mall_Customers.csv`, with **200 customers** and **no missing values**.

| Column | Description |
|---|---|
| `CustomerID` | Unique ID of the customer |
| `Gender` | Male / Female (112 female, 88 male) |
| `Age` | Age of the customer (18 – 70) |
| `Annual Income (k$)` | Annual income in thousands of dollars (15 – 137) |
| `Spending Score (1-100)` | Score assigned by the mall based on customer behaviour and spending nature |

> The clustering uses **Annual Income** and **Spending Score**.

---

## 🧠 Methodology

| Step | What happens |
|:---:|---|
| **1** | **Load and explore** the data: shape, data types, null values, summary statistics |
| **2** | **Select features**: `Annual Income (k$)` and `Spending Score (1-100)` |
| **3** | **Find the best K** using the Elbow Method (WCSS for K = 1 to 10) |
| **4** | **Train** `KMeans(n_clusters=5, init='k-means++')` |
| **5** | **Visualise** the five clusters and their centroids |

### Choosing the number of clusters

The WCSS curve bends clearly at **K = 5**, so five clusters is the optimum.

<div align="center">
<img src="images/elbow_method.png" alt="Elbow method plot" width="480"/>
</div>

---

## 🎯 Results

The model identifies **five distinct customer segments**:

| Segment | Income | Spending | Customers* | Suggested strategy |
|---|:---:|:---:|:---:|---|
| 🔵 **Standard / Average** | Medium (~55k) | Medium (~50) | ~81 | Loyalty programs, regular offers |
| 🟢 **Target / Premium** | High (~87k) | High (~82) | ~39 | VIP perks, early access, premium products |
| 🟠 **Young Spenders** | Low (~26k) | High (~79) | ~22 | Trendy products, discounts, social media campaigns |
| 🔴 **Careful Rich** | High (~88k) | Low (~17) | ~35 | Personalised offers to turn them into big spenders |
| ⚪ **Budget Conscious** | Low (~26k) | Low (~21) | ~23 | Low-cost deals and value bundles |

<sub>*Approximate counts. Cluster numbering (Cluster 1–5) can change between runs, but the groups themselves stay the same.</sub>

### 💡 Key insight

The **Target / Premium** group is the most valuable segment (high income and high spending), while **Careful Rich** customers are the biggest opportunity: they earn a lot but spend little, so the right offers could convert them.

---

## 📁 Project Structure

```
Customer-Segmentation-Project/
│
├── data/
│   └── Mall_Customers.csv      # Dataset
├── images/
│   ├── customer_segments.png   # Final cluster plot
│   └── elbow_method.png        # Elbow method plot
├── Model.ipynb                 # EDA, elbow method, K-Means, visualisation
├── requirements.txt            # Python dependencies
├── .gitignore
└── README.md
```

---

## ⚙️ Getting Started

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

**4. Run the notebook**

```bash
jupyter notebook Model.ipynb
```

Run all cells from top to bottom. Make sure `Mall_Customers.csv` is inside the `data/` folder.

---

## 🛠️ Tech Stack

| Purpose | Tools |
|---|---|
| Language | Python 3 |
| Data handling | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Machine learning | Scikit-learn (K-Means) |
| Environment | Jupyter Notebook |

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome. Feel free to fork the repo and open a pull request.

---

## 👤 Author

ByteAmey

<div align="center">

⭐ If you found this project useful, please consider giving it a star!

</div>

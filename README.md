UFood Marketing Campaign Analysis

End-to-end data cleaning and exploratory analysis of marketing campaign data from the fictional company UFood, focused on understanding customer behavior and campaign acceptance patterns.

 Project Objective

The goal of this project is to:

Clean and preprocess raw marketing data

Perform exploratory data analysis (EDA)

Identify patterns in customer behavior

Analyze campaign acceptance rates

Generate business insights to support marketing decisions

📂 Project Structure
UFood/
│
├── data/
│   ├── raw/                  # Raw dataset
│   └── processed/            # Cleaned dataset
│
├── notebooks/
│   ├── UFood_cleaning.ipynb  # Data cleaning & preprocessing
│   └── UFood_EDA.ipynb       # Exploratory data analysis
│
├── images/                   # Generated visualizations
│
├── requirements.txt
└── README.md
⚙️ How to Run the Project
1️⃣ Clone the repository
git clone https://github.com/YOUR_USERNAME/ufood-marketing-analysis.git
cd ufood-marketing-analysis
2️⃣ Create a virtual environment
Windows:
python -m venv .venv
.venv\Scripts\activate
Mac/Linux:
python3 -m venv .venv
source .venv/bin/activate
3️⃣ Install dependencies
pip install -r requirements.txt
4️⃣ Run the notebooks in order

notebooks/UFood_cleaning.ipynb

notebooks/UFood_EDA.ipynb

The cleaned dataset will be exported to:

data/processed/UFood_Cleaned.csv

Generated visualizations will be saved in:

images/
🧹 Step 1 — Data Cleaning

Handling missing values

Standardizing column formats

Converting data types

Creating derived features

Exporting the cleaned dataset

📈 Step 2 — Exploratory Data Analysis (EDA)

The analysis includes:

Demographic profile exploration

Income distribution analysis

Campaign acceptance by age group

Marital status vs. campaign response

Purchase behavior by sales channel

Campaign conversion rate analysis

🔍 Key Insights

Higher-income customers tend to spend more on wine and meat products.

Campaign acceptance varies across age groups.

Web purchases show different behavioral patterns compared to in-store purchases.

Customers with lower recency (more recent purchases) are more likely to convert.

(Customize this section with your actual findings — this is critical for portfolio impact.)

🛠️ Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook

🚀 Future Improvements

Build a predictive model for campaign acceptance

Customer segmentation (Clustering)

Advanced feature engineering

Deploy an interactive dashboard (Streamlit / Power BI)

👨‍💻 Author

Tomas zaia 
https://www.linkedin.com/in/tomaspaiva/
https://github.com/pythonzaia

# food-delivery-analytics
# Food Delivery App Analytics (Zomato Bangalore)

**Course:** Data Analysis and Visualization Using Python (CUTM1018)  
**Academic Faculty:** Chandra Sekhar Jena  
**Domain:** Food Tech / Retail & Consumer Analytics  


## 1. Project Overview & Problem Statement
Bangalore is one of India's most saturated restaurant markets, featuring thousands of dining establishments ranging from street eateries to luxury fine dining. In this highly competitive environment, restaurant owners, cloud kitchen operators, and investors face major challenges:
* Identifying high-density restaurant hubs with strong consumer activity.
* Understanding how approximate dining cost for two correlates with customer ratings.
* Measuring the real impact of offering online delivery and table reservation services on restaurant popularity and engagement.
* Providing an interactive visualization tool for end-users to discover top-rated dining spots across localities.

This project analyzes the Kaggle Zomato Bangalore Restaurants dataset to uncover actionable operational patterns, price sensitivities, and geographic distributions.



## 2. Key Features & Deliverables
* **Data Cleaning & Standardization:** Handled missing values, formatted `rate` (extracted ratings out of 5), converted `cost` into numeric Indian Rupees, and removed duplicates.
* **Exploratory Data Analysis (EDA):** Five comprehensive visualizations covering distribution skewness, bivariate correlations, and categorical group ratings.
* **Outlier Detection:** Implemented the Interquartile Range (IQR) method to isolate fine-dining price outliers.
* **Interactive Dashboard:** Built a Plotly Dash web application featuring dynamic locality dropdown filtering and responsive multi-chart visualization.
* **AI Tool Integration:** Structured prompt engineering with critical statistical evaluation documented in `AI_Analysis.txt`.



## 3. Tech Stack
* **Programming Language:** Python 3.9+
* **Data Manipulation:** Pandas, NumPy
* **Visualization Libraries:** Matplotlib, Seaborn, Plotly Express
* **Web Dashboard Framework:** Plotly Dash
* **Development Environments:** Google Colab, Jupyter Notebook
* **AI Collaboration:** Google Gemini
* **Version Control:** Git, GitHub



## 4.  Installation Steps
# Step 1: Core numerical and data processing libraries
pip install numpy
pip install pandas

# Step 2: Static visualization libraries
pip install matplotlib
pip install seaborn

# Step 3: Interactive charting and dashboard framework
pip install plotly
pip install dash

# Step 5: Verify all installations
python -c "import numpy, pandas, matplotlib, seaborn, plotly, dash, jupyter; print('All 6 dependencies loaded successfully!')"

   

## 5. Key Insights
- **Top Hubs:** BTM Layout, Koramangala, and HSR Layout have the highest restaurant density.
- **Online Ordering:** Delivery-enabled venues maintain higher median ratings and lower variance.
- **Cost vs. Rating:** Higher dining cost moderately correlates with higher customer ratings (r ≈ 0.38).

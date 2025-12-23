# End-to-End Supply Chain Analytics Using Python

## 📌 Project Overview
This project focuses on analyzing an end-to-end retail supply chain to uncover insights related to demand patterns, inventory risks, delivery delays, and profitability.  
The objective is to support **data-driven decision-making** in inventory planning, logistics optimization, and overall supply chain efficiency.

This project was built as a **portfolio project for Data Analyst job applications**, following real-world business problem-solving practices.

---

## 🎯 Business Problem
Modern supply chains face challenges such as fluctuating demand, delivery delays, inventory imbalances, and reduced profitability due to operational inefficiencies.

The goal of this project is to:
- Understand sales and demand trends  
- Identify inventory risks such as stockouts and overstocking  
- Analyze delivery delays and their root causes  
- Evaluate the impact of logistics performance on profitability  

---

## 📊 Dataset
- **Source:** DataCo Smart Supply Chain Dataset (Kaggle)
- **Size:** 180,000+ order-level records
- **Data Includes:**
  - Orders and sales
  - Product and category details
  - Customer and regional information
  - Shipping and delivery performance
  - Profit and benefit metrics

---

## 🛠️ Tools & Technologies
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Jupyter Notebook  

---

## 🔧 Data Cleaning & Preparation
- Converted date columns into proper datetime format for time-series analysis  
- Handled missing values using appropriate statistical and categorical methods  
- Removed duplicate records to avoid double-counting  
- Created a **delivery delay metric** using actual vs scheduled shipping days  

---

## 📈 Exploratory Data Analysis (EDA)
Key analyses performed:
- Sales and demand trends over time  
- Product and category-level performance analysis  
- Regional and customer demand distribution  
- Delivery status and shipping mode analysis  

---

## 📦 Inventory Analysis
- Identified **fast-moving and slow-moving products** using demand patterns  
- Calculated inventory turnover metrics  
- Assessed **demand volatility** to estimate stockout and overstock risks  
- Created a **reorder priority score** combining demand volume and volatility  

---

## 🚚 Delivery & Logistics Analysis
- Calculated **on-time delivery rate**  
- Identified shipping modes contributing to higher delivery delays  
- Performed region-wise delay analysis  
- Conducted **root-cause analysis** for late deliveries  

---

## 💰 Profitability Impact
- Analyzed profit per order across on-time and late deliveries  
- Found that **late deliveries negatively impact profitability**, highlighting the cost of logistics inefficiencies  

---

## 💡 Key Business Insights
- A significant portion of orders experienced delivery delays, indicating logistics inefficiencies  
- Certain shipping modes consistently showed higher average delays  
- Late deliveries were associated with lower profit per order  
- High-demand products showed demand volatility, increasing stockout risk without proper inventory planning  

---

## 📌 Business Recommendations
- Prioritize reliable shipping modes for high-value or time-sensitive orders  
- Optimize inventory levels for high-demand and volatile products  
- Improve logistics strategies in regions with higher delivery delays  
- Use demand trends to support proactive inventory planning  

---

## 📁 Project Structure
```
Supply-Chain-Analytics/
│
├── data/
│   └── DataCoSupplyChainDataset.csv
│
├── notebooks/
│   ├── data_cleaning.ipynb
│   ├── eda.ipynb
│   ├── inventory_analysis.ipynb
│   └── delivery_delay_analysis.ipynb
│
├── README.md
└── requirements.txt
```

---

## 🚀 Conclusion
This project demonstrates practical data analytics skills by simulating real-world supply chain challenges and delivering actionable insights.  
It showcases the ability to work with large datasets, perform business-oriented analysis, and communicate insights effectively — all essential skills for a **Data Analyst role**.

# U.S. population-job-market-analysis
Ranking U.S. cities by job growth, salaries, and employment trends.
Live dashboard: https://yummyamy.github.io/job-market-analysis/

#### **Overview**
This project researches how U.S cities compare across key labor indicators like employment trends, salary distributions, and job market growth, using real data from the **U.S. Bureau of Labor Statistics (BLS)**. 

I built a **composite Job Market Index (JMI)** that ranks cities based on a balanced view of opportunity, compensation, and growth, and built an interactive dashboard that interprets and compares labor market trends.

#### Features
It didn't start out as a visualization project, but as a contract and after that, I became more intrigued to make it a full analytics workflow.

- Data extraction, cleaning, and analysis from BLS.
- JMI score (Feature engineering): Weighted scoring method ranks cities based on employment, salaries, job openings, and growth.
- Normalization using Min-Max scaling
- Cost-of-living adjusted salaries: Provides a realistic comparison of purchasing power in different cities.
- Correlation and trend analysis: Explores relationships between job growth and median salaries.
- Storytelling with visual dashboard: https://yummyamy.github.io/job-market-analysis/

#### Insights
some questions i wanted to understand:
1. which U.s cities offer the strongest job growth?
2. where do salaries retain the most value after cost-of-living adjustment?
3. Do high-growth cities also offer higher-pay? Hate to use the word "tradeoff" but that's what i was looking for here.
4. How can we combine multiple labor indicators into a single ranking system?

#### 📂 data structure
```
├── 📁 data/
│   └── 📄 bls_job_market_data.csv
├── 📁 notebooks/
│   └── 📄 job_market_analysis.ipynb
├── 📁 visualizations/
│   ├── 📊 job_market_index.png 
│   ├── 📊 job_growth_rate.png 
│   ├── 📊 median_salary.png  
│   ├── 📊 adjusted_salary.png 
│   ├── 📊 job_growth_vs_salary.png
│
├── 📁 dashboard/                      #GitHub pages
│   ├── 📄 index.html                 #Main dashboard entry point
│   ├── 📄 style.css 
│   ├── 📄 app.js 
│   ├── 📄 data.json                  # (if used for frontend visualizations)
│
├── 📁 app/
│   ├── 📄 #app.py                     # Optional interactive web app (just updated)
│   └── 📁 static/
│       └── style.css 
├── 📄 README.md
├── 📄 requirements.txt
└── 📄 .gitignore
```

#### Visualizations

- Job market index Score - Ranking of cities based on multiple employment factors.
- Job growth rate comparison - Identifies fast-growing job markets.
- Median salary estimate by City - Shows income disparities across locations.
- Adjusted salary comparison - Evaluates salary differences after accounting for cost-of-living.
- Job growth vs. salary relationship analysis

#### Setup instructions to run locally

Clone the repository, navigate to project directory, install dependencies, and run jupyter notebook to analyze your data:
```
git clone https://github.com/yourusername/job-market-analysis.git
cd job-market-analysis 
pip install -r requirements.txt
jupyter notebook notebooks/job_market_analysis.ipynb
```

### Conclusion
This project demonstrates how labor statistics can become am interpretable ranking system that combines economics, data science, and visualization into a single decision tool.

It also showcases skills in data wrangling, analytical modeling, feature engineering, insights, communication and light weight web deployment.

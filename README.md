# US Data Job Market Analysis: Skills, Trends & Salaries

![Python](https://img.shields.io/badge/Python-3.x-blue) ![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

## Introduction

Which skills should an aspiring data professional learn first? This project analyses **2023 US data job postings** to find out which skills employers ask for, how demand changed through the year, and which skills pay the most. The main focus is the **Data Analyst** role, with comparisons to Business Analyst, Data Scientist, Data Engineer and other roles.

The results can help job seekers prioritise what to learn and show how raw job-posting data can be turned into clear, decision-ready insights.

## Dataset File

- **File:** `data_jobs.csv` (public 2023 job-postings dataset).
- **Where to get it:** this dataset is widely shared in data-analytics courses and is available on Hugging Face (`lukebarousse/data_jobs`). Download it and place it in the project folder. *(Please confirm the source matches the one you used.)*
- **Not included in this repository** because of file size. Update `DATA_PATH` in the notebook to point to your copy.

## Question To Solve

1. Which skills appear most often in job postings for each role?
2. How did demand for the top Data Analyst skills change month by month in 2023?
3. How do salaries compare across data roles, and which skills carry the highest pay?
4. Which skills offer the best balance of **high demand and high pay**?

## Skills Used or Tools Used

| Category | Details |
|---|---|
| Language | Python 3 |
| Data handling | `pandas` (explode, groupby, pivot_table, merge), `ast` |
| Visualisation | `matplotlib`, `seaborn`, `adjustText` |
| Data cleaning | Parsing text into datetimes and lists, handling missing values |
| Analysis | Descriptive statistics (median, percentages), trend analysis |
| Environment | Jupyter Notebook |

## Dataset Contains

The notebook uses these columns from `data_jobs.csv`:

| Column | Type | Description |
|---|---|---|
| `job_title_short` | Text | Standardised role (e.g. Data Analyst, Data Scientist) |
| `job_title` | Text | Original job title from the posting |
| `job_country` | Text | Country of the job (filtered to United States) |
| `job_posted_date` | Datetime | Date the job was posted |
| `job_skills` | List (stored as text) | Skills requested in the posting |
| `job_type_skills` | Dictionary (stored as text) | Skills grouped by technology type (programming, cloud, analyst tools, etc.) |
| `salary_year_avg` | Number | Yearly salary in USD (only available for some postings) |

**Key numbers (US postings):** 67,816 Data Analyst postings and 58,830 Data Scientist postings, among many other roles.

## KPI Headline

- **Skill demand (%)**: share of a role's postings that request a skill.
- **Monthly skill trend (%)**: share of a month's Data Analyst postings that request a skill.
- **Median yearly salary (USD)**: typical pay by role and by skill (median is used because salaries are skewed by high outliers).
- **Skill posting count**: number of salary-reporting postings that mention a skill.
- **Optimal skill position**: demand % versus median salary for each skill.

## Analysis

1. **Load and prepare data:** converted `job_posted_date` to datetime and parsed `job_skills` from text into real lists with `ast.literal_eval`.
2. **Filter to the US** and expand each posting into one row per skill (`explode`).
3. **Skill demand by role:** counted skills per role and divided by total postings for that role.
4. **Monthly trend:** built a month-by-skill pivot table for US "Data Analyst" postings and converted counts to percentages.
5. **Salary analysis:** kept postings with a reported salary, compared the top six roles with boxplots, and ranked Data Analyst skills by median pay and by posting count.
6. **Optimal skills:** plotted demand against median salary, keeping skills in more than 5% of postings, and coloured points by technology type.

## Every KPI Depth Explained and Insights

### 1. Skill Demand by Role

![Skill demand by role](images/skill_demand_by_role.png)

- **Business Analyst:** SQL 48%, Excel 42%, Tableau 30%, Power BI 21%, Python 19%.
- **Cloud Engineer:** SQL 32%, Python 30%, AWS 25%, Excel 19%, Azure 15%.
- **Data Analyst:** SQL 51%, Excel 41%, Tableau 28%, Python 27%, SAS 19%.
- **Data Scientist:** Python leads at 72% of postings, followed by SQL (51%) and R (44%).
- **Insight:** SQL is the common thread across most roles, while the second skill changes by role (Excel for analysts, Python for scientists, AWS for cloud roles).

### 2. Monthly Skill Trend (Data Analyst)

- Shows the share of Data Analyst postings requesting each of the top five skills across Jan to Dec 2023.
- **Insight:** this view separates stable core skills from skills that are rising or falling during the year. *(Add your own observation from the chart here after re-running the notebook.)*

### 3. Salary by Role

![Salary distribution](images/salary_distribution.png)

- Senior roles earn more than their non-senior equivalents. Approximate medians from the boxplot: Senior Data Scientist ~$155K, Senior Data Engineer ~$150K, Data Scientist ~$130K, Data Engineer ~$125K, Senior Data Analyst ~$110K, Data Analyst ~$90K.
- **Insight:** Data Analyst has the lowest median of the six roles, and every role has a wide salary spread with many high outliers.

### 4. Highest-Paid vs. Most In-Demand Skills (Data Analyst)

![Paid vs demand skills](images/paid_vs_demand_skills.png)

Most requested skills among salary-reporting postings, with median salary:

| Skill | Postings | Median Salary |
|---|---|---|
| SQL | 714 | $87,500 |
| Excel | 472 | $77,500 |
| Python | 408 | $90,000 |
| Tableau | 398 | $90,000 |
| Power BI | 279 | $87,500 |
| R | 244 | $90,000 |
| SAS | 200 | $84,079 |

- **Insight:** the highest-paid skills (such as Go, Redis, Elasticsearch, MongoDB) appear in very few postings, so their medians are less reliable. Python, Tableau and R pair strong demand with a median near $90K, while Excel is common but pays less.

### 5. Optimal Skills (Demand vs. Pay)

- Each skill is placed by its share of Data Analyst postings (x-axis) and median salary (y-axis), coloured by technology type.
- **Insight:** skills in the upper right of the chart are the best investment, offering both many job opportunities and higher pay.

## Key Insights

- **SQL is the most important skill** for analyst roles, requested in about half of Data Analyst postings.
- **Excel remains essential** (41% of Data Analyst postings) but is linked to lower median pay than Python, Tableau or R.
- **Python adds the most value** as a bridge skill: it is the top skill for Data Scientists (72%) and pays about $90K for Data Analysts.
- **Seniority matters:** moving from Data Analyst to a senior role raises the median by roughly $20K, and data science and engineering roles pay more again.
- **Niche technical skills pay more** (databases, cloud, engineering tools) but are rarely requested for analyst roles.

## Challenges Faced

- **Skills stored as text:** `job_skills` looked like a list but was a string, so it had to be parsed with `ast.literal_eval` while keeping missing values safe.
- **Missing salary data:** only a portion of postings report a salary, so salary results use a smaller sample.
- **Small sample sizes:** some skills have only 1 to 3 salary records, which can distort medians.
- **Counting correctly:** exploding skills creates one row per skill, so the denominator had to be counted before the explode to avoid double counting postings.
- **Overlapping chart labels:** solved with the `adjustText` library.
- **Skills in several categories:** some skills (such as SAS) appear under more than one technology type, which needs careful handling when merging.

## Recommendations to Improve

For job seekers:
- Learn **SQL first**, then add **Excel**, and then **Python** or a BI tool (**Tableau** or **Power BI**).
- Add cloud skills (AWS, Azure) to move toward higher-paying data engineering paths.

For improving this project:
- Set a **minimum number of postings** (for example 10) before ranking skills by median salary.
- Use the same role definition (`job_title_short`) across all sections.
- Add a **location or remote-work** comparison and a **company-level** view.
- Compare 2023 trends with additional years if data becomes available.

## Conclusion

SQL, Excel, Python and a visualisation tool form the core toolkit for US Data Analysts in 2023. Python and Tableau combine strong demand with above-average pay, while seniority and specialisation drive the biggest salary gains. Together these findings give a data-backed learning path for anyone entering the data analytics field.

## How to Download and Use Project

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. **Install the required libraries**
   ```bash
   pip install pandas matplotlib seaborn adjustText jupyter
   ```
3. **Download the dataset** (`data_jobs.csv`) and save it in the project folder.
4. **Update the file path** in the notebook:
   ```python
   DATA_PATH = 'data_jobs.csv'
   ```
5. **Launch Jupyter and open the notebook**
   ```bash
   jupyter notebook Project_7_clean.ipynb
   ```
6. **Run all cells** from top to bottom (Kernel > Restart & Run All).

## About Me

Hi, I'm **[Your Name]**, an aspiring Data Analyst skilled in Python, SQL and data visualisation. I enjoy turning raw data into clear insights that support real decisions.

- LinkedIn: [your-link]
- GitHub: [your-link]
- Email: [your-email]
- Portfolio: [your-link]

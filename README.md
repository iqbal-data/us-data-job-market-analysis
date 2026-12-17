# US Data Job Market Analysis: Skills, Trends & Salaries

![Python](https://img.shields.io/badge/Python-3.x-blue) ![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)

## Introduction

Which skills should an aspiring data professional learn first? This project analyses **2023 US data job postings** to find out which skills employers ask for, how demand changed through the year, and which skills pay the most. The main focus is the **Data Analyst** role, with comparisons to Business Analyst, Data Scientist, Data Engineer and other roles.

The results can help job seekers prioritise what to learn and show how raw job-posting data can be turned into clear, decision-ready insights.

## Dataset File

- **File:** `data_jobs.csv` (public 2023 job-postings dataset).
- **Where to get it:** Download in End of Project Download Section
- **Code File:** `us-data-job-market-analysis.ipynb`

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

## Analysis

1. **Load and prepare data:** converted `job_posted_date` to datetime and parsed `job_skills` from text into real lists with `ast.literal_eval`.
2. **Filter to the US** and expand each posting into one row per skill (`explode`).
3. **Skill demand by role:** counted skills per role and divided by total postings for that role.
4. **Monthly trend:** built a month-by-skill pivot table for US "Data Analyst" postings and converted counts to percentages.
5. **Salary analysis:** kept postings with a reported salary, compared the top six roles with boxplots, and ranked Data Analyst skills by median pay and by posting count.
6. **Optimal skills:** plotted demand against median salary, keeping skills in more than 5% of postings, and coloured points by technology type.

## Every KPI Depth Explained and Insights

### 1. Skill Demand by Role
```python
df_us = df[df['job_country'] == COUNTRY]

# One row per (posting, skill) so skills can be counted
df_skill = df_us.explode('job_skills')

# Number of postings mentioning each skill, per role
df_skill_count = (
    df_skill.groupby(['job_skills', 'job_title_short'])
    .size()
    .reset_index(name='skill_count')
    .sort_values(by='skill_count', ascending=False)
)
df_skill_count

# Roles to plot: the first three in alphabetical order
job_title = sorted(df_skill_count['job_title_short'].unique())[:3]
job_title

# Total US postings per role (the denominator for the percentages)
df_jobcount = df_us['job_title_short'].value_counts().reset_index(name='jobs_total')

# Attach the totals and convert skill counts into % of postings
df_skill_perct = pd.merge(df_skill_count, df_jobcount, how='left', on='job_title_short')
df_skill_perct['skill_percent'] = df_skill_perct['skill_count'] / df_skill_perct['jobs_total'] * 100
df_skill_perct

#Plotting
# Top 5 skills for each of the selected roles
fig, ax = plt.subplots(len(job_title), 1)

for i, title in enumerate(job_title):
    data = df_skill_perct[df_skill_perct['job_title_short'] == title].head(5)

    sns.barplot(data=data, x='skill_percent', y='job_skills',
                hue='skill_count', palette='dark:b_r', ax=ax[i])

    ax[i].set_title(title)
    ax[i].set_ylabel('')
    ax[i].set_xlabel('')
    ax[i].set_xlim(0, 78)          # same scale on every panel for fair comparison
    ax[i].legend_.remove()

    # Show x-axis ticks on the bottom panel only
    if i != len(job_title) - 1:
        ax[i].set_xticks([])

    # Label each bar with its percentage
    for n, v in enumerate(data['skill_percent']):
        ax[i].text(v + 1, n, f'{v:.0f}%', va='center')

fig.suptitle('Likelihood of Skills Requested in US Job Postings', fontsize=15)
plt.tight_layout()
plt.show()
```
<p align="left">
  <img src="https://github.com/user-attachments/assets/c7eb4434-a3f1-4b9f-8d51-957b8a268cab" width="580">
</p>

- **Business Analyst:** SQL 48%, Excel 42%, Tableau 30%, Power BI 21%, Python 19%.
- **Cloud Engineer:** SQL 32%, Python 30%, AWS 25%, Excel 19%, Azure 15%.
- **Data Analyst:** SQL 51%, Excel 41%, Tableau 28%, Python 27%, SAS 19%.
- **Data Scientist:** Python leads at 72% of postings, followed by SQL (51%) and R (44%).
- **Insight:** SQL is the common thread across most roles, while the second skill changes by role (Excel for analysts, Python for scientists, AWS for cloud roles).

### 2. Monthly Skill Trend (Data Analyst)
```python
# US postings titled exactly "Data Analyst"
df_da = df[(df['job_title'] == 'Data Analyst') & (df['job_country'] == COUNTRY)].copy()
df_da['job_posted_month_no'] = df_da['job_posted_date'].dt.month

# One row per (posting, skill)
df_da_exploded = df_da.explode('job_skills')

# Rows = month, columns = skill, values = number of postings mentioning that skill
df_da_pivot = df_da_exploded.pivot_table(
    index='job_posted_month_no',
    columns='job_skills',
    aggfunc='size',
    fill_value=0
)

# Order columns so the most-requested skills (over the whole year) come first
df_da_pivot = df_da_pivot[df_da_pivot.sum().sort_values(ascending=False).index]
df_da_pivot

# Convert counts to % of that month's Data Analyst postings
da_monthly_total = df_da.groupby('job_posted_month_no').size()
df_da_percent = df_da_pivot.div(da_monthly_total / 100, axis=0)

# Replace month numbers (1-12) with names (Jan-Dec)
df_da_percent.index = df_da_percent.index.map(lambda m: calendar.month_abbr[m])
df_da_percent.index.name = 'job_posted_month'
df_da_percent

#Plotting
# Plot the 5 most requested skills
TOP_N = 5
df_plot = df_da_percent.iloc[:, :TOP_N]

sns.set_theme(style='ticks')
ax = sns.lineplot(data=df_plot, dashes=False, palette='tab10')
sns.despine()

ax.set_title('Trending Top Skills for Data Analysts in the US')
ax.set_xlabel('2023')
ax.set_ylabel('Likelihood in Job Posting')
ax.legend_.remove()                                   # skills are labelled directly on the lines
ax.yaxis.set_major_formatter(PercentFormatter(decimals=0))

# Write each skill's name at the end of its line
for i in range(TOP_N):
    ax.text(11.2, df_plot.iloc[-1, i], df_plot.columns[i], color='black')

plt.show()
```
<p align="left">
  <img src="https://github.com/user-attachments/assets/3abb1639-20a3-4ffe-bc56-6c7a7035fd94" width="580">
</p>

- Shows the share of Data Analyst postings requesting each of the top five skills across Jan to Dec 2023.
- **Insight:** this view separates stable core skills from skills that are rising or falling during the year. *(Add your own observation from the chart here after re-running the notebook.)*

### 3. Salary by Role
```python
# US postings with a reported salary
df_us_salary = df_us.dropna(subset=['salary_year_avg'])

# The 6 roles with the most salary data
top_titles = df_us_salary['job_title_short'].value_counts().index[:6].tolist()
df_us_top6 = df_us_salary[df_us_salary['job_title_short'].isin(top_titles)]

# Sort roles from highest to lowest median salary for the chart
job_order = (
    df_us_top6.groupby('job_title_short')['salary_year_avg']
    .median()
    .sort_values(ascending=False)
    .index
)

#Plottting
sns.set_theme(style='ticks')

sns.boxplot(data=df_us_top6, x='salary_year_avg', y='job_title_short', order=job_order)
sns.despine()

plt.title('Salary Distributions of Data Jobs in the US')
plt.xlabel('Yearly Salary (USD)')
plt.ylabel('')
plt.xlim(0, 600000)
plt.gca().xaxis.set_major_formatter(FuncFormatter(lambda x, _: f'${int(x / 1000)}K'))

plt.show()
```
<p align="left">
  <img src="https://github.com/user-attachments/assets/b30b18a4-e702-44da-b7f5-cc52eab19e8a" width="580">
</p>

- Senior roles earn more than their non-senior equivalents. Approximate medians from the boxplot: Senior Data Scientist ~$155K, Senior Data Engineer ~$150K, Data Scientist ~$130K, Data Engineer ~$125K, Senior Data Analyst ~$110K, Data Analyst ~$90K.
- **Insight:** Data Analyst has the lowest median of the six roles, and every role has a wide salary spread with many high outliers.

### 4. Highest-Paid vs. Most In-Demand Skills (Data Analyst)
```python
# Data Analyst postings that report a salary (one row per posting)
df_da_salary = df_da.dropna(subset=['salary_year_avg'])

# One row per (posting, skill), now with a salary attached
df_da_salary_exploded = df_da_salary.explode('job_skills')
df_da_salary_exploded[['salary_year_avg', 'job_skills']].head(5)

# Median salary and number of postings for every skill
df_da_skill_pay = (
    df_da_salary_exploded.groupby('job_skills')['salary_year_avg']
    .agg(['count', 'median'])
)

# Top 10 skills by median salary
df_da_top_pay = df_da_skill_pay.sort_values(by='median', ascending=False).head(10)

df_da_top_demand = (
    df_da_skill_pay.sort_values(by='count', ascending=False)
    .head(10)
    .sort_values(by='median', ascending=False)
)

#Plotting
sns.set_theme(style='ticks')
fig, ax = plt.subplots(2, 1)

# Top panel: highest-paid skills
sns.barplot(data=df_da_top_pay, x='median', y=df_da_top_pay.index,
            hue='median', palette='dark:b_r', ax=ax[0])
ax[0].set_title('Highest Paid Skills for Data Analysts in the US')

# Bottom panel: most in-demand skills
sns.barplot(data=df_da_top_demand, x='median', y=df_da_top_demand.index,
            hue='median', palette='light:b', ax=ax[1])
ax[1].set_title('Most In-Demand Skills for Data Analysts in the US')
ax[1].set_xlabel('Median Salary (USD)')

# Formatting shared by both panels
for a in ax:
    a.set_ylabel('')
    a.legend_.remove()
    a.set_xlim(ax[0].get_xlim())     # same x-scale so the panels are comparable
    a.xaxis.set_major_formatter(FuncFormatter(lambda x, _: f'${int(x / 1000)}K'))
ax[0].set_xlabel('')

sns.despine()
plt.tight_layout()
plt.show()
```
<p align="left">
  <img src="https://github.com/user-attachments/assets/b4f5a292-d806-4a5a-a208-d34041bbb4b8" width="580">
</p>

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
```python
# Number of Data Analyst postings with salary data.
# Counted BEFORE exploding skills, so each posting is counted once.
da_job_count = len(df_da_salary)

df_skill_stats = df_da_skill_pay.rename(columns={'count': 'skill_count', 'median': 'median_salary'})
df_skill_stats['skill_percent'] = df_skill_stats['skill_count'] / da_job_count * 100
df_skill_stats = df_skill_stats.sort_values(by='skill_count', ascending=False)

# Keep skills that appear in more than 5% of postings
SKILL_LIMIT = 5
df_high_demand = df_skill_stats[df_skill_stats['skill_percent'] > SKILL_LIMIT]

#Plotting
plt.figure()
plt.scatter(df_high_demand['skill_percent'], df_high_demand['median_salary'])

plt.xlabel('Percent of Data Analyst Jobs')
plt.ylabel('Median Salary (USD)')
plt.title('Most Optimal Skills for Data Analysts in the US')
plt.gca().xaxis.set_major_formatter(PercentFormatter(decimals=0))
plt.gca().yaxis.set_major_formatter(FuncFormatter(lambda y, _: f'${int(y / 1000)}K'))

# Label each point, then nudge labels apart so they do not overlap
texts = [
    plt.text(row.skill_percent, row.median_salary, skill)
    for skill, row in df_high_demand.iterrows()
]
adjust_text(texts, arrowprops=dict(arrowstyle='->', color='gray'))

plt.tight_layout()
plt.show()
```
<p align="left">
  <img src="https://github.com/user-attachments/assets/cf9e65e6-8541-4464-bc22-12cc3d9974a2" width="580">
</p>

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

1. **Download the dataset** From This Link [Click here to view the dataset](https://drive.google.com/drive/folders/1rOj_Vn1Ifa8Zi9WZ8fvIdBb3vuMFaGs_?usp=sharing).
2. **Update the file path** in the notebook:
   ```python
   DATA_PATH = 'data_jobs.csv'
   ```
3. **Launch Jupyter and open the notebook**
   ```bash
   us-data-job-market-analysis.ipynb
   ```
4. **Run all cells** from top to bottom (Kernel > Restart & Run All).

## 👋 About Me

Hi, I'm **Iqbal Danish**, an aspiring **Data Analyst** passionate about turning raw data into clear, decision-ready insights.

- 🎓 **Background:** Currently pursuing a Bachelor of Business Administration (BBA)
- 🛠️ **Skills:** Excel, Statistics, Power BI, Python, SQL, and Interactive Dashboard Creation
- 💼 **Interests:** Data Analytics, Business Intelligence, Data Storytelling, and Retail/E-commerce Operations
- 🎯 **Currently:** Looking for a **Data Analyst** role.

**Let's connect**

- 💼 LinkedIn: _[your-linkedin-url]_
- 🐙 GitHub: _[your-github-url]_
- 📧 Email: _[your-email]_

⭐ *If you found this project helpful, please consider giving the repository a star!*

# India Data Analyst Job Postings: 2023 Baseline

What do India analyst job postings ask for, and in what order should a fresher learn those skills? This project analyses a 2023 snapshot of postings and presents the answer in two Tableau dashboards.

This is a 2023 baseline, not a picture of the current market. A 2026 follow-up using a different source is planned.

## Why I Built This Project

As someone starting a career in data analytics, I wanted to understand what employers actually look for when hiring data analysts in India. Instead of relying on generic learning roadmaps, I used real job posting data to identify the most requested skills, understand how they appear together, and build a practical learning priority list for freshers.

## Dashboards


### What to learn first

![What to learn first](images/Dashboard_skills.png)

### Who is hiring, and for whom

![Who is hiring, and for whom](images/Dashboard_hiring.png)

## Key Findings

- SQL appears in 63.0% of postings that list skills, ahead of Excel (42.0%) and Python (41.1%).
- SQL + Excel together appear in 80.6% of those postings; adding Python reaches 86.4%.
- Python + SQL is the most common skill pair (33.1%), followed by SQL + Tableau (26.4%) and Excel + SQL (24.4%).
- SQL is the most-listed skill in every experience group, from 55.1% (Internship) to 70.8% (Senior).
- In this dataset, Hyderabad accounts for 52.7% of the postings that name a city, followed by Bengaluru (13.3%).

**What this means for a fresher:** Start with SQL, followed by Excel, and then build Python skills. Excel and Python are requested almost equally often (42.0% vs 41.1%), but after SQL, adding Excel reaches many more postings (63.0% to 80.6%) than adding Python after Excel (80.6% to 86.4%).

## Data

**Source:** Hugging Face dataset `arkodeep/jobdata`, licence AFL-3.0.

**Filtering:** Filtered to India analyst roles (Data Analyst, Business Analyst, Senior Data Analyst).

| Processing stage | Rows |
|---|---:|
| Original job postings dataset | 51,088 |
| Postings after initial India and analyst-role filtering | 9,091 |
| India analyst postings after cleaning | 7,870 |
| Postings with skills listed | 6,297 |
| Postings that name a city | 3,301 (42% of 7,870) |

**Data cleaning and preparation:**

- Parsed posting dates into a consistent date format and used the 2023 dataset as the analysis baseline.
- Removed duplicate postings to avoid counting the same job more than once.
- Standardised city names and handled missing or unrecognised location values.
- Distinguished city-level locations from remote, hybrid, and other location types.
- Kept postings without listed skills in the overall dataset but excluded them from skill-share calculations.

## Method

The analysis was performed using Python and pandas, with cleaned summary datasets exported for Tableau visualisation.

- **Skill frequency:** Identified mentions of each selected skill in job descriptions and calculated the percentage of postings mentioning that skill out of all 6,297 postings with listed skills.
- **Skill coverage:** Calculated cumulative coverage by identifying postings mentioning SQL, then SQL + Excel, and finally SQL + Excel + Python. Each step represents postings containing all the skills accumulated up to that point.
- **Skill combinations:** Counted postings containing each pair of skills and calculated their share among postings with listed skills. A posting could contribute to multiple pairs.
- **Experience classification:** Inferred experience levels using keywords in job titles, grouping postings into categories such as Internship, Junior, Senior, and Not Stated.
- **Location analysis:** Counted postings by standardised city names, using only postings with an identifiable city for city-share calculations.
- **Visualisation:** Exported summary CSV files and used Tableau to create two dashboards covering skill priorities, skill combinations, experience levels, and hiring locations.

## Decisions and Trade-offs

Three important decisions shaped this analysis:

1. **Defining a skill mention:** I used a predefined keyword-based approach to identify skills in job descriptions. For example, SQL, Excel, Python, and Tableau were treated as individual skills. This made skill counting consistent across postings, although keyword matching cannot determine the actual proficiency required or whether a skill was mandatory or optional.

2. **Inferring experience levels:** Since experience requirements were not consistently available, I classified postings using keywords in job titles. Categories such as Internship, Junior, and Senior were inferred from title descriptions rather than verified experience requirements. This approach made comparison possible but may have resulted in some classification errors.

3. **Handling missing skills:** Out of 7,870 India analyst postings, 1,573 (20.0%) did not have skills listed. I retained these postings in the overall dataset but excluded them from skill-frequency and skill-combination calculations. This avoided incorrectly treating missing skill information as evidence that employers did not require those skills.

These decisions prioritise consistency and transparency while acknowledging the limitations of job-posting data.

## Limitations

- One source and one year (2023); results describe this dataset, not the whole India market.
- A mention is not proficiency: a posting listing SQL does not say how well it is needed.
- Experience level is inferred from job-title keywords, not stated in the data. The Internship (n=178) and Junior (n=206) groups are small, so differences of a few points are uncertain.
- Shares do not add to 100% because a posting can list several skills, and skill pairs overlap.
- The Hyderabad share may reflect how the data was collected, not hiring volume.
- Only 42% of analyst postings name a city, so the city chart covers a subset.

## Repository Structure

- `data/summary/` – Summary CSVs behind the charts.
- `images/` – Tableau dashboard screenshots.
- `analysis.ipynb` – Data cleaning, preprocessing, and analysis notebook.

Summary files include:

- `q1_top_skills.csv`
- `q2_top_cities.csv`
- `q3_top_skill_pairs.csv`
- `q4_top_skills_by_level.csv`
- `q4_group_sizes.csv`
- `coverage_steps.csv`
- `kpis.csv`
- `remote_share.csv`

## Tools and Technologies

- **Python:** Data cleaning, preprocessing, and analysis.
- **Pandas:** Data manipulation and statistical calculations.
- **Tableau:** Interactive dashboards and data visualisation.
- **Jupyter Notebook:** Exploratory data analysis and workflow documentation.

**Use of AI tools:** I used AI tools as a supporting assistant for reviewing chart presentation, refining explanations, and improving README documentation. The data cleaning, analysis logic, calculations, and execution of the project were carried out by me using Python and Tableau.



## Author

**Tejas Kolathapully**
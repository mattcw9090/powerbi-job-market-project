# Power BI Job Market Project

I built **DataSearch**, a Power BI report on the data science job market, from a CSV of 25,114 job postings (2017–2021) with job titles, seniority, years of experience, skills, pay, location and company details. I cleaned the data in Power Query, split the skills list into its own table, added DAX measures, and designed a four-page report with a home menu and image buttons to move between pages.

The focus is turning a messy text column (a Python-style list of skills in each posting) into something you can analyse, then showing which skills, roles and companies stand out for data jobs.

**Skills shown:** Power Query (M), splitting text into rows, one-to-many data modelling, DAX measures, Top N filtering, bookmarks and image buttons for navigation, custom page backgrounds, slicers.

## Model

```mermaid
erDiagram
    "Job Postings" ||--o{ "Job Skills" : "Job Posting ID"
    LocalDateTable ||--o{ "Job Postings" : "Job Posting Date"
```

- `Job Postings` has one row per job posting (25,114 rows), loaded straight from the CSV.
- `Job Skills` has one row per skill per posting. It comes from the same CSV, keeping only `Job Posting ID` and the skills list, which is split into rows.
- `Job Skills` relates many-to-one to `Job Postings` on `Job Posting ID` (single-direction filtering), so the slicers on posting columns also filter the skills visuals.
- `LocalDateTable` is Power BI's automatic date table for `Job Posting Date`, which gives the Year → Quarter → Month → Day hierarchy used in the trend charts.
- `_Measures` is a separate table that only holds the measures.

## Report

| Page | What it shows |
|---|---|
| **Home** | A "DataSearch: Data Science Job Market Insights" menu with three image buttons (Jobs, Skills, Company) that jump to each page using bookmarks |
| **Jobs** | Cards for posting count and average years of experience; average years of experience by position level (columns); job postings over time by position level (stacked area); **Job Skills Overview** treemap of the top 20 skills, grouped by job title |
| **Skills** | Cards for the number of postings that list skills and the number of distinct skills; skill counts (columns); a matrix of **% Skill in Posting** by skill and job title; the top 10 skills' % Skill in Posting over time (line) |
| **Company** | A gauge for average pay; average years of experience by company industry (top 10 industries by postings) and position level (scatter); posting count by company and job title (table); average years of experience by company size (scatter, sized by posting count) |

Every analysis page has the same slicer panel on the left (Job Title, Job Position Level, Company Name, Company Size, Company Industry and a Job Posting Date range) and a home icon in the top right that goes back to the Home page.

A report-level filter limits every page to eight data job titles: Business Analyst, Data Analyst, Data Architect, Data Engineer, Data Science Manager, Data Scientist, Machine Learning Engineer and Research Analyst.

### Design

- 1280×720 pages, each with its own custom background image (header with the DataSearch logo, page title and panels for the visuals)
- Image buttons and icons (home, jobs, skills, company) linked to bookmarks for app-style navigation
- The original background and icon files are in `Images/`

## Data

`job_postings.csv` (one row per job posting, 25,114 rows, posted from 1 January 2017 to 31 December 2021).

| Area | Columns |
|---|---|
| Posting | (unnamed index column, loaded as `Column1`), `Job Posting ID`, `Job Posting Date`, `Number of Applicants` |
| Role | `Job Title`, `Job Title Full`, `Job Title Additional Info`, `Job Position Type`, `Job Position Level`, `Years of Experience`, `Job Skills`, `Job Location` |
| Pay | `Minimum Pay`, `Maximum Pay`, `Pay Rate` (`yr` or `hr`) |
| Company | `Company Name`, `Company Industry`, `Company Size` |

`Job Skills` is stored as text that looks like a Python list, for example `['agile', 'excel']`.

## Power Query

Both tables read the same CSV. Techniques used:

- Promoting headers and setting column types (`Job Postings`)
- Keeping only `Job Skills` and `Job Posting ID` for the skills table
- Cleaning the list text by replacing `[`, `]`, `'` and spaces with nothing
- Splitting `Job Skills` by comma **into rows**, so each skill gets its own row
- Filtering out blank skills (postings with an empty list)
- Standardising `powerbi` to `power_bi`

## DAX

**Measures** (`_Measures` table):

| Measure | Formula |
|---|---|
| `Posting Count` | `COUNT('Job Postings'[Job Posting ID])` |
| `Skill Count` | `COUNT('Job Skills'[Job Skills])` |
| `% Skill in Posting` | `[Skill Count] / [Posting Count]` |
| `Average of Average Pay` | `AVERAGE('Job Postings'[Average Pay])` |

**Calculated column** (on `Job Postings`):

- `Average Pay`: the midpoint of the pay range, `('Job Postings'[Maximum Pay] + 'Job Postings'[Minimum Pay]) / 2`

Because `Job Skills` filters through to `Job Postings`, `% Skill in Posting` gives the share of postings that ask for a skill in the current selection (for example, by job title in the Skills matrix).

## Key findings

From the dataset behind the report, using the same eight data job titles as the report filter (9,536 postings):

- **SQL and Python lead:** SQL appears in 46.3% of postings and Python in 43.2%, followed by cloud (34.5%), AWS (31.8%), machine learning (21.4%) and Azure (20.8%).
- **Each role asks for different skills:** SQL is in 73.1% of Data Analyst postings (then Python 46.0% and Tableau 44.3%); Data Scientists mostly need Python (58.8%) and machine learning (48.9%); Data Engineers need AWS (68.5%) and cloud (65.9%); Business Analysts most often list agile (41.1%) and Excel (27.0%).
- **Postings grew each year:** from 1,157 in 2017 to 3,105 in 2021.
- **Experience rises with level:** on average 0.3 years for internships, 1.7 for entry level, 3.7 for associate, 5.4 for mid-senior, 8.9 for director and 14.3 for executive roles.
- **Most postings are mid-senior** (5,589), and Internet, IT & Services and Staffing & Recruiting are the industries posting the most data jobs.
- **Pay is sparse:** only 717 of the 9,536 postings include a pay range, so treat the average pay gauge (about $116k) as indicative only.

## Setup

1. Install Power BI Desktop (a recent version that opens PBIP projects). Power BI Desktop runs on Windows; I built this on a Mac using a Windows virtual machine (Parallels).
2. Clone this repo and open `Job Market Analysis.pbip`. The report opens with the last refreshed data, so you can explore it straight away.
3. The raw data (`job_postings.csv`, about 6 MB) is included in this repo under `Data/`. Both queries (`Job Postings` and `Job Skills`) load it from an absolute path on my machine (`C:\Mac\Home\Documents\Job Market Project\job_postings.csv`, my Mac's Documents folder as seen from Parallels), so refresh will fail until you point them at your local copy.
4. In Power BI Desktop, go to **Home → Transform data → Data source settings**.
5. Under **Data sources in current file**, select the source for `job_postings.csv` and choose **Change Source**. There is only one source listed, because both tables use the same file, so this updates both queries at once.
6. Browse to `Data/job_postings.csv` in your cloned repo, select it, and confirm. Leave the other CSV options as they are (comma delimiter, UTF-8).
7. Close the dialog and choose **Refresh**.

No sign-in, credentials or gateway are needed; the CSV is the only data source.

## Where to look

Everything is stored as plain text (PBIP/TMDL/PBIR), so it can be read without opening Power BI:

- Relationships: `Job Market Analysis.SemanticModel/definition/relationships.tmdl`
- Tables (with their Power Query code in the `partition` block): `Job Market Analysis.SemanticModel/definition/tables/Job Postings.tmdl` and `Job Skills.tmdl`
- Measures: `Job Market Analysis.SemanticModel/definition/tables/_Measures.tmdl`
- Report pages and visuals: `Job Market Analysis.Report/definition/pages/`
- Bookmarks used for navigation: `Job Market Analysis.Report/definition/bookmarks/`
- Report-level filter (the eight job titles): `Job Market Analysis.Report/definition/report.json`
- Page backgrounds and icons: `Images/`

# HR Analytics Dashboard – Accenture Project 4 (Power BI)

An HR analytics report in Power BI covering workforce composition, attrition, recruitment, performance, compensation and training for a ~50,000-employee Indian services organisation.

**File:** `Pr.4_accenture_completed.pbix`

## Business questions
1. How big is the workforce and how is it split by department, city, gender and job level?
2. How many people leave, why, and who are they (gender, salary, department)?
3. How healthy is the hiring funnel and which sources work best?
4. How are performance, pay and training distributed?

## Dashboard Preview
![Workforce] <img width="1282" height="716" alt="A page 1" src="https://github.com/user-attachments/assets/4a075e37-bd42-4b87-b863-644818b5d216" />

![Attrition] <img width="1275" height="713" alt="A Page 2" src="https://github.com/user-attachments/assets/7d3674af-5784-46e9-a010-44e998c24671" />

![Recruitment, Performance & Pay] <img width="1285" height="718" alt="A Page 3" src="https://github.com/user-attachments/assets/3c0e6fcb-efc3-49ab-8c88-062135384905" />

## Data model (star-ish schema)

| Type | Table | Rows | Notes |
|---|---|---|---|
| Dimension | DimEmployee | 50,000 | ID, name, gender, dept, location, job level |
| Dimension | DimDepartment / DimLocation / DimJobLevel | 15 / 12 / 10 | Lookup tables |
| Dimension | DimDate (1) | 1,461 | 2022-01-01 to 2025-12-31 |
| Fact | FactWorkforce | 50,000 | Salary, tenure, experience, status, salary band |
| Fact | FactAttrition | 8,000 | Exit records with reason |
| Fact | FactCompensation | 50,000 | Base, bonus, variable pay, total CTC |
| Fact | FactPerformance | 150,000 | 3 rating records per employee |
| Fact | FactRecruitment | 500,000 | Candidate, source, stage, date |
| Fact | FactTraining | 250,000 | Course category, completion flag |

Relationships: all facts link to FactWorkforce (EmployeeID) or to Dim tables (DepartmentID, LocationID, JobLevelID, DateKey). Several DimEmployee-to-dimension links are inactive.

## Report pages
- **Page 1 – Workforce overview:** KPI cards (Total Employees, Active, Inactive, Attrition Rate %, Average Salary), employees by department and gender, by job level, by city, department bar, gender donut, attrition by gender.
- **Page 2 – Attrition analysis:** cards (Total Attrition, Attrition Rate %, Male/Female Attrition, Avg Salary of Attrited), attrition reasons, tenure, department, job level, performance category, salary band.
- **Page 3 – Recruitment, Performance, Compensation & Training:** built in `Pr.4_accenture_completed.pbix`. 5 KPI cards (Total Candidates, Avg Performance Rating, Total Promotions, Avg Cost to Company, Courses Completed), recruitment funnel by stage, average CTC by department, candidates by year and by source, courses completed by category, and performance-rating distribution. Navigation buttons link all three pages. Optional extra DAX measures are in `Page3_DAX_and_Build_Guide.md`.

## Key measures (already in the model)
Total Employees, Total Active / Inactive, Attrition Rate %, Average Salary, Total Attrition, Male/Female Attrition, Average Salary of Attrited, attrition-reason counts and percentages.

## What the data says
Salary figures are shown in rupees (assumed from the Indian cities; the model has no currency field).


| Area | Finding |
|---|---|
| Workforce | 50,000 employees; 60.8% male, 39.2% female; average salary ≈ ₹31.4 lakh |
| Status | 48,006 active, 1,994 inactive (3.99%) |
| Exits (FactAttrition) | 8,000 records (16% of headcount); 60% male / 40% female, mirroring the workforce mix, so no gender skew |
| Attrition reasons | Evenly split: Better Salary 1,636, Relocation 1,634, Career Growth 1,616, Personal 1,588, Work-Life Balance 1,526 |
| Attrition by segment | Very flat across departments (3–5%), cities and job levels; no obvious hotspot |
| Salary of leavers | Avg ≈ ₹31.7 lakh vs ₹31.4 lakh overall, so leavers are not paid less |
| Recruitment | 500,000 candidates 2022–2025, ~125K per year; 13.0% (65,027) reached Joined or Retained; 25,121 (5.0%) were retained |
| Source effectiveness | All six sources (Referral, LinkedIn, Consultancy, Campus, Naukri, Indeed) convert almost identically |
| Performance | Ratings: 3 = 35%, 4 = 40%, 5 = 15% (55% rated 4 or 5); 18% of records flagged high performer; 8.9% promoted |
| Training | 92% completion; all seven categories within 91.8–92.2% |
| Compensation | Average CTC ≈ ₹33.1 lakh; average bonus ≈ ₹4.1 lakh |

Overall insight: the dataset looks synthetic and uniformly distributed, so differences between segments are small. The value of the dashboard is the framework and KPIs, not a standout hotspot.

## Data-quality findings and fixes (important)
1. **Two attrition definitions disagree.** `Total Attrition` counts FactAttrition (8,000), but `Attrition Rate %` uses Inactive status (1,994 = 3.99%). Only 310 of the 8,000 exited employees are marked Inactive in FactWorkforce. Pick one definition; the replacement measure `Attrition Rate (Exits) %` is in the build guide.
2. **`Male %` / `Females %`** on FactAttrition divide attrition counts by *Total Employees*, so they are not the share of attrition. Use `Male Attrition %` / `Female Attrition %` from the build guide.
3. **Average Salary of Attrited** relies on TREATAS; it works but will change if the attrition definition changes.
4. Pages still have default names (Page 1/2/3); consider renaming them.
5. `Variable Pay %` has outliers (max 164%) because some base salaries are very low.

## How to use
1. Open `Pr.4_accenture_completed.pbix` in Power BI Desktop and go to Page 3.
2. Apply the measure fixes above (DAX in `Page3_DAX_and_Build_Guide.md`), then Refresh and Save.
4. Optional: publish to Power BI Service.

## Tech stack
Power BI Desktop, DAX, Power Query, star-schema data modelling.

## Author
Mohammad Taqi

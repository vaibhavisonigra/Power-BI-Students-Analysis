# 🎓 Student Performance Dashboard

### Academic & Behavioral Insights \| Power BI

```{=html}
<p align="center">
```
`<img src="assets/dashboard-banner.png" alt="Student Performance Dashboard banner" width="100%">`{=html}
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<b>`{=html}Turning student data into meaningful academic and behavioral
insights.`</b>`{=html}
```{=html}
</p>
```
```{=html}
<p align="center">
```
`<img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black" alt="Power BI">`{=html}
`<img src="https://img.shields.io/badge/Domain-Education-167D9A" alt="Education">`{=html}
`<img src="https://img.shields.io/badge/Analysis-Academic%20%26%20Behavioral-1D8A75" alt="Academic and Behavioral Analysis">`{=html}
```{=html}
</p>
```

------------------------------------------------------------------------

## 📌 Project Overview

The **Student Performance Dashboard** is an interactive Power BI project
designed to analyze students' academic performance, attendance patterns,
and behavioral records.

It combines four datasets into a connected data model and presents the
results through interactive dashboards, KPI cards, charts, slicers, and
an individual student drillthrough profile.

**Main objectives** - Monitor overall student performance and
attendance. - Compare average scores across subjects and classes. -
Understand behavior incident patterns and categories. - Explore
individual student academic and behavioral records. - Support
data-driven academic monitoring and follow-up.

## 🧰 Tools & Technologies

-   **Power BI Desktop** --- data modeling, DAX, visualizations, report
    design
-   **Power Query** --- data preparation and cleaning
-   **DAX** --- measures and calculated metrics
-   **CSV files** --- source datasets

## 📂 Dataset Description

The project uses four CSV datasets:

  -----------------------------------------------------------------------
  Dataset                 Main columns            Purpose
  ----------------------- ----------------------- -----------------------
  `Students csv`          StudentID, Name,        Student details and
                          Gender, Class, Section  grouping

  `Attendance csv`        StudentID, Date,        Attendance analysis
                          Status, Reason          

  `Scores csv`            StudentID, Subject,     Academic score analysis
                          ExamType, Score,        
                          MaxScore, Term          

  `Behavior csv`          StudentID, Date,        Behavioral incident
                          BehaviorType, Notes     analysis
  -----------------------------------------------------------------------

A Calendar table was also created to support date-based analysis.

## 🔗 Data Model

The `Students` table acts as the central student dimension and connects
to the three transaction tables using `StudentID`.

-   `Students[StudentID]` → `Attendance[StudentID]`
-   `Students[StudentID]` → `Scores[StudentID]`
-   `Students[StudentID]` → `Behavior[StudentID]`
-   `Calendar[Date]` → date fields used for time-based analysis

The student relationships use a **one-to-many** pattern, with Students
on the one side and the activity/record tables on the many side.
Calendar relationships support date filtering for attendance and
behavior trends.

> Confirm the exact relationship directions and active/inactive status
> in the submitted PBIX model view before publishing.

## 🧹 Data Preparation

The data preparation workflow included: - Reviewing the four source
tables and their columns. - Checking and setting appropriate data
types. - Reviewing blank/null values and data consistency. - Using
consistent table and field names in the report. - Creating a Calendar
table for time-based analysis. - Establishing relationships through
`StudentID` and dates.

## 📐 Key DAX Measures

The report uses DAX measures for the main KPIs and chart calculations.
The core calculations include:

``` dax
Total Students =
DISTINCTCOUNT('Students csv'[StudentID])

Average Score =
AVERAGE('Scores csv'[Score])

Average Score % =
DIVIDE(
    SUM('Scores csv'[Score]),
    SUM('Scores csv'[MaxScore])
)

Total Exam Records =
COUNTROWS('Scores csv')

Total Behavior Incidents =
COUNTROWS('Behavior csv')

Students with Behavior =
DISTINCTCOUNT('Behavior csv'[StudentID])

Total Attendance Records =
COUNTROWS('Attendance csv')

Present Records =
CALCULATE(
    COUNTROWS('Attendance csv'),
    'Attendance csv'[Status] = "Present"
)

Absent Records =
CALCULATE(
    COUNTROWS('Attendance csv'),
    'Attendance csv'[Status] = "Absent"
)

Attendance Rate % =
DIVIDE(
    [Present Records],
    [Total Attendance Records],
    0
)
```

Additional behavioral measures used in the report:

``` dax
High Risk Students =
CALCULATE(
    DISTINCTCOUNT('Behavior csv'[StudentID]),
    'Behavior csv'[BehaviorType] IN {
        "Absent without notice",
        "Disruptive",
        "Late"
    }
)

Positive Behavior Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS('Behavior csv'),
        'Behavior csv'[BehaviorType] IN {
            "Helpful",
            "Participative"
        }
    ),
    [Total Behavior Incidents],
    0
)
```

**Metric definitions** - **High Risk Students:** distinct students with
at least one record in the selected behavior categories: Absent without
notice, Disruptive, or Late. This is a project-defined monitoring rule,
not a formal clinical or institutional risk classification. - **Positive
Behavior Rate:** Helpful and Participative records divided by all
behavior incident records. It represents the share of positive behavior
records, not a measured improvement over time. - **Attendance Rate:**
Present attendance records divided by all attendance records in the
current filter context.

The report also uses student-filtered measures for the Student Profile
drillthrough page.

## 📊 Dashboard Pages & Visuals

### 1. Academic Overview

The main academic page summarizes student performance and attendance.

**KPI cards** - Total Students - Attendance % - Average Score

**Visuals** - Average Score by Subject & Class --- clustered column
chart - Performance Trend by Term --- line chart - Student-wise Academic
Performance --- table with conditional formatting - Behavior Types
Distribution --- donut chart

**Slicers** - Class - Section - Subject - Term

**GIF preview**

![Academic Overview dashboard GIF]<img width="635" height="361" alt="Screenshot 2026-12-21 212806" src="https://github.com/user-attachments/assets/3f0d663d-dbfd-4d02-afdb-f7fca9c68f36" />


### 2. Behavior Analysis

This page focuses on student behavior patterns and incident monitoring.

**KPI cards** - Total Behavior Incidents - High Risk Students - Positive
Behavior Rate - Students with Behavior

**Visuals** - Behavior Trend Over Time --- line chart - Recent Behavior
Incidents --- table with behavior-category formatting

**Slicers** - Class - Section - Subject - Term

**GIF preview**

![Behavior Analysis dashboard GIF]<img width="638" height="358" alt="Screenshot 2026-12-21 212831" src="https://github.com/user-attachments/assets/12395ac4-4fbb-4f5d-808c-a99962560026" />


### 3. Student Profile --- Drillthrough

The Student Profile page provides a focused view of an individual
student.

**KPI cards** - Student Total Score - Student Attendance Rate - Student
Behavior Incidents

**Visuals** - Performance Trend by Term and Subject - Behavior Details
by Behavior Type - Recent Student Records

The page uses `StudentID` as its drillthrough field so a user can open
the profile for a selected student from a source visual.

**GIF preview**

![Student Profile dashboard GIF]<img width="638" height="365" alt="Screenshot 2026-12-21 212850" src="https://github.com/user-attachments/assets/0a098a06-497d-4034-8fc1-e936df7e4e20" />


## 🎛️ Interactivity

-   **Slicers:** filter report data by Class, Section, Subject, and
    Term.
-   **Drillthrough:** open an individual Student Profile from a selected
    student.
-   **Cross-filtering:** interact with supported visuals to explore
    related records.
-   **Conditional formatting:** highlight student score performance and
    behavior categories.

> Add the Academic & Behavioral bookmark navigation and report-page
> tooltips here once they are implemented and tested in the PBIX. Do not
> describe them as completed until verified.

## 💡 Example Business Questions

This dashboard can help explore questions such as: 1. Which subjects and
classes have higher or lower average scores? 2. How does performance
change across terms? 3. What is the attendance rate across classes and
sections? 4. Which behavior categories occur most frequently? 5. Which
students have academic, attendance, or behavioral records that may need
follow-up?

## 🔍 Key Insights

Use this section to add findings after reviewing the final report and
applying relevant filters. Examples of insight areas: - Subjects/classes
with the highest and lowest average scores. - Terms showing changes in
average performance. - Classes or sections with comparatively lower
attendance. - Most frequent behavior categories. - Students whose score,
attendance, and behavior patterns may need further review.

*Avoid adding numerical claims here until they have been checked against
the final PBIX.*

## 🖼️ Screenshots & GIF Assets

Create an `assets` folder in the GitHub repository and add these files:

``` text
Student-Performance-Dashboard/
│
├── README.md
├── Student-Performance-Dashboard.pbix
└── assets/
    ├── dashboard-banner.png
    ├── academic-overview.gif
    ├── behavior-analysis.gif
    └── student-profile.gif
```

Replace the GIF placeholders above with screen recordings of each
completed report page. Keep the filenames the same, or update the image
paths in this README.

## 🚀 How to Use

1.  Download or clone this repository.
2.  Open `Student-Performance-Dashboard.pbix` in Power BI Desktop.
3.  If prompted, update the CSV source paths to match your local files.
4.  Refresh the data.
5.  Use the slicers and visuals to explore academic and behavioral
    insights.
6.  Right-click a student in a supported student visual and use **Drill
    through → Student Profile** to view the individual profile.

## 📦 Deliverables

-   Power BI report (`.pbix`)
-   Four source CSV datasets (if permitted to share)
-   README documentation
-   Dashboard screenshots/GIF recordings

## 🔮 Future Improvements

-   Add verified report-page tooltips with mini charts/metrics.
-   Add and test bookmark navigation between Academic and Behavioral
    views.
-   Add mobile layout if required.
-   Add more validated student-level trend and comparison measures.

## 👩‍💻 Author

VAIBHAVI SONIGRA
*Data Analytics \| Power BI Project*

------------------------------------------------------------------------

```{=html}
<p align="center">
```
`<b>`{=html}Thank you for viewing this
project!`</b>`{=html}`<br>`{=html} `<i>`{=html}Learn • Perform •
Grow`</i>`{=html}
```{=html}
</p>
```

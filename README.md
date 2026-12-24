# TechSkillTracker – Tech Skills BI Dashboard
TechSkillTracker is a Streamlit-based Business Intelligence dashboard that analyzes technology job market trends. Explore in-demand skills, salary distributions, hiring locations, skill combinations, demand forecasting, and personalized career roadmaps through interactive visualizations.

## Overview

**TechSkillTracker** is an interactive Business Intelligence dashboard designed to analyze technology job market trends and help users understand the demand for technical skills.

Built using Python and Streamlit, the application transforms job market data into meaningful insights through interactive visualizations, salary analysis, skill comparisons, demand forecasting, and personalized career roadmaps.

It helps students, job seekers, and professionals identify trending technologies, explore career opportunities, and make informed career decisions.

## Features

- **Job Market Overview:** View key metrics such as total job openings, unique technical skills, companies, and average salaries.
- **In-Demand Skills Analysis:** Identify the most frequently requested technical skills.
- **Salary Analysis:** Explore salary distributions across different technical skills.
- **Location-Based Analysis:** Understand job opportunities across different locations.
- **Skill Demand Trends:** Track how the demand for technical skills changes over time.
- **Skill Comparison:** Compare job demand and salary distributions between two technical skills.
- **Skill Co-occurrence Analysis:** Discover technical skills that frequently appear together in job postings.
- **Demand Saturation Index:** Analyze the relationship between job openings and the number of hiring companies.
- **Trend Forecasting:** Estimate future skill demand using linear regression.
- **Career Roadmaps:** Explore career paths, required skills, salary expectations, and progression opportunities for different technology roles.
- **Personalized PDF Reports:** Generate downloadable reports with career insights and market analysis.
- **Advanced Filters:** Filter data based on skills, locations, experience, and dates.
- **Raw Data Explorer:** Search and explore job market records.
- **Theme Support:** Switch between light and dark themes.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend / Framework | Streamlit |
| Data Processing | Pandas, NumPy |
| Data Visualization | Plotly |
| PDF Generation | ReportLab |
| Data Storage | CSV Files |

## Project Structure

```text
TechSkillTracker/
│
├── app.py
│
├── data/
│   ├── sample_job_data_1.csv
│   └── sample_job_data_2.csv
│
├── attached_assets/
│
├── .streamlit/
│   └── config.toml
│
├── pyproject.toml
├── uv.lock
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd TechSkillTracker
```

### 3. Install Dependencies

Make sure Python 3.11 or later is installed.

```bash
pip install -r requirements.txt
```

Alternatively, install the dependencies using:

```bash
pip install streamlit pandas numpy plotly reportlab kaleido matplotlib sendgrid
```

### 4. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser.

## Dataset Requirements

The application automatically reads CSV files from the `data/` directory.

Each CSV file must contain the following columns:

| Column | Description |
|---|---|
| Job Title | Technology job position |
| Tech Skill | Required technical skill |
| Company | Hiring company |
| Location | Job location |
| Salary (in LPA) | Salary in Lakhs Per Annum |
| Experience Required (in years) | Required experience |
| Date Posted | Job posting date |

Multiple CSV files can be placed inside the data directory and processed together.

## Dashboard Modules

### 1. Overview
Displays important job market statistics and key insights.

### 2. Visualizations
Provides interactive charts for skill demand, salary analysis, geographic distribution, temporal trends, skill comparisons, skill co-occurrence, demand saturation, and forecasting.

### 3. Raw Data
Allows users to search, filter, and explore the underlying job market dataset.

### 4. Career Roadmap
Provides career guidance for roles such as:
- Data Scientist
- Full Stack Developer
- Machine Learning Engineer
- DevOps Engineer

## Forecasting Method

The application uses a linear regression-based approach to analyze historical monthly job posting trends and estimate skill demand for the next three months.

## Future Enhancements

- Integration with real-time job market APIs.
- Machine learning-based demand prediction.
- Additional technology career roadmaps.
- Advanced personalized career recommendations.
- Expanded job market analytics.

## Project Contributors

Developed as an academic Business Intelligence project.

## License

This project is developed for educational and learning purposes.

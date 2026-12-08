# PSSA Performance Analyzer

This is a web application designed to help teachers review PSSA results and identify students that might need additional support on specific skills.

This project was developed as a senior project at Pennslyvania College of Technology. It focuses on making assessment data easier to search and interpret for a school instead of teachers having to navigate large csv's full of unneccessary information.

## Features
- Find assessment records by using local IDs, year, grade, and/or subject
- Filter using ELA, Math, or Science results for grades 3-8
- Display scale scores, total raw scores, and performance levels
- View available assessment skills/anchors for selected year, grade, and subject
- Identify students needing support by sorting lowest-highest score on selected anchor
- Display max score for an anchor when data is present
- Download student assessment results or skill rankings as CSV files
- Login required before viewing data

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Python | Application logic and database queries |
| Flask | Web framework and routing |
| MySQL | Storage of assessment data |
| PyMySQL | Connection between Python and MySQL |
| HTML / CSS | Web interface |
| Gunicorn | Production WSGI server |
| Nginx | Reverse proxy in the deployed environment |
| DigitalOcean | Hosting for the deployed application |

## Project Structure

```text
pssa_analysis/
├── app.py              # Flask application, authentication, and queries
├── requirements.txt    # Python dependencies
├── static/             # CSS
├── templates/          # HTML pages (login/mainpage)
└── .gitignore
```

## How Does it Work?

The application connects to MySQL database which contains PSSA records. After logging in, the user can search for students and/or choose filters for year, grade, and subject.

For selected skill, the application retreives student anchor scores and orders the results lowest-highest. This is so teachers can identify students who may benefit from additional help or practice in specific areas.

The application uses the following database objects:
- **test_results** - student assessment info like year, grade, subject, and overall scores
- **anchors** - anchor codes with their descriptions
- **student_anchor_scores** - used to get individual student's scores
- **anchor_max_scores** - the max anchor score by year and anchor ID (from anchors)

## Accessing the Application

The application is hosted at https://pssaanalyzer.com.

Access is only allowed to authorized users. After sign in, users can search assessment records, explore anchors, indentify who may need more support, and export results.

## Security

This application has multiple safeguards for accessing the data:

- Administrator authentication with hashed password
- Login required access for searches
- Tokens for login/logout forms
- Parameterized SQL queries for filter values
- Input validation
- Cookie settings and a set permanent session lifetime
- Database connection with read-only account

Student IDs are exactly 4 characters long and searches are limited to 100 IDs at once. There are also result limits.

## Goals

The main goal was to make PSSA data easier to understand and access for the teachers so they can:

1. Find results without manually searching through large csv's
2. Review student performance across years, grades, and subjects
3. Identify specific skills where students struggle
4. Use the results to support instructional planning and target remediation groups

## Author

Developed by Julia Sorgen as a Senior Project at Pennsylvania College of Technology
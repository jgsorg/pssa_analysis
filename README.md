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
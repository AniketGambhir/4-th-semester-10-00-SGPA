# Semester IV SGPA Command Center

A responsive daily activity tracker designed around the VIT AIML Semester IV goal of 10.00 SGPA.

## Features
- Daily checklist for attendance, revision, DSA, practicals and assignments
- Study-session logging by date, subject, duration and activity type
- Daily and weekly study-time summaries
- Seven-day study consistency chart
- Semester subject syllabus progress tracker
- Assignment, chapter and practical task list with due dates
- Assessment marks planner
- 25-minute Pomodoro focus timer
- Export personal data as JSON backup
- Responsive dark interface with neon-lime accents

## Run locally
Open `index.html` in a modern browser. No build step, framework, server or database is required.

## Data storage
Entries are stored in the browser's localStorage on the device/browser being used. They do not automatically sync between devices or browsers. Use **Export my data** regularly to download a backup.

## Publish with GitHub Pages
1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Open the **Actions** tab and allow the workflow to run (or run **Deploy Semester IV Tracker to GitHub Pages** manually).
4. When deployment succeeds, the site will be available at:
   https://aniketgambhir.github.io/4-th-semester-10-00-SGPA/

The assessment tracker records marks but does not calculate official SGPA; use the institute's published grade and credit rules for that.

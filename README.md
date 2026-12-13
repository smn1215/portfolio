# Simran Kaur · The Pipeline Portfolio

A portfolio that behaves like the work I do: raw, messy data goes in, and cleaned, decision-ready data comes out.

**Live site:** https://simran-kaur1215portfolio.vercel.app/

![Portfolio screenshot](screenshot.png)

## Why I built it this way
My tagline is "turns messy data into decisions", and most portfolios only claim that. I wanted this one to show it. The page is structured like the Bronze → Silver → Gold pipeline from my RideFlow project:

- **Bronze:** the page opens as raw, corrupted data (`Simrn Kuar`, `#N/A`, duplicate rows).
- **Silver:** you clean it yourself, and the failing tests turn green.
- **Gold:** the finished, decision-ready content: projects, skills and contact.

The "View as" switch comes from my Northstar Commerce Analytics project. There, Row-Level Security shows regional managers and executives different views of the same data. Here, recruiters, hiring managers and engineers see different views of the same portfolio.

## What's in it
- **Squeegee hero:** drag across a wall of corrupted records to clean it and reveal the page.
- **Fix the data:** click each failing row to repair it and turn the tests green.
- **View as:** switch between Recruiter, Hiring manager and Engineer to change what each project shows.
- **Query bar:** run SQL-style queries like `SELECT * FROM projects WHERE type = 'AI'`.
- **Churn playground:** a toy churn model and PSI drift meter inspired by my PulseConnect project (illustrative, not the trained model).
- **Architecture viewer:** click a project to watch its pipeline run step by step.

## Design decisions
- **Content first.** My name, tagline and key facts are real text in the page the whole time, so nothing important is hidden behind an animation.
- **Accessible.** Visitors who prefer reduced motion get the clean version straight away, and everything works with a keyboard.
- **Light and dark.** The theme follows the visitor's system, with a manual toggle.
- **No dependencies.** One HTML file with no frameworks or build step, so it loads fast and is easy to host anywhere.

## Tech
Plain HTML, CSS and JavaScript (canvas for the hero). Hosted on Vercel.

## Run locally
Open `index.html` in a browser.

## Contact
smrn.kaur5121@gmail.com · [LinkedIn](https://linkedin.com/in/simran-kaur1215)

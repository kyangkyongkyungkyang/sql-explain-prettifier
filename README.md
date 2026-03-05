# SQL Explain Plan Prettifier

A lightweight, zero-dependency web tool that turns raw SQL execution plan text into a visual, color-coded display.

**[Live Demo](https://YOUR_GITHUB_USERNAME.github.io/sql-explain-prettifier/)**

## Features

- **PostgreSQL** `EXPLAIN` / `EXPLAIN ANALYZE` text format
- **Oracle** `DBMS_XPLAN.DISPLAY` output
- **Auto-detection** of database type
- **3 views**: Tree (visual hierarchy), Table (structured grid), Highlighted (color-coded raw text)
- **Color coding** by operation type:
  - Red: Full table scans (Seq Scan, TABLE ACCESS FULL)
  - Green: Index scans
  - Yellow: Nested loops
  - Blue: Hash/Merge joins
  - Orange: Sort / Materialize
  - Purple: Aggregation
- **Cost bar**: relative cost visualization per node
- **Row estimate mismatch warning**: flags nodes where actual rows differ significantly from estimated
- **Statistics summary**: total cost, planning/execution time, operation counts
- Built-in **examples** for both PostgreSQL and Oracle
- **Single HTML file** - no build step, no dependencies

## Usage

1. Open `index.html` in a browser (or visit the demo page)
2. Paste your `EXPLAIN ANALYZE` or `DBMS_XPLAN` output
3. Click **Prettify** (or press `Ctrl+Enter`)
4. Switch between Tree / Table / Highlighted views

## Deploying to GitHub Pages

1. Create a new GitHub repository
2. Push this project
3. Go to Settings > Pages > Source: Deploy from branch (`main`, `/root`)
4. Your demo is live at `https://<username>.github.io/sql-explain-prettifier/`

## Tech Stack

- Vanilla HTML/CSS/JavaScript
- Zero dependencies
- Single file (`index.html`)

## License

MIT

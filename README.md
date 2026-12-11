# FitnessDB

FitnessDB is a Flask web app for exploring workout exercises. Browse the full exercise list with images, look up exercises by the muscle they target, or search by name.

## Features

- Home page with search across muscles and exercises
- Grid of all exercises with images
- Individual exercise pages with descriptions and images
- Browse muscle groups and see which exercises target each one
- Data stored in a SQLite database and queried with Python

## Built With

- [Flask](https://flask.palletsprojects.com/) for the web framework
- SQLite (via Python's built-in `sqlite3` module) for the database
- HTML and CSS for the front end

## Getting Started

### Prerequisites

- Python 3.x

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/rjaxxx/FITNESSDB.git
   cd FITNESSDB
   ```

2. Install Flask:
   ```bash
   pip install flask
   ```

3. Run the app:
   ```bash
   python routes.py
   ```

4. Open your browser at `http://127.0.0.1:5000`.

The database (`fitness.db`) is included in the repo, so no setup step is needed.

## Project Structure

```
FITNESSDB/
├── routes.py       # Flask routes and app entry point
├── fitness.db      # SQLite database of exercises, muscles, and images
├── fitnessdb.sql   # SQL schema and data
├── static/         # CSS and images
└── templates/      # HTML templates
```

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Run the app
python app.py               # starts on http://localhost:5001

# Run tests
pytest                      # all tests
pytest tests/test_foo.py    # single file
pytest -k "test_name"       # single test by name

# Install dependencies
uv pip install -r requirements.txt
```

## Architecture

This is **Spendly**, a Flask expense tracker built as a step-by-step student workshop.

**Stack:** Flask + SQLite (no ORM) + Jinja2 templates + vanilla JS

**Key files:**
- `app.py` — all routes live here; placeholder routes are stubs students fill in per step
- `database/db.py` — students implement `get_db()`, `init_db()`, `seed_db()` in Step 1; SQLite connection uses `row_factory` and foreign keys
- `templates/base.html` — shared layout; all pages extend this
- `static/css/style.css` / `static/js/main.js` — pre-built styles and JS

**Route structure (planned):**
| Route | Status |
|---|---|
| `/`, `/login`, `/register` | Implemented |
| `/logout` | Step 3 |
| `/profile` | Step 4 |
| `/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete` | Steps 7–9 |

**Database:** SQLite file at `expense_tracker.db` (gitignored). The `database/db.py` module is the sole interface — routes should call `get_db()` directly, no ORM.

**Virtual environment:** Uses `uv`. Activate with `source .venv/Scripts/activate` on Windows/bash.

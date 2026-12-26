# Team Availability Tracker

Flask + SQLite + plain JavaScript. Each team member has a card with an availability toggle.

## Setup and run

Needs Python 3.9+.

    python -m venv .venv
    source .venv/bin/activate      # Windows: .venv\Scripts\activate
    pip install -r requirements.txt
    python app.py

Open http://127.0.0.1:5000. `team.db` is created with 6 sample members on first run; delete it to reset. Set `PORT` if 5000 is taken.

## API

- `GET /members` returns `[{"id", "name", "role", "available"}]`
- `PATCH /members/<id>` with `{"available": true}` returns the updated member (400 for bad input, 404 for unknown id)

## Behavior

- A card changes color only after the server replies.
- If a save fails or takes over 8 seconds, the app re-reads the saved state and shows an error. If the server is unreachable, it shows the last confirmed state.
- Changes made in another tab appear after a refresh.

To try a failure: stop the server, then flip a toggle.

## Screenshots

![Desktop](screenshots/desktop.png)

<img src="screenshots/phone.png" alt="Phone" width="300">

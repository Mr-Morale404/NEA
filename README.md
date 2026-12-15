# SMART SKIPPER
**A cricket team selector that picks the strongest XI from real match data.**

Smart Skipper is a desktop application for cricket captains and coaches. You record your players and match scorecards, choose the conditions of your next game, and Smart Skipper ranks your squad by performance to recommend a balanced team of 11.

Built in Python with a Tkinter interface and a MongoDB database as my A-Level Computer Science NEA project (Nov 2025 – Mar 2026).

---

## Features

### User accounts
- Sign up and log in with passwords securely hashed using **bcrypt**
- Every player and match record is scoped to the logged-in user, so each captain only sees their own squad

### Player management
- Create, search, update and delete player profiles
- Store each player's role (batter, bowler, all-rounder, wicket-keeper batter), batting style and bowling style (pace, off spin or leg spin, left or right arm)

### Match management
- Record full match details: date, format, type, venue, ground, opposition, toss and result
- Enter batting, bowling and fielding scorecards, including how each batter was dismissed, wickets taken, catches and stumpings

### Team generation
1. **Filter matches** by type (League, Cup, Friendly), format (T20, 40 overs, ODI), venue (Home, Away, Neutral) and time period (last month, 3 months, 6 months or year)
2. **Choose a team composition** across 5 groups: batters, spinners, pacers, all-rounders and wicket-keepers
3. **Generate the team.** A MongoDB aggregation pipeline ranks players within each role:

| Role | Ranked by |
|---|---|
| Batters | Total runs |
| Pace bowlers | Total wickets |
| Spin bowlers | Total wickets |
| All-rounders | Total runs, then total wickets |
| Wicket-keepers | Total runs, then dismissals (catches + stumpings) |

Validation makes sure the team has exactly 11 players, rejects negative and non-integer limits, and warns you if your composition differs from a balanced XI (4 batters, 2 spinners, 2 pacers, 2 all-rounders, 1 wicket-keeper).

---

## Tech stack

| Area | Technology |
|---|---|
| Language | Python |
| Interface | Tkinter |
| Database | MongoDB (via PyMongo) |
| Security | bcrypt password hashing |

## Project structure

```
NEA/
├── bff/                # Backend: data layer
│   ├── database.py     # MongoDB connection, CRUD operations and team-generation pipeline
│   ├── models.py       # Account, Player and Match dataclasses
│   └── enums.py        # Roles, bowling styles, match filters and results
├── gui/                # Tkinter interface
│   ├── main.py         # Entry point
│   ├── auth.py         # Login and sign-up
│   ├── home.py         # Home page
│   ├── player.py       # Player management
│   ├── match.py        # Match management and scorecards
│   ├── teamGen.py      # Match filters and team composition
│   └── teamDisplay.py  # Generated team display
└── testing/            # Tests for the database, models, enums and GUI
```

---

## Getting started

### Prerequisites
- Python 3
- [MongoDB Community Server](https://www.mongodb.com/try/download/community) running locally on `mongodb://localhost:27017/`

### Installation

```bash
git clone https://github.com/Mr-Morale404/NEA.git
cd NEA
pip install pymongo bcrypt
```

### Run

```bash
python -m gui.main
```

The app creates a `smart_skipper_db` database automatically the first time it connects.

---

## Author

**Kaushal Thatta**, MEng Computer Science student at UCL
[LinkedIn](https://www.linkedin.com/in/kaushal-thatta)

# Med-Q — Hospital Queue Dashboard

Med-Q is a capstone project that simulates a hospital queue management dashboard. It gives staff a real-time view of patient flow and estimated wait times, and gives patients a simple check-in/status experience.

**Live demo:** https://medq-peach.vercel.app

## Features

- Patient check-in and queue visualization
- Real-time queue updates via Socket.IO
- JWT-based authentication for staff/patient flows
- Estimated wait-time display backed by a Python regression model (retrained after visits)
- REST API endpoints for queue and prediction data
- Historical/analytics views for queue activity

## Tech Stack

- **Frontend:** React, Chart.js / D3
- **Backend:** Python, Flask, Flask-SocketIO
- **Data/ML:** scikit-learn (wait-time prediction), PostgreSQL
- **Testing:** PyTest

## Local Setup

> Exact commands may vary by environment; see `package.json` and backend requirements in the repo.

```bash
git clone https://github.com/neutral207/medq.git
cd medq
pip install -r requirements.txt
npm install
```

Run backend and frontend in separate terminals:

```bash
python app.py
npm start
```

## Project Status

Capstone prototype (pre-alpha). Built as a team project; active development has paused.

## Team

- Joel Simpson — Project Lead / Backend Developer
- Gustavo Bastos — Full Stack Developer
- Cheyenne McMahan — Machine Learning Engineer
- Chad Gibson — Mentor / Instructor

## License

MIT (see repository history; license file to be added).

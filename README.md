# EigenRank – Social Network Influence Analyzer

A beginner-friendly Python + Flask + React project that ranks people using
eigenvector centrality.

## Requirements
- Python 3.10+
- Node.js 18+

## 1. Start the backend

Open a terminal:

```bash
cd EigenRank/backend
python -m venv venv
```

Activate the environment:

Windows PowerShell:
```powershell
.\venv\Scripts\Activate.ps1
```

Windows Command Prompt:
```bat
venv\Scripts\activate
```

macOS/Linux:
```bash
source venv/bin/activate
```

Install dependencies and start Flask:

```bash
pip install -r requirements.txt
python app.py
```

The API runs at http://127.0.0.1:5000

## 2. Start the frontend

Open a SECOND terminal:

```bash
cd EigenRank/frontend
npm install
npm run dev
```

Open the localhost address printed by Vite (usually http://localhost:5173).

Keep both terminals running while using the application.

## How to use
1. Add people in the Users section.
2. Add directed connections. "A follows B" means A points to B.
3. Click **Analyze influence**.
4. The ranking and scores appear below.

The starter project uses a small sample network. You can remove users and connections
from the UI and create your own network.

## API
`POST /analyze`

Example JSON:
```json
{
  "users": ["Alice", "Bob", "Charlie"],
  "connections": [["Alice", "Bob"], ["Bob", "Charlie"]]
}
```

Response:
```json
{
  "ranking": [
    {"name": "Charlie", "score": 0.7071},
    {"name": "Bob", "score": 0.5},
    {"name": "Alice", "score": 0.0}
  ],
  "method": "eigenvector centrality"
}
```

Note: exact values and ordering depend on the network structure. For disconnected
or unsuitable directed graphs, the backend safely reports a useful validation error.

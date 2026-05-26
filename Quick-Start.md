# Quick Start Guide ⚡

Get Ask My PostgreSQL Database running in 5 minutes!

## Prerequisites

- Python 3.10+
- Node.js 18+
- PostgreSQL (local or remote)
- Ollama

## Step 1: Install Ollama (2 minutes)

```bash
# macOS
brew install ollama

# Linux
curl -fsSL https://ollama.com/install.sh | sh

# Pull model
ollama pull llama3.2
```

## Step 2: Clone & Setup Backend (1 minute)

```bash
# Clone repository
git clone https://github.com/kjosh2008/ask-my-postgres-database.git
cd ask-my-postgres-database/backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure database
cp .env.example .env
nano .env  # Edit with your database credentials
```

**Edit `.env`:**
```env
DB_HOST=localhost
DB_NAME=your_database
DB_USER=postgres
DB_PASSWORD=your_password
```

## Step 3: Setup Frontend (1 minute)

```bash
cd ../frontend

# Install dependencies
npm install
```

## Step 4: Start Application (30 seconds)

**Terminal 1 - Backend:**
```bash
cd backend
source venv/bin/activate
python main.py
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

## Step 5: Open & Test (30 seconds)

1. Open http://localhost:3000
2. Click an example question
3. See the magic happen! ✨

---

## 🎉 You're Done!

Try these questions:
- "Who are the highest paid employees?"
- "Which departments are over budget?"
- "Show me all employees in Finance"

## Next Steps

- Read the [User Guide](User-Guide) for advanced features
- Check [Query Examples](Query-Examples) for inspiration
- Configure [Embeddings](Embeddings-Guide) for semantic search

## Troubleshooting

**Backend won't start?**
- Check Ollama is running: `ollama list`
- Verify database connection: `psql -h localhost -U postgres`

**Frontend shows blank page?**
- Check browser console (F12) for errors
- Verify backend is running at http://localhost:8000

**Still stuck?**
- See [Troubleshooting](Troubleshooting) guide
- Open an [issue](https://github.com/kjosh2008/ask-my-postgres-database/issues)

---

[← Back to Home](Home) | [Installation Guide →](Installation)

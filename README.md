# Job Scraper

A job scraping pipeline that collects job listings and optionally stores them into a database.

---

## 📦 Features

- Scrapes job listings from configured sources
- Supports database storage (optional)
- Simple pipeline execution

---

## ⚙️ Setup

### 1. Clone the repository
```bash
git clone <repo-url>
cd job_scraper
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Configure environment variables
If you want to enable database storage:
```bash
cp .env.example .env
```
- Then edit .env and fill in required values:
- Database credentials
- API keys (if any)
- Other configuration settings
- ⚠️ Make sure .env is not committed to version control.

## 🚀 Run the Pipeline
```bash
python run_pipeline.py
```
## 🧾 Notes
.env.example contains all required configuration keys
.env is your local environment file
Database saving only works when .env is properly configured

## 📁 Project Structure
```bash
job_scraper/
│
├── run_pipeline.py
├── db.py
├── models.sql
├── scrapers/
├── .env.example
├── requirements.txt
└── README.md
```
# AI Business Report Generator

An AI-powered business analytics application that converts Excel and CSV files into meaningful business reports with KPIs, charts, AI-generated insights, recommendations, and downloadable PDF reports.

It also supports automated report generation using UiPath whenever a new file arrives in a monitored folder.

## 🚀 Features

- Upload CSV, XLSX, and XLS files.
- Automatically clean data by removing empty rows and duplicates.
- Detect date, revenue, sales, and category columns automatically.
- Calculate important business KPIs:
  - Total and Average
  - Median
  - Month-on-month growth
  - Best and worst performing months
  - Top categories
  - Outlier detection
  - Missing-value detection
- Generate AI-based executive summaries and business recommendations.
- Generate PDF reports with charts and KPI tables.
- Send reports through email using SMTP.
- Automate the complete reporting process using UiPath.
- Supports light and dark mode.

## 🔄 Project Workflow

```text
Excel / CSV Upload
        |
        v
   Pandas Processing
  (Clean Data + KPIs)
        |
        v
    AI / LLM Engine
 (Insights and Risks)
        |
        v
 Matplotlib + ReportLab
    (Charts + PDF)
        |
        v
    Email Delivery
        |
        v
    UiPath Automation
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python 3 | Backend programming |
| Pandas | Data cleaning and analysis |
| OpenPyXL | Excel file processing |
| FastAPI | Backend REST API |
| Uvicorn | API server |
| Python Multipart | File upload support |
| Python Dotenv | Environment configuration |
| Anthropic Claude API | AI-generated insights |
| Matplotlib | Data visualization |
| ReportLab | PDF generation |
| SMTP | Email delivery |
| React 18 | Frontend development |
| Babel Standalone | React JSX support |
| HTML, CSS, JavaScript | UI development |
| UiPath Studio | Workflow automation |
| Requests | API communication |
| Git & GitHub | Version control |

## 📁 Project Structure

```text
ai-business-report-generator/
│
├── backend/
│   ├── app.py
│   ├── analyzer.py
│   ├── llm_insights.py
│   ├── pdf_builder.py
│   ├── mailer.py
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   └── index.html
│
├── uipath/
│   ├── UIPATH_GUIDE.md
│   └── watch_folder.py
│
├── sample_data/
│   └── sales_sample.csv
│
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10 or above
- Visual Studio Code
- Git
- Internet connection

### Step 1: Clone the Repository

```bash
git clone https://github.com/thanam-2005/ai-business-report-generator.git

cd ai-business-report-generator
```

### Step 2: Navigate to Backend

```bash
cd backend
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows PowerShell:**

```bash
venv\Scripts\Activate.ps1
```

**Mac / Linux:**

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### Step 5: Configure Environment Variables

Create a `.env` file using `.env.example`.

Add your configuration:

```env
ANTHROPIC_API_KEY=your_api_key
LLM_MODEL=claude-sonnet-4-6

MAIL_USER=your_email@gmail.com
MAIL_PASS=your_app_password

SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
```

**Note:** API keys and email passwords should be kept private. Never upload the `.env` file to GitHub.

The application can also work without an AI API key using its rule-based insights generator.

### Step 6: Run the Application

```bash
python -m uvicorn app:app --reload --port 8000
```

Open the application in your browser:

http://localhost:8000

Upload the sample CSV file and generate your first business report.

## 📊 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check application status |
| POST | `/api/analyze` | Upload and analyze business data |
| GET | `/api/reports/{id}.pdf` | Download generated PDF |

Interactive API documentation:

http://localhost:8000/docs

## 🤖 UiPath Automation

UiPath automates the complete business reporting workflow.

### Automation Steps

1. Monitor a specific folder for new Excel or CSV files.
2. Detect newly uploaded files.
3. Send the file to the FastAPI backend using an HTTP Request.
4. Automatically analyze the business data.
5. Generate a PDF business report.
6. Send the report through email.
7. Move processed files into a separate folder.
8. Schedule automation using UiPath Orchestrator.

### Python Alternative

If UiPath is not available, use the Python folder-watching script.

```bash
pip install requests

python uipath/watch_folder.py ./inbox you@company.com
```

## 📈 Expected Output

The application generates a business report containing:

- Executive Summary
- Total Revenue and Average Revenue
- Monthly Sales Performance
- Best and Worst Performing Months
- Category-wise Analysis
- Business Insights
- Identified Risks
- Recommendations
- Charts and Visualizations

## 🔮 Future Enhancements

- KPI templates for HR, Finance, and Marketing.
- Sales forecasting using Statsmodels.
- Report history using SQLite.
- Docker integration.
- Cloud deployment using Render or Railway.
- Advanced interactive dashboards.
- Automated scheduled email reports.

## 👩‍💻 Author

**Thanalakshmi G**

*Fresher | Final Year B.Tech CSBS Student*

- 📧 Email: [ganeshanthano@gmail.com](mailto:ganeshanthano@gmail.com)
- 📱 Phone: +91 8939247594
- 🔗 LinkedIn: [Thanalakshmi G](https://linkedin.com/in/thanalakshmi-g-aa1055291)
- 💻 GitHub: [thanam-2005](https://github.com/thanam-2005)

---

⭐ If you find this project useful, consider giving it a star!

**Thank you for visiting my project!**

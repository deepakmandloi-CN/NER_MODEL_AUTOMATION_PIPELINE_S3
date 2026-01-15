# AUTOMATED-NER-DATA-PIPELINE

📄 Resume NER Pipeline — Streamlit | MySQL | AWS S3 | Snowflake

An end-to-end automated system that extracts structured candidate details from resumes (PDF/DOCX/TXT) using custom NER logic and loads the cleaned data into MySQL, AWS S3, and Snowflake for analytics and storage.

🚀 Project Overview

This project provides a complete data engineering workflow where resumes uploaded through a Streamlit web app are automatically:

Parsed from PDF/DOCX/TXT

Processed with NER to extract Name, Email, Phone, Skills, Education

Saved into MySQL as the operational database

Converted to CSV and uploaded to AWS S3

Ingested into Snowflake via COPY INTO

Displayed back to the user inside Streamlit

This pipeline demonstrates real-world data engineering concepts like ingestion, transformation, storage, cloud integration, staging, and warehouse loading.

🏗️ Architecture Diagram (Conceptual)
          ┌──────────────┐         ┌──────────────┐
          │   Resumes     │         │  Streamlit    │
          │ PDF / DOCX    │         │   Frontend    │
          └──────┬────────┘         └──────┬────────┘
                 │                         │
                 ▼                         ▼
         ┌────────────┐          ┌──────────────────────┐
         │  Text       │          │ NER Extraction Logic │
         │ Extraction  │────────▶ │ (Name, Email, etc.) │
         └────────────┘          └─────────┬────────────┘
                                           ▼
                                ┌──────────────────┐
                                │   MySQL Storage   │
                                └─────────┬─────────┘
                                           ▼
                           ┌─────────────────────────┐
                           │  CSV Creation & Upload   │
                           │         to S3            │
                           └───────────┬──────────────┘
                                       ▼
                            ┌───────────────────────┐
                            │  Snowflake Data Load   │
                            │  (COPY INTO from S3)   │
                            └────────────────────────┘

✨ Features
✔ Resume File Support

PDF

DOCX

TXT

✔ Custom NER using Regex + Heuristics

Extracts:

Full Name

Email

Phone

Technical Skills

Education details

✔ Multi-Storage Integration

MySQL (CRUD database)

AWS S3 (Data lake for CSV)

Snowflake (Data warehouse & analytics)

✔ Automated ETL

Resume → Text → NER → DataFrame → CSV → S3 → Snowflake

✔ Clean Web UI

Built with Streamlit.

📂 Project Structure
📦 Resume-NER-Pipeline
│
├── streamlit_app.py       # Main application
├── requirements.txt       # Dependencies
└── README.md              # Documentation

🔧 Tech Stack
Layer	Technology
UI	Streamlit
Text Parsing	pdfplumber, python-docx
NER	Regex + heuristic extraction
Database	MySQL
Cloud Storage	AWS S3
Data Warehouse	Snowflake
Programming	Python
🛠️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/your-username/Resume-NER-Pipeline.git
cd Resume-NER-Pipeline

2️⃣ Create Virtual Environment
python -m venv env
source env/bin/activate     # Linux/Mac
env\Scripts\activate        # Windows

3️⃣ Install Requirements
pip install -r requirements.txt

🔑 Environment Variables

Create a .env file OR set system environment variables:

MySQL
MYSQL_HOST=localhost
MYSQL_USER=root
MYSQL_PASS=your_password
MYSQL_DB=candidate_info

AWS
AWS_ACCESS_KEY_ID=YOUR_KEY
AWS_SECRET_ACCESS_KEY=YOUR_SECRET
S3_BUCKET=your-bucket
AWS_REGION=us-east-1

Snowflake
SNOW_USER=USER
SNOW_PWD=PASSWORD
SNOW_ACCOUNT=ACCOUNT
SNOW_WAREHOUSE=WAREHOUSE
SNOW_DATABASE=CANDIDATE_INFO
SNOW_SCHEMA=PUBLIC

▶️ Run the Application
streamlit run streamlit_app.py

🧠 How the Pipeline Works
1. Upload Resume Files

Users upload multiple resume files through the UI.

2. Text Extraction

PDF → pdfplumber

DOCX → python-docx

TXT → UTF-8 decode

3. NER Extraction

Custom logic extracts:

Names using patterns & heuristics

Emails & phone numbers via regex

Skills via predefined keyword matching

Education via rule-based scanning

4. Insert Into MySQL

Records are upserted using:

INSERT ... ON DUPLICATE KEY UPDATE

5. Export to S3

A CSV file is created dynamically

Uploaded to an S3 bucket

6. Load into Snowflake

Temporary Snowflake stage is created

COPY INTO loads CSV to table

🗄️ MySQL Table Schema
CREATE TABLE candidate_details (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    email VARCHAR(255) UNIQUE,
    phone VARCHAR(50),
    skills TEXT,
    education TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

❄️ Snowflake COPY Command Used
COPY INTO CANDIDATE_DETAILS
(name, email, phone, skills, education, created_at)
FROM @TMP_STAGE/<file>
FILE_FORMAT = (TYPE = 'CSV')
ON_ERROR = 'CONTINUE';

🧪 Sample Output Preview

Streamlit shows the final cleaned DataFrame:

name	email	phone	skills	education	created_at
📦 requirements.txt

(Already included but documented)

✔ Streamlit
✔ pdfplumber
✔ python-docx
✔ boto3
✔ snowflake-connector
✔ pandas, numpy

📊 Future Enhancements

Replace regex NER with spaCy custom model

Add candidate ranking / scoring

Add dashboard in Power BI

Add resume file storage versioning

Add monitoring (CloudWatch or Snowflake logs)

👨‍💻 Author

Deepak – Data Engineer
Cloud Nexus
Contact via GitHub / LinkedIn

If you want, I can also:

✅ Format this README with emojis
✅ Add architecture images
✅ Add badges (Python version, Star/Fork badges)
✅ Create a professional GitHub repository structure

Just tell me — “make it more advanced”, “add badges”, or “make it look premium”.

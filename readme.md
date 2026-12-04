CYBERFOXXX

AI-Based Fake Identity & Document Screening System

An AI-assisted identity and document screening platform designed to support document authenticity checks, identity verification, anomaly analysis and risk assessment.

CYBERFOXXX brings together document-processing services and a web-based screening interface to help officers review potentially suspicious identity documents.

Project context: Smart India Hackathon (SIH) 2026 — Problem Statement SIH26-26188.

⸻

Overview

Identity-document fraud can involve altered personal information, manipulated photographs, forged documents and identity impersonation.

CYBERFOXXX aims to support the screening process by combining multiple verification stages into one platform.

The system is designed to process identity documents, collect verification results, calculate risk indicators and present findings for human review.

Important: CYBERFOXXX is a decision-support prototype. Its automated results are intended to assist human investigation, not replace legal or official identity-verification decisions.

⸻

Key Features

* Document Upload: Upload identity documents for screening.
* OCR and MRZ Processing: Extract document information and support machine-readable-zone validation.
* Document Tamper Analysis: Analyze documents for potential image manipulation.
* Face Verification: Compare facial information for identity verification.
* Liveness Support: Includes a separate face authentication and liveness module.
* Anomaly Analysis: Provides an anomaly-analysis service and associated API route.
* Identity Validation: Supports identity-validation operations.
* Risk Assessment: Retrieve and calibrate screening risk information.
* Watchlist Screening: Check screening records against configured watchlist data.
* Identity Linkage: Retrieve and link identity-related screening information.
* Audit Logging: Maintain screening-related audit records.
* Blockchain Ledger: Support tamper-evident screening audit records.
* Role-Based Access: Separate officer and administrator application routes.

⸻

Technology Stack

Layer	Technologies
Frontend	React 19, Vite
Styling	Tailwind CSS
State Management	Zustand
API Communication	Axios
Backend	Python, FastAPI
Database	MongoDB
Database Driver	Motor, PyMongo
Authentication	JWT-based authentication utilities
API Documentation	FastAPI / OpenAPI
Version Control	Git and GitHub

⸻

System Architecture

flowchart TD
    A[Officer Login] --> B[Document Upload]
    B --> C[Screening API]
    C --> D[Document Processing]
    D --> E[OCR and MRZ]
    D --> F[Tamper Analysis]
    D --> G[Anomaly Analysis]
    D --> H[Face Verification]
    D --> I[Identity Validation]
    E --> J[Screening Results]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K[Risk Assessment]
    K --> L[Officer Review]
    L --> M[Human Decision]
    M --> N[Audit Logging]
    N --> O[Blockchain Ledger]
    C --> P[(MongoDB)]
    J --> P
    N --> P

The diagram represents the intended screening workflow and the application’s major components. Actual execution paths may vary depending on the configured services.

⸻

Application Workflow

1. Authentication: Officers and administrators access the application through role-protected routes.
2. Document Upload: An officer uploads an identity document.
3. Screening Creation: The backend creates a screening record.
4. Document Analysis: OCR, MRZ, tamper, anomaly and identity-related services provide analysis results.
5. Risk Assessment: Screening information is used for risk retrieval and calibration.
6. Watchlist Screening: The application can perform configured watchlist checks.
7. Identity Linkage: Related identity information can be retrieved and linked.
8. Officer Review: The officer examines the available evidence and results.
9. Decision Recording: An officer decision can be submitted through the screening API.
10. Audit and Ledger: Screening-related events can be recorded for audit purposes.

⸻

Project Structure

frontend-starter/
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   │   └── client.js
│   │   ├── components/
│   │   ├── pages/
│   │   ├── store/
│   │   └── App.jsx
│   │
│   ├── backend/
│   │   ├── database/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── seed/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── main.py
│   │   └── requirements.txt
│   │
│   ├── package.json
│   └── vite.config.js
│
├── Anomaly_Detection/
├── Face_authentication_and_liveness/
├── idenity-validation/
├── ocr and mrz models/
├── risk-calibration/
├── tamper_detection/
│
├── .gitignore
└── README.md

⸻

Backend API Modules

The FastAPI application registers routes for the following capabilities:

Module	API route prefix / purpose
Authentication	/auth
Screening	/screening
Blockchain	/blockchain
Audit	/audit
Identity	/identity
Risk	/risk
Scan	/api
Watchlist	/watchlist
Face Authentication	/api/face
Tamper Detection	/api/tamper
Identity Validation	/api/identity-validation
OCR / MRZ	/api/ocr
Anomaly Detection	/api/anomaly
Screening Pipeline	/api/pipeline

The API base URL used by the frontend defaults to:

http://localhost:8000/api

⸻

Getting Started

Prerequisites

* Node.js and npm
* Python 3
* MongoDB
* Git

1. Clone the repository

git clone https://github.com/manoj-debug-source/cyberfoxxx.git
cd cyberfoxxx

2. Configure the backend

cd frontend/backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

Create a local .env file in the backend directory.

Configure the following environment variables using your own MongoDB connection details and secure credentials:

MONGO_URI=your_mongodb_connection_string
MONGO_DB_NAME=cyberfoxxx

Do not commit .env files or expose credentials in source code.

3. Start the backend

From frontend/backend, with the virtual environment activated:

uvicorn main:app --reload --port 8000

Backend root:

http://localhost:8000/

Interactive API documentation:

http://localhost:8000/docs

4. Configure the frontend

Open a second terminal:

cd frontend
npm install

Optionally configure the frontend API URL in frontend/.env:

VITE_API_BASE_URL=http://localhost:8000/api

5. Start the frontend

npm run dev

Open:

http://localhost:5173

⸻

Security Considerations

* Environment variables are used for database configuration.
* JWT authorization headers are attached to API requests by the frontend client.
* Protected frontend routes check authentication and user roles.
* SHA-256 hashing is used in the project’s document-integrity workflow.
* Screening and audit records support traceability.
* Sensitive credentials, private keys and local environment files should never be committed to GitHub.

⸻

Current Scope and Limitations

CYBERFOXXX is an evolving academic and hackathon project.

* Automated analysis should be treated as decision support.
* Model performance must be evaluated against appropriate datasets before operational use.
* Face verification and liveness results require suitable testing.
* Watchlist accuracy depends on the quality and completeness of configured records.
* Blockchain-related functionality should not be interpreted as proof that every stored record is independently immutable or externally verified.
* Individual AI modules may have separate setup and runtime requirements.

⸻

Future Enhancements

* Improve OCR accuracy across different identity-document formats.
* Expand MRZ validation and document consistency checks.
* Improve explainability of tamper and anomaly results.
* Strengthen face verification and liveness evaluation.
* Improve risk calibration and uncertainty reporting.
* Expand officer investigation and case-management workflows.
* Improve automated testing and deployment.
* Add comprehensive system monitoring and security auditing.

⸻

Contributors

Developed as a collaborative Smart India Hackathon project.

Project: CYBERFOXXX
Category: Blockchain & Cybersecurity
Problem Statement: SIH26-26188

⸻

Disclaimer

CYBERFOXXX is an academic prototype developed for identity and document screening research. It is not an officially certified border-control system and must not be used as the sole basis for legal, immigration or identity decisions.

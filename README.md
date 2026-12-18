🧫 Microbiology Lab & Analysis Platform

A full-stack web application and machine learning service designed to streamline microbiology laboratory workflows, sample tracking, and automated analysis.

🏗️ Project Architecture

This repository is organized as a multi-service monorepo:
Show Code
Download diagram SVG

✨ Key Features

• Sample & Culture Management: Digital logging and tracking of microbial samples, media types, and incubation timelines.
• Automated Analysis & Prediction: Dedicated model-service for running classification, growth prediction, or image/data analysis on lab results.
• Quality Control & Reporting: Structured validation of test results with exportable laboratory reports.
• Role-Based Access: Secure workflows for lab technicians, analysts, and supervisors.

🛠️ Tech Stack

• Frontend: React19 / Vite / CSS
• Backend: Node.js / Express / MongoDB (or PostgreSQL)
• Model Service: Python / FastAPI / Scikit-Learn / TensorFlow

🚀 Getting Started


Prerequisites

• Node.js (v18+ recommended)
• Python (v3.9+ for model-service)
• Database (MongoDB Atlas or local instance)

1. Clone the Repository

bash
git clone https://github.com/SIMON-cloud-tech/Microbiology.git
cd Microbiology
Use code with caution.

2. Install Dependencies

Install root and service-specific packages:
bash
# Root dependencies
npm install

# Backend setup
cd backend
npm install

# Frontend setup
cd ../frontend
npm install

# Model service setup
cd ../model-service
pip install -r requirements.txt
Use code with caution.

3. Environment Variables

Create a .env file in backend/ (and frontend/ or model-service/ if required):
env
PORT=5000
MONGO_URI=your_mongodb_connection_string
MODEL_SERVICE_URL=http://localhost:8000
JWT_SECRET=your_secret_key
Use code with caution.

4. Run the Application

Start each service in a separate terminal window:
bash
# Terminal 1: Start Model Service
cd model-service
uvicorn main:app --reload --port 8000

# Terminal 2: Start Backend API
cd backend
npm run dev

# Terminal 3: Start Frontend
cd frontend
npm run dev
Use code with caution.

📌 Note on Repository Hygiene

Tip: It looks like node_modules/ is currently tracked in the root directory. To keep the repository lightweight, add node_modules/ to your .gitignore and run git rm -r --cached node_modules before your next push.

📄 License

This project is licensed under the MIT License.

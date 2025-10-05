Electronics Health Records System — README
Overview

This repository contains an Electronics Health Records (EHR) system with three separate React projects for different user roles:

Patient App (Electronic_Health_Records_System/ehr)
Allows patients to view medical records, appointments, prescriptions, and communicate with doctors/nurses.

Admin App (Electronic_Health_Records_System/ehradmin)
Provides administrative controls for managing users (patients, staff), system settings, and access permissions.

Doctor & Nurse App (Electronic_Health_Records_System/reactfire)
Enables doctors and nurses to view patient details, add clinical notes, prescriptions, and manage appointments.

Prerequisites

Node.js (v16+ recommended)

npm or yarn

Git

Clone the repository
git clone https://github.com/<your-username>/Electronic_Health_Records_System.git
cd Electronic_Health_Records_System


Replace <your-username> with your GitHub username or repository URL.

Install & Run Projects
1. Patient App
cd ehr
npm install
# Start on port 3000
PORT=3000 npm start


Accessible at http://localhost:3000.

2. Admin App
cd ../ehradmin
npm install
# Start on port 3001
PORT=3001 npm start


Accessible at http://localhost:3001.

3. Doctor & Nurse App
cd ../reactfire
npm install
# Start on port 3002
PORT=3002 npm start


Accessible at http://localhost:3002.

Notes

Each app runs independently. Open separate terminals for concurrent execution.

Make sure any required backend APIs are running before starting the apps.

Environment variables (API URLs, authentication) can be added in .env files inside each project folder.
# 🎧 AcousticSpace — Frontend Module

## AI-Powered Audio Deepfake Detection System

**Role:** Member 4 — Frontend Developer  
**Technology:** React.js | JavaScript | CSS | Axios | React Router | WaveSurfer.js

---

## 📖 Overview

The **AcousticSpace Frontend Module** provides a responsive and user-friendly interface for an AI-powered Audio Deepfake Detection System.

The frontend allows users to register and login securely, upload audio files, visualize audio waveforms, perform deepfake detection through the FastAPI backend, view prediction results, access prediction history, and download detection reports.

The frontend communicates with the backend using **REST APIs** and JWT-based authentication.

---

## 🎯 Main Objectives

- Build a responsive React.js frontend.
- Implement user authentication and protected routes.
- Provide audio upload and validation functionality.
- Visualize uploaded audio using waveforms.
- Integrate the frontend with FastAPI APIs.
- Display AI prediction results and confidence scores.
- Maintain prediction history.
- Provide downloadable detection reports.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript (ES6) | Application logic |
| HTML5 | Page structure |
| CSS3 | Styling and responsive UI |
| React Router DOM | Routing and protected pages |
| Axios | Backend API communication |
| WaveSurfer.js | Audio waveform visualization |
| JWT | User authentication |
| Local Storage | Token management |
| FastAPI | Backend API integration |

---

## 📅 Week 1 — Frontend Foundation & UI Development

### 🎯 Objective

The first week focused on setting up the React frontend and creating the basic application structure and user interface.

### 🔧 Work Completed

- Set up the React.js frontend project.
- Created the basic application structure.
- Developed the navigation bar.
- Created Login and Signup pages.
- Developed the initial Dashboard layout.
- Created reusable React components.
- Added CSS styling for frontend pages.
- Implemented basic routing using React Router DOM.

### ✅ Outcome

A functional frontend foundation with authentication pages, navigation, dashboard structure, and reusable components was created.

---

## 📅 Week 2 — Audio Upload & Waveform Visualization

### 🎯 Objective

The second week focused on developing the audio upload functionality and improving the dashboard experience.

### 🔧 Work Completed

- Developed the **Audio Upload** component.
- Added support for WAV, MP3, and FLAC audio files.
- Implemented audio file type validation.
- Added maximum file size validation of 20 MB.
- Displayed selected file information.
- Added audio duration detection.
- Integrated **WaveSurfer.js** for waveform visualization.
- Added audio playback functionality.
- Improved the Dashboard UI and audio information section.
- Added processing/loading states during audio analysis.

### ✅ Outcome

Users can select valid audio files, view their information, visualize the waveform, and prepare the file for deepfake detection.

---

## 📅 Week 3 — Backend API Integration & Detection

### 🎯 Objective

The third week focused on connecting the React frontend with the FastAPI backend and implementing the actual detection workflow.

### 🔧 Work Completed

- Integrated Axios for API communication.
- Connected the frontend with the FastAPI backend.
- Implemented Login API integration.
- Implemented Signup API integration.
- Implemented audio Prediction API integration.
- Implemented Prediction History API integration.
- Added JWT token handling using Local Storage.
- Implemented protected Dashboard and History routes.
- Connected audio upload with the backend prediction endpoint.
- Displayed Real/Fake prediction results.
- Displayed confidence scores.
- Added detection time and uploaded file information.
- Implemented API error handling for different server responses.

### ✅ Outcome

The frontend became fully connected with the backend, allowing authenticated users to upload audio and receive real AI-based detection results.

---

## 📅 Week 4 — History, Reports, Testing & Finalization

### 🎯 Objective

The fourth week focused on completing remaining frontend functionality, testing the complete workflow, and preparing the module for final integration.

### 🔧 Work Completed

- Developed the **Prediction History** page.
- Connected History page with the backend API.
- Added filename-based history search.
- Added Real/Fake result badges.
- Added confidence percentage and prediction date/time.
- Implemented session-expiry handling.
- Added logout functionality.
- Implemented downloadable detection reports.
- Improved result cards and detection status display.
- Added error and success messages.
- Tested Login, Signup, Upload, Prediction, History, and Logout workflows.
- Removed unused mock data from the frontend.
- Added a root `.gitignore` to keep unnecessary files out of the repository.
- Cleaned and finalized the Member 4 frontend branch.

### ✅ Outcome

The complete frontend workflow was tested successfully and the Member 4 frontend module was finalized for project integration.

---

## 🔄 Frontend Workflow

```text
User
 │
 ▼
Login / Signup
 │
 ▼
JWT Authentication
 │
 ▼
Dashboard
 │
 ▼
Select Audio File
 │
 ▼
File Validation
 │
 ▼
Upload Audio
 │
 ▼
FastAPI Prediction API
 │
 ▼
AI Deepfake Detection
 │
 ▼
Prediction Result
 │
 ├── Real / Fake
 ├── Confidence
 └── Detection Time
 │
 ▼
Prediction History
 │
 ▼
Download Report
📂 Project Structure
acousticspace-frontend
│
├── public
│
├── src
│   ├── api
│   │   ├── api.js
│   │   ├── auth.js
│   │   ├── predict.js
│   │   └── token.js
│   │
│   ├── components
│   │   ├── AudioUpload.jsx
│   │   ├── Navbar.jsx
│   │   ├── ResultCard.jsx
│   │   └── WaveformViewer.jsx
│   │
│   ├── pages
│   │   ├── Dashboard.jsx
│   │   ├── History.jsx
│   │   ├── Login.jsx
│   │   └── Signup.jsx
│   │
│   ├── styles
│   │   ├── AudioUpload.css
│   │   ├── Dashboard.css
│   │   ├── History.css
│   │   ├── Login.css
│   │   ├── Navbar.css
│   │   ├── ResultCard.css
│   │   ├── Signup.css
│   │   └── WaveformViewer.css
│   │
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
│
├── package.json
├── package-lock.json
└── README.md
✨ Key Features
🔐 Authentication
User Registration
User Login
JWT Authentication
Protected Routes
Logout
Session Expiry Handling
🎧 Audio Upload
WAV, MP3 and FLAC support
File validation
20 MB maximum file size
File information display
Audio duration detection
📊 Detection Dashboard
Detection status
Confidence score
Detection time
Audio information
Processing indicator
AI prediction result
🌊 Waveform Visualization
Audio waveform display
Audio playback
WaveSurfer.js integration
📜 Prediction History
Previous prediction records
Real/Fake status
Confidence score
Date and time
Filename search
📄 Detection Report

Users can download a report containing:

Audio file name
Prediction result
Confidence score
Detection time
🔗 API Integration

The frontend communicates with the FastAPI backend through REST APIs.

Integrated APIs
/auth/login
/auth/signup
/predict/
/history/

JWT authentication is used for protected API requests.

📊 Development Status
Module	Status
Login	                                      ✅ Completed
Signup	                                      ✅ Completed
Dashboard	                                  ✅ Completed
Audio Upload	                              ✅ Completed
File Validation	                              ✅ Completed
Waveform Viewer	                              ✅ Completed
Backend API Integration	                      ✅ Completed
JWT Authentication	                          ✅ Completed
Prediction Result	                          ✅ Completed
Prediction History	                          ✅ Completed
Search History	                              ✅ Completed
Report Download	                              ✅ Completed
Logout	                                      ✅ Completed
Frontend Testing	                          ✅ Completed

👩‍💻 Member 4 Contribution
As Member 4 — Frontend Developer, I contributed to:

Designing the React frontend architecture.
Developing Login and Signup interfaces.
Building the Dashboard.
Developing the Audio Upload component.
Implementing audio validation.
Integrating WaveSurfer.js.
Connecting frontend APIs with FastAPI.
Implementing JWT authentication and protected routes.
Developing Prediction History.
Creating the Detection Result component.
Implementing report download functionality.
Testing and refining the complete frontend workflow.
Maintaining and finalizing the frontend Git branch.

🏆 Final Outcome
The AcousticSpace Frontend Module provides a complete interface for the audio deepfake detection system.

Users can:

Register / Login
      ↓
Upload Audio
      ↓
Validate Audio
      ↓
View Waveform
      ↓
Run Detection
      ↓
View Real/Fake Result
      ↓
Check Confidence
      ↓
View Prediction History
      ↓
Download Report

The frontend is integrated with the FastAPI backend and is ready for complete project integration.

🚀 Future Enhancements
Dark Mode
Drag & Drop Audio Upload
Advanced Loading Animations
Improved Mobile Responsiveness
Cloud Deployment
Real-Time Audio Detection
🎧 AcousticSpace
AI-Powered Audio Deepfake Detection System

Frontend Module — Member 4

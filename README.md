# 🎧 AcousticSpace — Frontend Module

## AI-Powered Audio Deepfake Detection System

**Role:** Member 4 — Frontend Developer  
**Technology:** React.js | JavaScript | CSS | Axios | React Router | WaveSurfer.js

---

## 📖 Overview

The **AcousticSpace Frontend Module** provides a responsive and user-friendly interface for the AI-powered Audio Deepfake Detection System.

The frontend allows users to securely register and log in, upload audio files, visualize audio waveforms, receive AI-based prediction results, view prediction history, and download detection reports.

The application communicates with the **FastAPI backend** through REST APIs and uses JWT-based authentication for protected features.

---

## 🎯 Main Objectives

- Build a responsive React.js user interface
- Implement user registration and login
- Provide secure JWT-based authentication
- Enable audio upload and validation
- Display audio waveform and playback
- Integrate the frontend with backend prediction APIs
- Display Real/Fake prediction with confidence score
- Maintain prediction history
- Provide downloadable detection reports

---

# 📅 Weekly Development Work

## 🟦 Week 1 — Frontend Foundation & UI Development

### Objective

The first week focused on setting up the React frontend and creating the basic application structure and user interface.

### Work Completed

- Set up the React.js frontend project
- Created the basic project structure
- Developed the navigation bar
- Created Login and Signup pages
- Designed the initial Dashboard interface
- Created reusable frontend components
- Added CSS styling for the major pages and components
- Implemented React Router navigation

### Week 1 Outcome

The basic frontend structure and major UI pages were successfully created and connected through React routing.

---

## 🟩 Week 2 — Audio Upload & Waveform Module

### Objective

The second week focused on developing the audio upload functionality and improving audio visualization.

### Work Completed

- Developed the **Audio Upload** component
- Added WAV, MP3 and FLAC file support
- Implemented file type validation
- Added maximum file size validation of 20 MB
- Displayed selected file information
- Added audio duration detection
- Implemented audio playback
- Integrated **WaveSurfer.js** for waveform visualization
- Improved the audio player and waveform interface

### Week 2 Outcome

Users can select supported audio files, view their information and duration, play the audio, and visualize its waveform.

---

## 🟨 Week 3 — Backend API Integration & Detection Dashboard

### Objective

The third week focused on connecting the React frontend with the FastAPI backend and implementing the actual audio detection workflow.

### Work Completed

- Integrated Axios for backend communication
- Connected the frontend with the FastAPI prediction API
- Implemented audio upload through `FormData`
- Added JWT token authorization
- Connected the prediction response with the Dashboard
- Displayed Real/Fake prediction
- Displayed confidence score
- Added detection time
- Added processing/loading state
- Added backend error handling
- Connected prediction results with the Result Card

### Week 3 Outcome

The frontend successfully communicates with the backend and displays the AI detection result received from the prediction API.

---

## 🟧 Week 4 — Authentication, History & Final Integration

### Objective

The fourth week focused on completing the remaining frontend functionality and preparing the module for final project integration.

### Work Completed

- Completed JWT-based authentication flow
- Implemented protected Dashboard and History routes
- Added logout functionality
- Added session-expiry handling
- Developed the Prediction History page
- Connected History page with the backend History API
- Added filename-based search in prediction history
- Displayed prediction, confidence and date/time
- Implemented detection report download
- Added API error handling for different backend responses
- Removed unused mock data
- Added and cleaned the root `.gitignore`
- Finalized frontend documentation
- Tested the complete frontend workflow with the backend

### Week 4 Outcome

The Member 4 frontend module was completed and successfully integrated with the backend prediction and history APIs.

---

# ✨ Key Features

## 🔐 Authentication

- User Registration
- User Login
- JWT Authentication
- Protected Routes
- Logout
- Session Expiry Handling

## 🎧 Audio Upload

- WAV, MP3 and FLAC support
- File type validation
- 20 MB maximum file size
- File name and size display
- File type information
- Audio duration detection

## 📊 Detection Dashboard

- Selected Audio File
- Detection Status
- Confidence Score
- Detection Time
- Audio Information
- Processing Indicator
- AI Prediction Result

## 🌊 Waveform Visualization

- Audio waveform display
- Audio playback
- WaveSurfer.js integration
- Audio duration display

## 📜 Prediction History

- Previous prediction records
- Real/Fake status
- Confidence score
- Date and time
- Filename search
- Backend API integration

## 📄 Detection Report

Users can download a detection report containing:

- File Name
- Prediction Result
- Confidence Score
- Detection Time

---

# 🔄 Frontend Workflow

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
Validate & Upload Audio
 │
 ▼
FastAPI Prediction API
 │
 ▼
AI Detection Model
 │
 ▼
Prediction Response
 │
 ▼
Display Result & Confidence
 │
 ▼
Prediction History
 │
 ▼
Download Report
```

---

# 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| HTML5 | Page structure |
| CSS3 | UI styling |
| Axios | Backend API communication |
| React Router DOM | Page navigation and protected routes |
| WaveSurfer.js | Audio waveform visualization |
| JWT | User authentication |
| Local Storage | Token storage |
| Git & GitHub | Version control |

---

# 📂 Project Structure

```text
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
```

---

# ⚛️ React Concepts Used

- Functional Components
- `useState()`
- `useEffect()`
- `useRef()`
- Props
- Conditional Rendering
- React Router DOM
- Axios
- Local Storage
- Form Handling
- API Integration

---

# 🔗 API Integration

The frontend communicates with the FastAPI backend using REST APIs.

### Integrated APIs

- **Authentication API**
  - Login
  - Signup

- **Prediction API**
  - Audio upload
  - Deepfake prediction

- **History API**
  - Retrieve previous predictions

JWT tokens are used to authorize protected API requests.

---

# 📦 Main Components

### `Navbar`
Provides navigation between Dashboard and History and includes logout functionality.

### `AudioUpload`
Handles audio selection, validation, file information and upload initiation.

### `WaveformViewer`
Displays the uploaded audio waveform and provides audio playback.

### `ResultCard`
Displays the prediction result, confidence score, detection time and report download option.

### `Dashboard`
Combines audio upload, waveform visualization, prediction processing and result display.

### `History`
Displays previous prediction records retrieved from the backend.

### `Login`
Handles user authentication and JWT token storage.

### `Signup`
Provides user registration functionality.

---

# 📊 Development Status

| Module | Status |
|---|---|
| React Frontend Setup | ✅ Completed |
| Login | ✅ Completed |
| Signup | ✅ Completed |
| Dashboard | ✅ Completed |
| Audio Upload | ✅ Completed |
| Audio Validation | ✅ Completed |
| Waveform Viewer | ✅ Completed |
| Audio Playback | ✅ Completed |
| Backend API Integration | ✅ Completed |
| JWT Authentication | ✅ Completed |
| Protected Routes | ✅ Completed |
| Detection Result | ✅ Completed |
| Prediction History | ✅ Completed |
| Report Download | ✅ Completed |
| Error Handling | ✅ Completed |
| Final Frontend Integration | ✅ Completed |

---

# 👩‍💻 Member 4 Contribution

As **Member 4 — Frontend Developer**, I contributed to:

- Designing the frontend architecture
- Developing Login and Signup pages
- Building the Dashboard interface
- Implementing Audio Upload functionality
- Adding audio validation and information display
- Integrating WaveSurfer.js for waveform visualization
- Connecting React with FastAPI REST APIs
- Implementing JWT authentication
- Developing the Prediction History page
- Creating the Detection Result module
- Implementing report download functionality
- Handling API errors and session expiry
- Improving the overall frontend UI and user experience
- Completing final frontend integration and testing

---

# 🌱 Future Enhancements

- Dark Mode
- Drag & Drop Audio Upload
- Improved Loading Animations
- Further Mobile UI Optimization
- Cloud Deployment
- Real-Time Audio Detection

---

# 🏆 Conclusion

The **AcousticSpace Frontend Module** provides a complete interface for AI-powered audio deepfake detection.

The module supports authentication, audio upload and validation, waveform visualization, backend prediction integration, result display, prediction history and report generation.

The frontend is now ready to work as the user-facing layer of the complete **AcousticSpace Audio Deepfake Detection System**.

---

## 🎧 AcousticSpace

**Audio Deepfake Detection System**  
**Frontend Module — Member 4**  
**React.js | FastAPI Integration | WaveSurfer.js**

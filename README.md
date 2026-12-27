# Intelligent Health Tracking System

**Mobile Application · Health Informatics · Intelligent Systems**

An Android health-informatics prototype integrating a Kotlin mobile client, PHP/MySQL services and a Python Flask machine-learning backend. The system explores health-metric tracking, data visualization, model-based risk estimation and AI-assisted image analysis in an educational setting.

> Early academic group project (Workshop 2) — a selected example of applied AI and software integration.

## Key capabilities

| Module | Functionality demonstrated |
|---|---|
| Health tracking | Metric selection, manual record entry and historical data visualization |
| Dashboard | A consolidated view of wellness measurements and trends |
| Risk analysis | Random Forest risk estimation; experimental model comparisons include LSTM |
| Food recognition | Camera/gallery image input and Gemini-powered recognition interface |
| Fitness planning | Goal selection and AI-assisted planning interface; saved plan history |

## Application workflow

Sign in → select metrics → record data → review history → explore wellness features

## Application gallery

All screenshots illustrate the original prototype using demonstration data.

| Authentication | Metric selection | Profile update | Record entry |
|---|---|---|---|
| <img src="login.png" width="190" alt="Login"> | <img src="metric-selection.png" width="190" alt="Metric selection"> | <img src="profile-update.png" width="190" alt="Profile update"> | <img src="metric-entry.png" width="190" alt="Metric entry"> |

| Dashboard | Glucose & steps history | Sleep history | Risk analysis |
|---|---|---|---|
| <img src="dashboard.png" width="190" alt="Dashboard"> | <img src="glucose-and-steps-history.png" width="190" alt="Glucose and steps history"> | <img src="sleep-history.png" width="190" alt="Sleep history"> | <img src="risk-analysis.png" width="190" alt="Risk analysis"> |

| Camera permission | Food recognition | Unknown-food result |
|---|---|---|
| <img src="camera-permission.png" width="220" alt="Camera permission"> | <img src="food-recognition.png" width="220" alt="Food recognition"> | <img src="unknown-food-result.png" width="220" alt="Unknown food result"> |

| Goal selection | Fitness overview | Workout plan |
|---|---|---|
| <img src="goal-selection.png" width="220" alt="Goal selection"> | <img src="fitness-overview.png" width="220" alt="Fitness overview"> | <img src="workout-plan.png" width="220" alt="Workout plan"> |

## System architecture

| Layer | Verified technologies |
|---|---|
| Android client | Kotlin, Android Studio, AndroidX, Volley, MPAndroidChart |
| Application backend | PHP, MySQL, HTTP/JSON endpoints |
| AI backend | Python, Flask, scikit-learn, Random Forest, joblib |
| Model experiments | Random Forest and LSTM comparisons in Jupyter |
| AI integrations | Gemini and OpenAI API integration |

The mobile client communicates with PHP services for authentication and records, and Python endpoints for risk estimation and planning. The project includes notebooks for model development and evaluation.

## Project status

This repository is a project showcase. Source files have been reviewed; public source publication and verified setup instructions are pending a security and permissions review. The gallery above includes all 14 original application screenshots.

This educational prototype is not clinically validated and is not intended for medical diagnosis or treatment.

---
Academic group project · Portfolio presented by **Rewa Yones**, Artificial Intelligence undergraduate


<div align="center">

# OneTap Civic (NagarSeva)

**A voice-first, bilingual (Tamil and English) civic complaint management system**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet.js-199900?style=flat&logo=leaflet&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chartdotjs&logoColor=white)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Future Scope](#future-scope)
- [Author](#author)

---

## Overview

**OneTap Civic (NagarSeva)** is a web-based civic complaint management system that lets citizens report public issues such as garbage overflow, water leakage, damaged roads and faulty street lights by speaking or typing in **Tamil or English**.

The system automatically classifies each complaint, detects how urgent it is, flags duplicate reports of the same issue, and presents everything to administrators on a single dashboard.

This was developed as my **B.E. Computer Science and Engineering mini project**, and the work has been documented as a research paper in IJSREM journal format.

## Problem Statement

Reporting civic problems is often slow and difficult. Many citizens, especially elderly people and those who are not comfortable typing or writing in English, are unable to use conventional complaint forms. As a result, issues go unreported, duplicate complaints overload municipal staff, and urgent problems are not prioritised.

OneTap Civic addresses this with simple voice-first reporting, automatic classification and prioritisation, and duplicate detection.

## Key Features

| Feature | Description |
|---------|-------------|
| Voice-first input | Citizens speak their complaint using the Web Speech API instead of typing |
| Bilingual support | Complaints can be submitted in Tamil or English |
| Smart classification | NLP-based categorisation of each complaint |
| Priority detection | Sentiment-driven urgency detection, so critical issues surface first |
| Duplicate detection | Haversine distance matching identifies repeated reports of the same issue |
| Map view | Complaints are plotted on an interactive map using Leaflet.js |
| Admin dashboard | Analytics charts (Chart.js) and PDF report export (jsPDF) |

## How It Works

1. A citizen opens the app and speaks or types a complaint in Tamil or English.
2. The complaint is classified into a category using NLP.
3. Sentiment analysis assigns a priority level to the complaint.
4. The location is compared with existing complaints using the Haversine formula to detect duplicates.
5. The complaint is stored and shown to administrators on the dashboard and map, where they can review analytics and export reports.

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js |
| Libraries | Leaflet.js (maps), Chart.js (charts), jsPDF (PDF export) |
| Browser APIs | Web Speech API (voice input) |

## Project Structure

```
OneTap-civic/
├── public/
│   ├── index.html      # Citizen-facing interface
│   ├── admin.html      # Admin dashboard
│   ├── app.js          # Citizen-side logic
│   ├── admin.js        # Admin-side logic
│   └── style.css
├── data/               # Local data files (excluded from the repository)
├── uploads/            # User-uploaded files (excluded from the repository)
├── server.js           # Express server
└── package.json
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v16 or later
- A modern browser (Chrome is recommended for voice input)

### Installation and run

```bash
# Clone the repository
git clone https://github.com/Dharshana-NEW/OneTap-civic.git
cd OneTap-civic

# Install dependencies
npm install

# Start the server
node server.js
```

Then open the local address shown in the terminal in your browser.

> **Note:** The `data/` and `uploads/` folders are excluded from this repository to protect user and admin information. Create them locally before the first run if they do not exist.

## Future Scope

This mini project is being extended into **NagarSeva 2.0**, my final-year project, which plans to add:

- AI-based root cause analysis of recurring complaints
- Before-and-after image verification to confirm resolution
- A conversational voice assistant for illiterate and low-literacy citizens
- Improved Tamil voice recognition

## Author

**Dharshana R**
B.E. Computer Science and Engineering, Avinashilingam Institute for Home Science and Higher Education, Coimbatore

[LinkedIn](https://linkedin.com/in/dharshanarajasekaran-47b5b02b1) | [GitHub](https://github.com/Dharshana-NEW)

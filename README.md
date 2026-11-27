# AU Alma.Net — Alumni Connect AI

<div align="center">

![Andhra University](https://img.shields.io/badge/Andhra%20University-Est.%201926-003B57?style=for-the-badge)
![Curated Directory](https://img.shields.io/badge/Curated%20Directory-208%20AU%20Alumni-FFB703?style=for-the-badge)
![React 18](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-5.2-000000?style=for-the-badge&logo=express&logoColor=white)
![SQLite WAL](https://img.shields.io/badge/Database-SQLite%20(Native%20WAL)-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
[![CI](https://github.com/ChandraS0116/AlumniConnect/actions/workflows/ci.yml/badge.svg)](https://github.com/ChandraS0116/AlumniConnect/actions)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**Centralized Andhra University Alumni Directory, Curated Knowledge Vault & AI Guidance**

*Explore a curated directory of 208 notable Andhra University alumni compiled from historical university archives and public records across 10 industries, discover curated learning syllabi, stream embedded educational masterclasses, and explore career pathways via AI recommendations.*

[Key Features](#-key-features) • [Architecture](#-architecture) • [Curated Alumni Directory](#-curated-alumni-directory-208-graduates) • [Interactive Learning & Outreach Hub](#-interactive-learning--outreach-hub) • [Getting Started](#-getting-started) • [API Reference](#-api-reference)

</div>

---

## 🌟 Overview

**AU Alma.Net (Alumni Connect AI)** bridges the gap between current students, distinguished alumni, and faculty of **Andhra University** (established 1926). 

Unlike generic social networks with dummy mock data, Alma.Net features a **curated biographical directory of 208 prominent Andhra University alumni** compiled from public university archives and historical records spanning Technology, Film & Media, Law & Judiciary, Core Engineering, Healthcare, Finance, and Fine Arts. It integrates a **Native SQLite (WAL mode)** database backend with a modern **React + Vite + Tailwind CSS** frontend, offering a **multi-channel alumni discovery and outreach console**, curated educational syllabi, a live community doubt board, and an **AI Career Guidance Copilot**.

---

## 🏗️ Architecture

```mermaid
flowchart TD
    subgraph Client ["Frontend Application (React 18 + Vite + Tailwind)"]
        Dashboard["Dashboard & Stats View"]
        Directory["Curated Alumni Directory\n(208 Public & Archival Profiles)"]
        MentorsHub["Learning Hub & Video Vault\n(Embedded YouTube Players)"]
        DoubtsBoard["Community Q&A & Doubt Board"]
        AICopilot["AI Matcher & Copilot Widget"]
        AdminPortal["Admin Operations Console"]
    end

    subgraph Server ["Backend API Server (Node.js + Express 5)"]
        Router["Express REST API Router (/api)"]
        
        subgraph Endpoints ["Modular Route Handlers"]
            AlumniAPI["/api/alumni\n(Directory, Connect & Search)"]
            VideosAPI["/api/videos\n(Lessons, Curated Syllabi & Views)"]
            DoubtsAPI["/api/doubts\n(Questions, Replies & Status)"]
            StudentsAPI["/api/students\n(Profiles & Portfolios)"]
            AIAPI["/api/ai\n(Semantic Matcher & Roadmaps)"]
            AdminAPI["/api/admin\n(Realtime DB Stats & Approvals)"]
        end

        DBAdapter["SQLite Native WAL Engine (node:sqlite)"]
    end

    subgraph Storage ["Persistent Storage (server/data/alumni.db)"]
        T1[("alumni\n(208 Curated Records)")]
        T2[("videos\n(254 Curated Lessons)")]
        T3[("doubts & doubt_replies")]
        T4[("students\n(Profiles & Skills)")]
        T5[("mentorship_requests\n(Connection Records)")]
    end

    subgraph External ["External Integrations & Channels"]
        YT["YouTube Embedded Player"]
        LI["Public LinkedIn Profiles"]
        Mail["Direct Email Dispatcher (mailto:)"]
    end

    Dashboard --> Router
    Directory --> Router
    MentorsHub --> Router
    DoubtsBoard --> Router
    AICopilot --> Router
    AdminPortal --> Router

    Router --> AlumniAPI
    Router --> VideosAPI
    Router --> DoubtsAPI
    Router --> StudentsAPI
    Router --> AIAPI
    Router --> AdminAPI

    AlumniAPI --> DBAdapter
    VideosAPI --> DBAdapter
    DoubtsAPI --> DBAdapter
    StudentsAPI --> DBAdapter
    AIAPI --> DBAdapter
    AdminAPI --> DBAdapter

    DBAdapter --> T1
    DBAdapter --> T2
    DBAdapter --> T3
    DBAdapter --> T4
    DBAdapter --> T5

    MentorsHub -.-> YT
    Directory -.-> LI
    Directory -.-> Mail
```

---

## ⚡ Key Features

- **208 Curated Andhra University Alumni**: Curated biographical directory compiled from Andhra University historical archives, AUCE records, and public Wikipedia luminaries across 10 distinct industries, providing students with realistic career references instead of generic mock data.
- **Multi-Channel Alumni Outreach Console**: Structured student networking workflow:
  1. *Outreach Request Logging*: Submits and tracks structured networking inquiries in the local SQLite database (`mentorship_requests`) with topic selection and customized notes.
  2. *Public Profile Routing*: 1-click navigation to public LinkedIn profiles or targeted Andhra University alumni search queries.
  3. *Pre-Filled Direct Email*: Pre-composed formal intro emails via native mail client integration.
  4. *Outreach Message Template*: 1-click clipboard copy of personalized professional cold outreach drafts.
- **My Connections Tracker**: Real-time filtering toggle on the directory allowing students to manage all active outreach and connection requests logged in the system.
- **Curated Video Vault & Syllabi Tracks**: Over 250 educational masterclasses categorized into 13 curated syllabi tracks with embedded in-app YouTube playback, bookmarking, and view tracking.
- **Multi-Decade & Industry Filtering**: Batch filtering supporting graduation eras from the **2020s** back to **1960s & Earlier** powered by native SQL queries and responsive client fallbacks.
- **AI Career Copilot & Matcher**: Semantic recommendation algorithm analyzing students' target skills and aspirations against alumni career paths and generating step-by-step preparation roadmaps.
- **Live Student Doubt Board**: Interactive community forum where students ask academic/industry questions and engage in peer and community discussions.
- **Admin Operations Center**: Live KPI metrics computed directly from SQLite, pending alumni approval workflow, and real-time database health monitors.
- **Native SQLite WAL Mode**: High-performance single-file transactional storage with Write-Ahead Logging (`WAL`), schema auto-migrations, and seed backups.

---

## 📊 Curated Alumni Directory (208 Graduates)

The platform hosts a curated directory of notable Andhra University alumni compiled from historical university archives and public records across 10 industry verticals:

| Industry | Count | Prominent Andhra University Alumni Included | Typical Roles & Impact |
| :--- | :---: | :--- | :--- |
| **Technology & AI / Research** | **97** | **N. S. Raghavan** (Infosys Co-Founder, AUCE '64), **Sandhya Devanathan** (VP & Head, Meta India), **S. Rao Kosaraju** (Kosaraju's Algorithm, Johns Hopkins), **Chennupati Jagadish** (President Australian Academy of Science), **B. V. R. Mohan Reddy** (Founder & Executive Chairman Cyient), **C. R. Rao** (US National Medal of Science) | VP / Head, Founders, Research Chairs, Tech Leads |
| **Film, Media & Literature** | **40** | **Trivikram Srinivas** (Director & Screenwriter, M.Sc Nuclear Physics AU), **Chiranjeevi** (B.Com AU), **Sobhan Babu** (AU Law), **Tanikella Bharani** (Dramatist & Actor), **Sirivennela Seetharama Sastry** (Padma Shri Lyricist), **P. Susheela** (Guinness World Record Playback Singer) | Film Directors, Screenwriters, Actors, Playwrights |
| **Law, Judiciary & Governance** | **28** | **Justice Jasti Chelameswar** (Supreme Court of India), **Justice G. Rohini** (Chief Justice Delhi High Court), **G. M. C. Balayogi** (Speaker of Lok Sabha), **Duvvuri Subbarao** (22nd Governor of RBI), **M. Venkaiah Naidu** (13th Vice President of India) | Supreme Court Judges, Lok Sabha Speakers, Governors |
| **Healthcare & Pharmaceuticals**| **12** | **Yellapragada Subbarow** (Discoverer of Methotrexate & ATP, AU Medical), **Dr. Kakarla Subba Rao** (NIMS Director, Padma Shri), **Dr. K. I. Varaprasad Reddy** (Founder Shantha Biotechnics) | Medical Pioneers, Biotech Founders, Directors |
| **Core Engineering & Infra** | **10** | **Grandhi Mallikarjuna Rao** (Founder & Chairman GMR Group, AUCE '72), **Prof. Satya N. Atluri** (Aerospace Pioneer, Padma Bhushan), **Prof. E. C. Subbarao** (First Head of Materials IIT Kanpur, AUCE '49) | Infrastructure Chairmen, Aerospace Scientists |
| **Finance & Business Strategy** | **7** | **Prof. Krishna Palepu** (Senior Advisor to Harvard President, Harvard Business School), **Dr. Y. V. Reddy** (Former Governor of RBI) | Harvard Business Professors, Central Bankers |
| **Arts, Culture & Music** | **7** | **S. P. Balasubrahmanyam** (Guinness Record Singer, Padma Vibhushan), **Dwaram Bhavanarayana Rao** (Violin Virtuoso), **Pingali Venkayya** (Designer of Indian National Flag) | Cultural Icons, Musicians, National Pioneers |
| **Sports & Athletics** | **6** | **Kona Srikar Bharat** (Indian Test Team Wicketkeeper), **M. V. Narasimha Rao** (Indian Test Cricketer), **Karnam Malleswari** (Olympic Medalist) | International Cricketers, Olympic Medalists |
| **Startup & Entrepreneurship** | **1** | Multi-industry technology venture founders | Early-stage Founders, CTOs |

---

## 🎯 Interactive Learning & Outreach Hub

Alma.Net delivers structured learning beyond static resumes through curated syllabi tracks and multi-channel outreach options:

```mermaid
sequenceDiagram
    autonumber
    actor Student as AU Student
    participant UI as Alma.Net UI
    participant API as Express API Server
    participant DB as SQLite WAL DB
    actor Alumnus as AU Alumnus (External)

    Student->>UI: Browse Alumni Directory (Filter by Domain / Era)
    UI->>API: GET /api/alumni?industry=Technology&batch=2010s
    API->>DB: SELECT * FROM alumni WHERE industry = ? AND batch >= 2010
    DB-->>API: 208 Curated Alumni Records
    API-->>UI: Return Filtered Alumni Profiles

    Student->>UI: Click "Connect" on Alumnus Profile
    UI->>UI: Open Multi-Channel Outreach Console
    Student->>UI: Submit Outreach Note & Topic
    UI->>API: POST /api/alumni/:id/connect
    API->>DB: INSERT INTO mentorship_requests
    DB-->>API: Request Recorded (ID, Timestamp)
    API-->>UI: 200 OK (Saved in DB & LocalStorage)
    UI-->>Student: Button switches to "Connected (Pending Response)"

    opt Alternative Channels
        Student->>UI: 1-Click LinkedIn Search
        Student->>UI: Pre-filled Email Dispatch (mailto:)
        Student->>UI: Copy Outreach Pitch to Clipboard
    end
```

---

## 🚀 Getting Started

### Prerequisites
- **Node.js**: v20.0.0 or higher
- **npm**: v10.0.0 or higher

### 1. Clone & Install
```bash
# Clone the repository
git clone https://github.com/ChandraS0116/AlumniConnect.git
cd AlumniConnect

# Install dependencies
npm install --legacy-peer-deps
```

### 2. Run Fullstack Development Server
```bash
npm run dev
```
- **Frontend Client**: Automatically launches in your default external browser at `http://localhost:8080`
- **Backend API**: Running on `http://127.0.0.1:5000`
- **Health Check**: `http://127.0.0.1:5000/api/health`
- **Interactive Shortcut**: Press `o` + `Enter` in the terminal at any time to re-open the browser tab.

### 3. Run Automated Tests
```bash
# Run unit test suite (12 tests across alumni, youtube, and API logic)
npm test

# Run code linter
npm run lint

# Build production bundle
npm run build
```

---

## 🔌 API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Backend status, SQLite WAL database integrity, and timestamp |
| `GET` | `/api/alumni` | Search alumni directory (`?q=`, `?industry=`, `?batch=`) |
| `GET` | `/api/alumni/:id` | Fetch specific alumnus profile, skills, and career achievements |
| `POST` | `/api/alumni/:id/connect` | Submit connection / outreach request to SQLite |
| `GET` | `/api/videos` | Fetch curated video masterclasses (`?topic=`, `?q=`) |
| `POST` | `/api/videos` | Submit new video recommendation with YouTube URL and take |
| `POST` | `/api/videos/:id/view` | Increment video view count in SQLite database |
| `GET` | `/api/doubts` | Retrieve all community doubts, topics, and reply threads |
| `POST` | `/api/doubts` | Post a new academic or career question to community forum |
| `POST` | `/api/doubts/:id/reply` | Submit a peer or community answer to an existing question |
| `POST` | `/api/ai/match` | Semantic AI career matcher based on target skills & goal |
| `POST` | `/api/ai/career-guidance` | Synthesize customized career prep roadmap |
| `GET` | `/api/admin/stats` | Real-time counts (alumni, students, videos, doubts, requests) |
| `GET` | `/api/admin/pending` | Fetch queued alumni profiles awaiting administrator approval |
| `POST` | `/api/admin/approve/:id`| Approve pending alumnus profile to directory |

---

## 🛠️ Technology Stack

- **Frontend**: React 18, TypeScript 5.8, Vite 8, Tailwind CSS, Radix UI Primitives, Lucide Icons
- **Backend**: Node.js, Express.js 5, Native SQLite (`node:sqlite`) in WAL Mode
- **Testing**: Vitest 3, React Testing Library
- **Typography**: Fraunces (Editorial Display Serif) + Inter (Modern Sans-Serif)

---

## 📄 License & Author

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

**Sri Chandra Pappu**  
*Creator & Lead Developer — AU Alma.Net Platform*  
[LinkedIn Profile](https://www.linkedin.com/in/chandrapappu1609)
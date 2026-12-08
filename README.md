# Public Document Verification System (PDVS)

**A Web-Based Platform for Document Submission, Verification Workflow, and Application Tracking**

## 📌 Project Overview

The **Public Document Verification System (PDVS)** is a web-based academic project designed to demonstrate a digital approach to managing document verification applications.

Traditional document verification processes may involve paperwork, repeated visits, and difficulty tracking application progress. This project provides a centralized web interface where users can submit verification applications, view their application details, and track their status. Officers can access submitted applications, review their details, and update verification statuses.

The system demonstrates how a digital workflow can make the document verification process more organized, accessible, and transparent.

## 🎯 Project Objectives

- Develop a user-friendly web-based document verification platform.
- Simplify the process of submitting document verification applications.
- Generate unique application IDs for application tracking.
- Allow users to view submitted applications and monitor their progress.
- Provide an officer interface to review applications and update their statuses.
- Demonstrate the integration of a C-based web server with frontend technologies.

## ✨ Key Features

### 1. User Module

- User login and registration interface.
- Submit new document verification applications.
- Select multiple documents using the file selector.
- Generate unique application IDs.
- View submitted applications.
- Track application status and progress.
- Search and filter applications.
- View individual application details.

### 2. Officer Module

- Officer review dashboard.
- View submitted applications.
- Review application details.
- Update application verification statuses:
  - Pending
  - Under Review
  - Verified
  - Rejected
- Add remarks for rejected applications.
- Monitor application review progress.

### 3. User Interface

- Modern and responsive dashboard.
- Application details view.
- Application status timeline.
- Dark mode support.
- Organized navigation and user-friendly interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| C | Backend web server |
| Mongoose Library | HTTP server and static file handling |
| HTML5 | Structure of web pages |
| CSS3 | Styling and responsive design |
| JavaScript | Frontend functionality and application workflow |
| Browser LocalStorage | Demo application data storage |

## 📂 Project Structure

```text
public-document-verification-system/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── app.js
│
├── backend/
│   ├── server.c
│   ├── mongoose.c
│   └── mongoose.h
│
├── screenshots/
│   ├── login.png
│   ├── dashboard.png
│   ├── new-application.png
│   ├── applications.png
│   └── officer-review.png
│   
├── docs/
│   └── project-report.pdf
│
├── ppt/
│   └── project-presentation.pptx
│
├── README.md
├── .gitignore
└── LICENSE
```

## 🔄 Application Workflow

1. The user opens the Public Document Verification System.
2. The user accesses the login or registration interface.
3. The user submits a document verification application.
4. The system generates a unique application ID.
5. The user can view submitted applications and track their status.
6. The officer accesses the review dashboard.
7. The officer reviews application details and updates the status.
8. The user can view the updated application progress.

## ⚙️ Installation and Setup

### Prerequisites

- Windows operating system
- Visual Studio Code
- GCC compiler
- MSYS2 UCRT64 environment

### Step 1: Clone the Repository

Replace `YOUR-USERNAME` with your GitHub username.

```bash
git clone https://github.com/YOUR-USERNAME/public-document-verification-system.git
```

### Step 2: Open the Project Directory

```bash
cd public-document-verification-system
```

### Step 3: Compile the C Backend

Run the following command from the project root directory:

```bash
gcc backend/server.c backend/mongoose.c -Ibackend -o server.exe -lws2_32
```

### Step 4: Run the Server

```bash
./server.exe
```

### Step 5: Open the Application

Open your browser and visit:

```text
http://localhost:8000
```

**Note:** The server must be configured to serve static files from the `frontend/` directory. The compile command assumes the source files are stored in the folder structure shown above. If your server currently serves files from the project root, its static-file directory must be updated before using this structure.

## 📸 Application Screenshots

The `screenshots/` folder contains visual demonstrations of the application's main modules.

| Screenshot | Description |
|---|---|
| `login.png` | User login interface |
| `registration.png` | User registration interface |
| `user-dashboard.png` | User dashboard |
| `new-application.png` | New document verification application form |
| `application-list.png` | List of submitted applications |
| `application-details.png` | Individual application information |
| `status-timeline.png` | Application status tracking |
| `officer-dashboard.png` | Officer dashboard |
| `officer-review.png` | Application review and status update interface |

## 📚 Project Documentation

The repository also includes supporting project documentation and presentation materials.

- **Project Report:** `docs/project-report.pdf` – Detailed documentation of the project, including its objectives, design, implementation, and results.
- **Project Presentation:** `ppt/project-presentation.pptx` – Presentation covering the project overview, objectives, technologies, features, workflow, and conclusion.

## 📖 Learning Outcomes

This project helped explore and demonstrate:

- C programming and web server development.
- Integration of frontend technologies with a C backend.
- Use of the Mongoose networking library.
- Responsive web interface development.
- JavaScript-based application workflow management.
- Browser LocalStorage for demonstration data.
- Software project organization and modular development.
- Implementation of user and officer workflows.

## ⚠️ Current Implementation and Limitations

This project is an academic prototype that demonstrates a document verification workflow.

- Application data is stored in browser LocalStorage for demonstration purposes.
- Login and officer access are demonstration features and are not production-grade authentication.
- Users can select files through the file selector, but actual file uploading and server-side document storage are not implemented.
- The application does not connect to government databases or perform official document verification.

A production-ready implementation would require secure authentication, database integration, document storage, access control, and authorized verification services.

## 🚀 Future Enhancements

- Integrate a database for persistent application storage.
- Implement secure authentication and role-based access control.
- Enable actual document uploads and secure storage.
- Add email and SMS notifications for application updates.
- Implement audit logs for officer actions.
- Integrate authorized document verification services.
- Deploy the application to a secure hosting environment.

## 👩‍💻 Author

**Navya Sanikommu**

**Project:** Public Document Verification System (PDVS)

Developed as an academic project to demonstrate a digital document verification workflow.

---

⭐ If you find this project interesting, feel free to explore the repository and its implementation.

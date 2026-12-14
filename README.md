# Job Tracker

A full-stack job application management platform built to help users organize their job search, manage application progress, and keep track of employment opportunities in one place.

**[Live Application](https://elijahswilliams.github.io/jobTracker/)**

## Overview

Job Tracker is a web application designed to simplify the job search process. Users can manage job applications, organize opportunities by application status, and maintain their application data through a dedicated backend.

The application uses a React and TypeScript frontend connected to a Node.js and Express backend, with MongoDB Atlas providing persistent data storage.

## Features

- **Application Management:** Create and manage job application records.
- **Application Status Tracking:** Organize opportunities by stages such as Applied, Saved, and Interviewing.
- **User Authentication:** Secure account access and user-specific application management.
- **Persistent Data Storage:** Store application information in MongoDB Atlas.
- **Dashboard Interface:** View and organize job opportunities through a centralized dashboard.
- **Responsive Design:** Access the application across different screen sizes.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript |
| Build Tool | Vite |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| Deployment | GitHub Pages, Render |
| Version Control | Git, GitHub |

## Architecture

Job Tracker follows a client-server architecture.

1. **Frontend:** React and TypeScript handle the user interface, application state, and interactions.
2. **Backend:** Express.js provides the API layer for application functionality and data operations.
3. **Database:** MongoDB Atlas stores application and user data.
4. **Authentication:** The backend handles authentication and access to protected functionality.

The frontend communicates with the backend through HTTP requests, allowing application data to persist independently of the client.

## Project Structure

```text
jobTracker/
├── backend/
│   └── Backend application
├── public/
│   └── Static assets
├── src/
│   └── Frontend application
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm
- MongoDB Atlas account (for local backend configuration)

### Installation

Clone the repository:

```bash
git clone https://github.com/ElijahSWilliams/jobTracker.git
```

Navigate into the project:

```bash
cd jobTracker
```

Install frontend dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

**Backend configuration:** The backend is maintained in the `backend/` directory and requires its own dependency installation and environment configuration. See the backend configuration for the required environment variables and startup instructions.

## Deployment

The frontend is deployed using GitHub Pages, while the backend is hosted separately on Render.

The backend may take additional time to respond to its first request after a period of inactivity due to the hosting service's sleep behavior.

## Future Improvements

- Application analytics and reporting.
- Advanced search, sorting, and filtering.
- Interview scheduling and tracking.
- Expanded application management tools.
- Automated frontend and backend testing.

## About

Job Tracker is an independently developed full-stack software engineering project created by Elijah Williams.

The project demonstrates practical experience with React, TypeScript, REST API development, backend integration, authentication, and database-driven application development.

**Author:** [Elijah Williams](https://github.com/ElijahSWilliams)

**Repository:** [GitHub](https://github.com/ElijahSWilliams/jobTracker)

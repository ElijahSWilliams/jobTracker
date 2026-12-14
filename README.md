# 💼 Job Tracker App

A full-stack job application management platform built to help users organize their job search, manage application progress, and keep track of employment opportunities in one place.

Live Application: https://elijahswilliams.github.io/jobTracker/

Overview

Job Tracker is a web application designed to simplify the job search process. Users can manage job applications, organize opportunities by application status, and maintain their application data through a dedicated backend.
It uses a React and TypeScript frontend connected to a Node.js and Express backend, with MongoDB Atlas providing persistent data storage.

## 🚀 Features

• Application Management: Create and manage job application records.
• Application Status Tracking: Organize opportunities by stages such as Applied, Saved, and Interviewing.
• User Authentication: Secure account access and user-specific application management.
• Persistent Data Storage: Store application information in MongoDB Atlas.
• Dashboard Interface: View and organize job opportunities through a centralized dashboard.
• Responsive Design: Access the application across different screen sizes.



## 🛠️ Tech Stack

- React
- TypeScript
- Vite
- CSS (custom styling)


Architecture

Job Tracker follows a client-server architecture.

1. Frontend: React and TypeScript handle the user interface, application state, and interactions.
2. Backend: Express.js provides the API layer for application functionality and data operations.
3. Database: MongoDB Atlas stores application and user data.
4. Authentication: The backend handles authentication and access to protected functionality.

The frontend communicates with the backend through HTTP requests, allowing application data to persist independently of the client.


##Project Structure

jobTracker/
├── backend/
│   └── Backend application
├── public/
│   └── Static assets
├── src/
│   └── Frontend application
├── package.json
└── README.md

## 🧠 Future Improvements

- Add ability to create job entries ✅
- Store data in localStorage or backend ✅
- Drag and drop job statuses
- Authentication system ✅
- Filter and search jobs
- Analytics  
- Edit Profile


## 🧑‍💻 Author

Built by Elijah as part of a software engineering learning path and portfolio development.

---

## 💡 Note 

* Jobtracker Backend is hosted on Render and is inactive until a request is made. Please allow time for the server to spin up when making your first request. 🤓

This project is actively being developed and will continue to evolve as new features are added.

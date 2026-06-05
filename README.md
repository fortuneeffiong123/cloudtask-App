# cloudtask-App
CloudTask is a cloud-native task management system built with Node.js (Express) and MySQL (Aiven), featuring secure file uploads using AWS S3.  The system allows users to create, manage, and track tasks while also attaching files such as images or documents. Each attachment is stored in cloud storage and returned as a secure public URL.

======================
🚀 CloudTask
=====================
A cloud-native task management API built with Node.js, Express, MySQL (Aiven), and AWS S3 for file storage.
It supports full CRUD operations, task assignment, and secure file uploads with cloud-based storage.

===========================
📌 Features
==============================
Create, update, delete, and fetch tasks (CRUD)
Bulk task creation support
Assign tasks to users (assignee)
Upload file attachments (images, PDFs, etc.)
Cloud storage integration using AWS S3
Retrieve secure file URLs
Health check endpoint for monitoring
RESTful API design

============================
🏗️ Tech Stack
===========================
Backend: Node.js, Express.js
Database: MySQL (Aiven Cloud)
File Storage: AWS S3
Middleware: Helmet, CORS, Morgan
Testing: VS Code REST Client / Postman

==============
📂 Project Structure
==================
cloudtask/
│
├── server.js
├── package.json
├── package-lock.json
├── .env
├── test.http
├── uploads/ (temporary local storage)
└── README.md

======================
⚙️ Environment Variables
=======================
Create a .env file:

DB_HOST=your_aiven_host
DB_USER=your_aiven_user
DB_PASSWORD=your_password
DB_NAME=defaultdb
DB_PORT=17740

AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_BUCKET_NAME=your_bucket_name
AWS_REGION=us-east-1

=============================
🚀 Installation & Setup
=============================
1. Clone repository
git clone https://github.com/fortuneeffiong123/cloudtask.git
cd cloudtask
2. Install dependencies
npm install
3. Run server
node server.js

Server runs at:

http://localhost:3000
=========================
📡 API Endpoints
=======================
===🟢 Health Check
GET /api/health
📌 Tasks
====Method	Endpoint	Description
GET	/api/tasks	Get all tasks
POST	/api/tasks	Create a task
GET	/api/tasks/:id	Get single task
PUT	/api/tasks/:id	Update task
DELETE	/api/tasks/:id	Delete task
====📎 Attachments (AWS S3)
Method	Endpoint	Description
POST	/api/tasks/:id/attachments	Upload file
GET	/api/tasks/:id/attachments	Get file links

===📤 File Upload Example
POST http://localhost:3000/api/tasks/1/attachments
Content-Type: multipart/form-data

file=@C:\Users\YourName\Desktop\test.jpg

=================================
☁️ Cloud Architecture
================================
Client (VS Code / Postman)
        ↓
Node.js Express API
        ↓
Aiven MySQL Database
        ↓
AWS S3 (File Storage)
        ↓
Public File URL Returned
🎯 Example Response
{
  "message": "File uploaded successfully",
  "url": "https://bucket-name.s3.amazonaws.com/file.jpg"
}
📈 Skills Demonstrated
REST API Development
Cloud Database Integration (Aiven MySQL)
AWS S3 File Storage
Backend Architecture Design
Environment Configuration
Git & GitHub Version Control
🚀 Future Improvements
JWT Authentication
User login system
Frontend dashboard (React)
Task deadlines & reminders
Role-based access control
👨‍💻 Author

Fortune Effiong
GitHub: https://github.com/fortuneeffiong123

⭐ If you like this project

Give it a ⭐ on GitHub to support development!

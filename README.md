# 📚 Intelligent Tax Content Platform

[![Java](https://img.shields.io/badge/Java-17-blue.svg)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.0-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18.2.0-blue.svg)](https://reactjs.org/)
[![H2 Database](https://img.shields.io/badge/H2-Database-orange.svg)](https://www.h2database.com/)
[![REST API](https://img.shields.io/badge/REST-API-red.svg)](https://restfulapi.net/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> A production-ready full-stack application for managing tax-related content with intelligent features like tax calculation, search, and interactive comments.

## 🌟 Live Demo

> **Backend API:** http://localhost:8080  
> **Frontend UI:** http://localhost:3000  
> **H2 Console:** http://localhost:8080/h2-console

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Quick Start](#-quick-start)
- [API Documentation](#-api-documentation)
- [Database Schema](#-database-schema)
- [Testing](#-testing)
- [Screenshots](#-screenshots)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

### 🎯 Core Features
- ✅ **Complete Blog Management** - Create, Read, Update, Delete blog posts
- ✅ **Interactive Comments** - Engage users with real-time commenting system
- ✅ **Intelligent Tax Calculator** - Calculate income tax with Indian tax slabs
- ✅ **Full-Text Search** - Find any blog by title or content
- ✅ **Statistics Dashboard** - Track blog performance and engagement
- ✅ **Responsive Design** - Works perfectly on desktop, tablet, and mobile

### 🔧 Technical Features
- ✅ RESTful APIs with proper HTTP methods
- ✅ One-to-Many database relationships (Blog → Comments)
- ✅ JPA/Hibernate ORM for database operations
- ✅ CORS configured for seamless frontend integration
- ✅ Material-UI components for professional design
- ✅ Real-time comment updates without page refresh

## 🛠️ Tech Stack

| Category | Technology | Version |
|----------|------------|---------|
| **Backend Framework** | Spring Boot | 2.7.0 |
| **Programming Language** | Java | 17 |
| **Frontend Framework** | React | 18.2.0 |
| **Database** | H2 (in-memory) | Latest |
| **ORM** | Hibernate/JPA | 5.6+ |
| **UI Library** | Material-UI | Latest |
| **HTTP Client** | Axios | Latest |
| **Build Tool (Backend)** | Maven | 3.6+ |
| **Build Tool (Frontend)** | npm | 8+ |

## 🏗️ Architecture
┌─────────────────────────────────────────────────────────────┐
│ Client Browser │
│ http://localhost:3000 │
└─────────────────────────┬───────────────────────────────────┘
│
▼
┌─────────────────────────────────────────────────────────────┐
│ React Frontend (Port 3000) │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ │
│ │ Dashboard│ │ Blogs │ │ Comments │ │ Search │ │
│ └──────────┘ └──────────┘ └──────────┘ └──────────┘ │
└─────────────────────────┬───────────────────────────────────┘
│ HTTP/REST API
▼
┌─────────────────────────────────────────────────────────────┐
│ Spring Boot Backend (Port 8080) │
│ ┌──────────────────────────────────────────────────────┐ │
│ │ REST Controllers │ │
│ │ /api/blogs /api/comments /api/tax /api/search │ │
│ └──────────────────────────────────────────────────────┘ │
│ ┌──────────────────────────────────────────────────────┐ │
│ │ Services Layer │ │
│ │ BlogService CommentService TaxCalculatorService │ │
│ └──────────────────────────────────────────────────────┘ │
│ ┌──────────────────────────────────────────────────────┐ │
│ │ Repository Layer │ │
│ │ BlogRepository CommentRepository │ │
│ └──────────────────────────────────────────────────────┘ │
└─────────────────────────┬───────────────────────────────────┘
│ JPA/Hibernate
▼
┌─────────────────────────────────────────────────────────────┐
│ H2 Database │
│ ┌─────────────┐ ┌─────────────┐ │
│ │ blogs │ │ comments │ │
│ │ ┌───────┐ │ │ ┌───────┐ │ │
│ │ │ id(PK)│◄─┼────┼──│blog_id│ │ │
│ │ └───────┘ │ │ └───────┘ │ │
│ └─────────────┘ └─────────────┘ │
└─────────────────────────────────────────────────────────────┘

text

## 🚀 Quick Start

### Prerequisites

Before you begin, ensure you have installed:
- **Java 11 or higher** - [Download](https://www.oracle.com/java/technologies/downloads/)
- **Node.js 14+ and npm** - [Download](https://nodejs.org/)
- **Maven 3.6+** - [Download](https://maven.apache.org/download.cgi)
- **Git** - [Download](https://git-scm.com/)

### Installation

#### 1. Clone the Repository
```bash
git clone https://github.com/YOUR_USERNAME/tax-blog-platform.git
cd tax-blog-platform
2. Set Up Backend (Spring Boot)
bash
cd tax-blog-platform
mvn clean install
mvn spring-boot:run
The backend will start at http://localhost:8080

3. Set Up Frontend (React)
Open a new terminal:

bash
cd tax-blog-frontend
npm install
npm start
The frontend will start at http://localhost:3000

4. Access the Application
Service	URL	Credentials
Frontend UI	http://localhost:3000	No login required
Backend API	http://localhost:8080	No login required
H2 Database	http://localhost:8080/h2-console	JDBC URL: jdbc:h2:mem:taxblogdb
Username: sa
Password: (empty)
📡 API Documentation
Blog Endpoints
Method	Endpoint	Description	Request Body	Response
GET	/api/blogs	Get all blogs	-	Array of blog objects
GET	/api/blogs/{id}	Get blog by ID	-	Single blog object
POST	/api/blogs	Create new blog	Blog object	Created blog
PUT	/api/blogs/{id}/publish	Publish blog	-	Published blog
DELETE	/api/blogs/{id}	Delete blog	-	Success message
GET	/api/search?q={keyword}	Search blogs	-	Array of matching blogs
Comment Endpoints
Method	Endpoint	Description	Request Body	Response
POST	/api/comments/blog/{id}	Add comment	Comment object	Created comment
GET	/api/comments/blog/{id}	Get blog comments	-	Array of comments
GET	/api/comments/blog/{id}/count	Get comment count	-	Count object
Tax Calculator Endpoints
Method	Endpoint	Description	Response
GET	/api/tax/calculator?income={amount}	Calculate tax	Tax breakdown
GET	/api/tax/sections	Get all tax sections	Array of sections
GET	/api/tax/section/{section}	Get specific section	Section details
Statistics Endpoints
Method	Endpoint	Description	Response
GET	/api/stats/dashboard	Get dashboard stats	Statistics object
Example API Calls
Create a Blog
bash
curl -X POST http://localhost:8080/api/blogs \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Understanding Section 80C",
    "content": "Section 80C allows deduction up to ₹1,50,000...",
    "author": "Tax Expert"
  }'
Add a Comment
bash
curl -X POST http://localhost:8080/api/comments/blog/1 \
  -H "Content-Type: application/json" \
  -d '{
    "content": "Very helpful article!",
    "author": "John Doe",
    "authorEmail": "john@example.com"
  }'
Calculate Tax
bash
curl "http://localhost:8080/api/tax/calculator?income=1500000"
Search Blogs
bash
curl "http://localhost:8080/api/search?q=tax"
💾 Database Schema
Blogs Table
sql
CREATE TABLE blogs (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    content TEXT,
    author VARCHAR(100),
    view_count BIGINT DEFAULT 0,
    status VARCHAR(20) DEFAULT 'DRAFT',
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    category_id BIGINT
);
Comments Table
sql
CREATE TABLE comments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    content TEXT NOT NULL,
    author VARCHAR(100) NOT NULL,
    author_email VARCHAR(255),
    blog_id BIGINT NOT NULL,
    created_at TIMESTAMP,
    is_approved BOOLEAN DEFAULT TRUE,
    FOREIGN KEY (blog_id) REFERENCES blogs(id) ON DELETE CASCADE
);
🧪 Testing
Test Backend APIs
bash
# Health Check
curl http://localhost:8080/health

# Get all blogs
curl http://localhost:8080/api/blogs

# Create blog
curl -X POST http://localhost:8080/api/blogs \
  -H "Content-Type: application/json" \
  -d '{"title":"Test","content":"Test content","author":"Tester"}'

# Add comment
curl -X POST http://localhost:8080/api/comments/blog/1 \
  -H "Content-Type: application/json" \
  -d '{"content":"Test comment","author":"Tester"}'

# Calculate tax
curl "http://localhost:8080/api/tax/calculator?income=1000000"
Test Frontend Manually
Open http://localhost:3000

Create a new blog post

Add comments to any blog

Use the tax calculator

Search for content

📸 Screenshots
Dashboard View
text
┌─────────────────────────────────────────────────────────────┐
│                    📚 Tax Blog Platform                       │
│           Intelligent Tax Content Management System          │
├───────────────────┬───────────────────┬─────────────────────┤
│  ✍️ Create Blog   │  💰 Tax Calculator│  📖 Blog Posts      │
│                   │                   │                     │
│  Title: ______    │  Income: ______   │  • Understanding    │
│  Author: ______   │  [Calculate]      │    Section 80C      │
│  Content: ______  │                   │    By Tax Expert    │
│  [Create Blog]    │  Result:          │    View Comments    │
│                   │  - Basic: ₹X      │                     │
│                   │  - Total: ₹X      │  • GST Updates      │
│                   │                   │    By GST Expert    │
│                   │                   │    View Comments    │
└───────────────────┴───────────────────┴─────────────────────┘
Comments Section
text
┌─────────────────────────────────────────────────────────────┐
│  💬 Comments (3)                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Rahul Sharma • 2024-01-15                            │  │
│  │ "Very helpful! The Section 80C explanation is clear" │  │
│  └───────────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ Priya Patel • 2024-01-14                             │  │
│  │ "Can you explain Section 80CCD(1B) for NPS?"        │  │
│  └───────────────────────────────────────────────────────┘  │
│                                                             │
│  📝 Add a Comment                                           │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Name: ______________  Email: ______________        │   │
│  │ Comment: ________________________________          │   │
│  │ ________________________________                    │   │
│  │                    [Post Comment]                   │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
🚀 Future Enhancements
User Authentication - JWT-based authentication with roles (Admin/User)

Email Notifications - Send emails for new comments and blog posts

Nested Comments - Reply to specific comments

Like/Dislike System - Vote on helpful comments

Rich Text Editor - Markdown support for blog posts

Export to PDF - Download tax reports and blog posts

Docker Containerization - Easy deployment with Docker

Cloud Deployment - Deploy to AWS, Heroku, or Railway

CI/CD Pipeline - Automated testing and deployment

Analytics Dashboard - Advanced metrics and charts

Mobile App - React Native version

Multi-language Support - Internationalization (i18n)

🤝 Contributing
Contributions are welcome! Here's how you can help:

Fork the repository

Create a feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

Open a Pull Request

Development Guidelines
Follow Java and React best practices

Write meaningful commit messages

Update documentation as needed

Add comments for complex logic

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

👨‍💻 Author
Your Name

GitHub: @yourusername

LinkedIn: Your LinkedIn

Portfolio: yourportfolio.com

🙏 Acknowledgments
Spring Boot Team - For the amazing backend framework

React Team - For the excellent frontend library

Material-UI - For the beautiful components

All Contributors - Who help improve this project

📧 Contact & Support
Report issues: GitHub Issues

Email: your.email@example.com

Twitter: @yourhandle

⭐ Show Your Support
If this project helped you, please give it a ⭐ on GitHub!

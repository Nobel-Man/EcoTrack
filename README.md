## <img width="1278" height="1230" alt="Glossy Green Recycling Leaf Emblem" src="https://github.com/user-attachments/assets/d4320f1f-161d-40bb-b520-8e8d64d30f6b" /> EcoTrack – Smart Waste Management & Recycling Platform

local host link- http://127.0.0.1/EcoTrack/index.php

### Manage Waste Smartly. Recycle Responsibly. Build a Greener Future.

A full-stack, responsive, dynamic web application developed for a university Web Engineering course project. EcoTrack is a web-based smart waste management and recycling platform that connects citizens, waste collectors, and administrators. It streamlines waste collection requests, pickup scheduling, collector assignment, reward calculation, notifications, and analytics to promote recycling and a cleaner, sustainable environment. Built using PHP, MySQL, HTML5, CSS3, JavaScript, and Bootstrap 5, EcoTrack provides waste collection requests, collector assignments, pickup scheduling, recycling reward points, and analytical reporting.

---

# 1. Project Introduction

Waste management is an essential part of maintaining a clean, healthy, and sustainable environment. However, traditional waste collection systems often suffer from inefficient scheduling, poor communication, a lack of tracking, and limited recycling awareness.

EcoTrack provides a centralized digital solution where users can submit waste collection requests, select waste categories, track collection progress, and earn recycling reward points.

Administrators can manage users, waste categories, collectors, collection requests, and pickup schedules, while collectors can view their assigned collections and update collection statuses.

The platform aims to improve waste collection efficiency, encourage recycling participation, and promote environmentally responsible behavior through technology.

# 2. Problem Statement

Traditional waste management systems frequently face several challenges:

- Inefficient waste collection scheduling.
- Lack of communication between users and collectors.
- Difficulty tracking collection requests.
- Poor management of recyclable waste categories.
- Limited transparency in collection activities.
- Lack of incentives for recycling participation.
- Difficulty generating waste management reports.
- Absence of centralized waste collection records.

EcoTrack addresses these challenges through a structured, database-driven waste management platform.

# 3. Project Objectives

The primary objectives of EcoTrack are:

- Develop a centralized digital waste management platform.
- Implement secure user registration and authentication.
- Provide complete database-backed CRUD operations.
- Allow users to submit and manage waste collection requests.
- Organize waste through categorized collection management.
- Implement collector assignment and pickup scheduling.
- Provide real-time collection status tracking.
- Introduce a recycling reward points system.
- Maintain reward transaction history.
- Allow users to submit feedback and ratings.
- Generate monthly waste collection analytics.
- Provide role-based dashboards for administrators, users, and collectors.
- Deliver a professional, responsive, and user-friendly interface.

# 4. Technologies Used

| Layer | Technology |
|---|---|
| Frontend Structure | HTML5 |
| Styling | CSS3, Bootstrap 5 |
| Programming Language | JavaScript ES6+ |
| Icons | Bootstrap Icons |
| Asynchronous Communication | Fetch API / AJAX |
| Charts & Analytics | Chart.js |
| Backend Language | PHP 8+ |
| Backend Architecture | Object-Oriented PHP, Modular MVC-Inspired Architecture |
| Database | MySQL 8+ |
| Database Engine | InnoDB |
| Database Connectivity | PHP PDO |
| Authentication | PHP Sessions |
| Database Management | phpMyAdmin |
| Local Development Server | XAMPP / Apache |
| Code Editor | Visual Studio Code |
| Version Control | Git and GitHub |

# 5. Key Features

## 5.1 Landing Page (/)

- Professional homepage with environmental branding.
- Hero section introducing EcoTrack.
- Overview of platform features.
- Waste management workflow.
- Recycling awareness section.
- Statistics and environmental impact highlights.
- Navigation menu and footer.
- Login and registration links.

## 5.2 Authentication & User Management

- User registration.
- Secure login and logout.
- Password hashing and verification.
- Session-based authentication.
- Role-based access control.
- User profile management.
- Protected dashboard routes.
- Account management.

Supported roles:

- Admin
- User
- Collector

## 5.3 User Dashboard (/user/dashboard)

- Personalized welcome message.
- Total collection requests.
- Pending requests.
- Completed collections.
- Upcoming pickup schedules.
- Total recycling reward points.
- Recent collection activities.
- Collection status overview.

## 5.4 Waste Collection Management (/user/requests)

- Submit new waste collection requests.
- Select waste categories.
- Enter waste quantity.
- Add collection descriptions.
- Upload waste images.
- View collection request history.
- Track request status.
- View assigned collector information.
- Cancel eligible requests.

## 5.5 Waste Category Management (/admin/categories)

- Add new waste categories.
- Update existing categories.
- Delete unused categories.
- View available waste categories.
- Organize recyclable and non-recyclable waste.

Example categories:

- Plastic Waste
- Paper Waste
- Glass Waste
- Metal Waste
- Organic Waste
- Electronic Waste

## 5.6 Collector Management (/admin/collectors)

- Register and manage collectors.
- View collector profiles.
- Assign collectors to collection requests.
- Monitor collector activities.
- View assigned collection tasks.
- Manage collector availability.

## 5.7 Pickup Scheduling (/admin/schedules)

- Schedule collection dates.
- Assign collectors to requests.
- View upcoming pickup schedules.
- Update pickup information.
- Track collection progress.
- Maintain pickup history.

## 5.8 Recycling Rewards System (/user/rewards)

- Earn reward points from eligible completed recycling activities.
- Maintain user reward balances.
- Record reward transactions.
- View earned points history.
- Monitor recycling participation.
- Encourage responsible waste disposal.

## 5.9 Feedback & Rating (/user/feedback)

- Submit feedback after completed collections.
- Rate collection services.
- View feedback history.
- Maintain service quality records.
- Help administrators evaluate collection performance.

## 5.10 Admin Dashboard & Analytics (/admin/dashboard)

- Monitor total registered users.
- Monitor active collectors.
- Track total collection requests.
- Analyze pending and completed requests.
- Monitor waste collection categories.
- Generate monthly collection reports.
- Visualize statistics using Chart.js.
- Monitor recycling reward activities.

## 5.11 Notification Management

- Notify users about request status changes.
- Notify collectors about new assignments.
- Inform users about upcoming pickup schedules.
- Maintain notification history.

# 6. Reusable Component & Module Architecture

EcoTrack follows a modular, MVC-inspired architecture to maintain code organization, reusability, and scalability.

### Core Application Modules

**Authentication Module**
- Registration
- Login
- Logout
- Session Management
- Role Verification

**User Module**
- User Dashboard
- Collection Requests
- Request History
- Rewards
- Feedback
- Profile Management

**Admin Module**
- Admin Dashboard
- User Management
- Category Management
- Collector Management
- Request Management
- Collector Assignment
- Pickup Scheduling
- Analytics and Reports

**Collector Module**
- Collector Dashboard
- Assigned Requests
- Pickup Schedule
- Collection Status Updates
- Collection History

### Reusable UI Components

- Navbar
- Sidebar
- Footer
- Dashboard Cards
- Data Tables
- Search Bar
- Filter Components
- Status Badges
- Confirmation Dialogs
- Alert Messages
- Toast Notifications
- Pagination
- Form Components
- Chart Components
- Loading Indicators

# 7. Application Architecture

EcoTrack uses a modular MVC-inspired architecture.

```text
                 PRESENTATION LAYER
           HTML5 + CSS3 + Bootstrap 5
               JavaScript + AJAX
                        |
                        v
                 APPLICATION LAYER
                    PHP 8+
                        |
          +-------------+-------------+
          |             |             |
      Controllers     Services      Middleware
          |             |             |
          +-------------+-------------+
                        |
                        v
                  MODEL LAYER
                  PHP Models
                        |
                        v
                 DATABASE LAYER
                   PHP PDO
                        |
                        v
                  MYSQL DATABASE
                   ecotrack_db
```

### Architecture Benefits

- Separation of application responsibilities.
- Reusable PHP components.
- Easier debugging and maintenance.
- Secure database communication.
- Better scalability.
- Organized development workflow.

# 8. Database Schema

**Database Name:** `ecotrack_db`

The EcoTrack database uses MySQL 8+ with the InnoDB storage engine.

The approved database architecture contains 14 relational tables designed to maintain data consistency, referential integrity, and efficient database operations.

## 8.1 Database Tables

| No. | Table Name | Description |
|---|---|---|
| 01 | users | Stores user accounts, authentication information, and roles. |
| 02 | waste_categories | Stores available waste categories. |
| 03 | collection_requests | Stores submitted waste collection requests. |
| 04 | collectors | Stores collector profile information. |
| 05 | pickup_schedules | Stores collection pickup schedules. |
| 06 | request_status_history | Maintains collection request status history. |
| 07 | rewards | Maintains user recycling reward balances. |
| 08 | transactions | Records reward point transactions. |
| 09 | feedback | Stores collection feedback and ratings. |
| 10 | notifications | Stores system notifications. |
| 11 | item_images | Stores uploaded waste image references. |
| 12 | activity_logs | Records important system activities. |
| 13 | system_settings | Stores configurable application settings. |
| 14 | collector_assignments | Maintains collector assignment records. |

## 8.2 Core Database Columns

### users

| Column | Description |
|---|---|
| user_id | Primary key |
| name | User's full name |
| email | Unique email address |
| password | Hashed password |
| role | Admin, User, or Collector |

### waste_categories

| Column | Description |
|---|---|
| category_id | Primary key |
| category_name | Name of waste category |

### collection_requests

| Column | Description |
|---|---|
| request_id | Primary key |
| user_id | Foreign key referencing users |
| category_id | Foreign key referencing waste_categories |
| quantity | Requested waste quantity |
| status | Collection request status |

### collectors

| Column | Description |
|---|---|
| collector_id | Primary key |
| user_id | Foreign key referencing users |

### pickup_schedules

| Column | Description |
|---|---|
| schedule_id | Primary key |
| request_id | Foreign key referencing collection_requests |
| collector_id | Foreign key referencing collectors |
| pickup_date | Scheduled pickup date |

### rewards

| Column | Description |
|---|---|
| reward_id | Primary key |
| user_id | Foreign key referencing users |
| points | User reward points |

### transactions

| Column | Description |
|---|---|
| transaction_id | Primary key |
| user_id | Foreign key referencing users |
| points | Transaction point value |
| transaction_type | Type of reward transaction |

### feedback

| Column | Description |
|---|---|
| feedback_id | Primary key |
| user_id | Foreign key referencing users |
| request_id | Foreign key referencing collection_requests |
| rating | Collection service rating |

The remaining tables support request tracking, notifications, uploaded images, activity logging, system configuration, and collector assignments.

## 8.3 Database Relationships

- One user can submit multiple collection requests.
- One user can have a collector profile.
- One waste category can be associated with multiple collection requests.
- One collection request can have multiple status history records.
- One collection request can have pickup scheduling records.
- One collector can manage multiple pickup assignments.
- One user can maintain reward records.
- One user can have multiple reward transactions.
- One collection request can receive feedback.
- One user can receive multiple notifications.
- One collection request can contain multiple item images.
- One user can generate multiple activity log entries.

## 8.4 Database Security & Integrity

The database design incorporates:

- Primary key constraints.
- Foreign key constraints.
- Unique constraints.
- NOT NULL constraints.
- CHECK constraints where supported.
- Appropriate indexes.
- InnoDB transactions.
- Referential integrity.
- Secure password storage.
- User and role-based access validation.

# 9. Database ER Diagram

The following Mermaid ER diagram represents the core EcoTrack database relationships.

```mermaid
erDiagram
    USERS ||--o{ COLLECTION_REQUESTS : submits
    USERS ||--o| COLLECTORS : has
    USERS ||--o{ REWARDS : earns
    USERS ||--o{ TRANSACTIONS : owns
    USERS ||--o{ FEEDBACK : submits
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ ACTIVITY_LOGS : generates

    WASTE_CATEGORIES ||--o{ COLLECTION_REQUESTS : categorizes

    COLLECTION_REQUESTS ||--o{ PICKUP_SCHEDULES : schedules
    COLLECTION_REQUESTS ||--o{ REQUEST_STATUS_HISTORY : tracks
    COLLECTION_REQUESTS ||--o{ FEEDBACK : receives
    COLLECTION_REQUESTS ||--o{ ITEM_IMAGES : contains
    COLLECTION_REQUESTS ||--o{ COLLECTOR_ASSIGNMENTS : assigned

    COLLECTORS ||--o{ PICKUP_SCHEDULES : handles
    COLLECTORS ||--o{ COLLECTOR_ASSIGNMENTS : receives
```

The complete executable SQL schema is maintained separately in:

`database/ecotrack.sql`

# 10. Project Folder Structure

The proposed modular project directory structure:

```text
EcoTrack/
│
├── assets/
│   ├── css/
│   │   ├── style.css
│   │   ├── dashboard.css
│   │   └── responsive.css
│   │
│   ├── js/
│   │   ├── main.js
│   │   ├── dashboard.js
│   │   └── validation.js
│   │
│   ├── images/
│   └── uploads/
│
├── config/
│   ├── database.php
│   └── config.php
│
├── controllers/
│   ├── AuthController.php
│   ├── UserController.php
│   ├── RequestController.php
│   ├── CategoryController.php
│   ├── CollectorController.php
│   ├── ScheduleController.php
│   ├── RewardController.php
│   └── FeedbackController.php
│
├── models/
│   ├── User.php
│   ├── WasteCategory.php
│   ├── CollectionRequest.php
│   ├── Collector.php
│   ├── PickupSchedule.php
│   ├── Reward.php
│   ├── Transaction.php
│   └── Feedback.php
│
├── services/
│   ├── NotificationService.php
│   ├── RewardService.php
│   └── AnalyticsService.php
│
├── middleware/
│   ├── AuthMiddleware.php
│   └── RoleMiddleware.php
│
├── includes/
│   ├── header.php
│   ├── footer.php
│   ├── navbar.php
│   ├── sidebar.php
│   └── functions.php
│
├── admin/
│   ├── dashboard.php
│   ├── users.php
│   ├── categories.php
│   ├── collectors.php
│   ├── requests.php
│   ├── assignments.php
│   ├── schedules.php
│   └── reports.php
│
├── user/
│   ├── dashboard.php
│   ├── requests.php
│   ├── create-request.php
│   ├── rewards.php
│   ├── feedback.php
│   └── profile.php
│
├── collector/
│   ├── dashboard.php
│   ├── assigned-requests.php
│   ├── schedules.php
│   └── collection-history.php
│
├── api/
│   ├── requests.php
│   ├── notifications.php
│   └── analytics.php
│
├── database/
│   ├── ecotrack.sql
│   └── er_diagram.md
│
├── index.php
├── login.php
├── register.php
├── logout.php
├── .gitignore
└── README.md
```

*Note: This is the planned structure. The actual implementation may evolve as development progresses.*

# 11. Installation & Local Setup

EcoTrack is designed to run locally using XAMPP without requiring paid hosting.

## Prerequisites

Install the following software:

- PHP 8+
- MySQL 8+
- XAMPP
- Visual Studio Code
- Git
- Git Bash
- Web Browser

## Step 1: Install XAMPP

1. Download and install XAMPP.
2. Open XAMPP Control Panel.
3. Start Apache.
4. Start MySQL.
5. Verify that both services are running.

## Step 2: Clone the Repository

Open Git Bash:

```bash
cd /c/xampp/htdocs
```

Clone the project:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd EcoTrack
```

## Step 3: Create the Database

Open:

`http://localhost/phpmyadmin`

Create a new database:

```sql
CREATE DATABASE ecotrack_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

## Step 4: Import the Database

1. Select `ecotrack_db` in phpMyAdmin.
2. Open the Import tab.
3. Choose `database/ecotrack.sql`.
4. Click Import.
5. Verify that all 14 tables have been created.

## Step 5: Configure Database Connection

Open:

`config/database.php`

Configure the database connection:

```php
<?php

$host = "localhost";
$dbname = "ecotrack_db";
$username = "root";
$password = "";

try {
    $pdo = new PDO(
        "mysql:host=$host;dbname=$dbname;charset=utf8mb4",
        $username,
        $password
    );

    $pdo->setAttribute(
        PDO::ATTR_ERRMODE,
        PDO::ERRMODE_EXCEPTION
    );

    $pdo->setAttribute(
        PDO::ATTR_DEFAULT_FETCH_MODE,
        PDO::FETCH_ASSOC
    );

} catch (PDOException $e) {
    error_log($e->getMessage());
    die("Database connection failed.");
}
```

These are typical default XAMPP credentials. Change them if your local MySQL configuration differs.

## Step 6: Run the Application

Open your browser:

```text
http://localhost/EcoTrack/
```

The EcoTrack application should now be accessible.

# 12. Testing Checklist

After installing the database and configuring XAMPP, verify the following scenarios.

### Authentication Testing

1. Register a new user.
2. Verify that user information is stored in MySQL.
3. Log in using valid credentials.
4. Reject invalid login credentials.
5. Verify logout functionality.
6. Verify session-based authentication.
7. Verify role-based access restrictions.

### User Testing

8. Submit a new waste collection request.
9. Verify that the request is saved in the database.
10. View collection request history.
11. Update eligible request information.
12. Verify collection request status.
13. View reward points and transaction history.
14. Submit feedback after collection.

### Admin Testing

15. Create a new waste category.
16. Update category information.
17. Delete an unused category.
18. View registered users.
19. Register and manage collectors.
20. View submitted collection requests.
21. Assign collectors to requests.
22. Create pickup schedules.
23. Update collection statuses.
24. Verify monthly analytics and reports.

### Collector Testing

25. Log in as a collector.
26. View assigned collection requests.
27. View pickup schedules.
28. Update collection progress.
29. View collection history.

### Database & Security Testing

30. Verify foreign key relationships.
31. Verify unique and NOT NULL constraints.
32. Verify prepared statements against SQL injection.
33. Verify password hashing.
34. Verify unauthorized users cannot access protected modules.
35. Verify that users cannot access or modify other users' private records.

# 13. Screenshots

Add actual application screenshots after completing the development.

Suggested screenshot directory:

`docs/screenshots/`

| Screenshot | File |
|---|---|
| Landing Page | landing.png |
| Login Page | login.png |
| Registration Page | register.png |
| Admin Dashboard | admin-dashboard.png |
| User Dashboard | user-dashboard.png |
| Collector Dashboard | collector-dashboard.png |
| Waste Categories | categories.png |
| Collection Requests | requests.png |
| Collector Assignment | assignments.png |
| Pickup Scheduling | schedules.png |
| Recycling Rewards | rewards.png |
| Feedback Management | feedback.png |
| Analytics & Reports | analytics.png |

Example Markdown:

```markdown
## Application Preview

### Landing Page
![Landing Page](docs/screenshots/landing.png)

### Admin Dashboard
![Admin Dashboard](docs/screenshots/admin-dashboard.png)

### User Dashboard
![User Dashboard](docs/screenshots/user-dashboard.png)

### Collection Requests
![Collection Requests](docs/screenshots/requests.png)
```

# 14. Future Enhancements

Potential future improvements include:

- Interactive waste collection location maps.
- GPS-based collector tracking.
- Automated collector assignment.
- Email and SMS notifications.
- QR-code-based recycling verification.
- Advanced environmental impact analytics.
- Recycling reward redemption.
- Mobile application integration.
- AI-assisted waste category classification.
- Community recycling challenges.

# 15. Academic Purpose

EcoTrack is developed as part of a university **Web Engineering Course** to demonstrate practical implementation of:

- Dynamic web application development.
- Frontend and backend integration.
- PHP Object-Oriented Programming.
- MySQL database management.
- Relational database design.
- Entity Relationship Diagrams.
- CRUD operations.
- Authentication and authorization.
- Session management.
- MVC-inspired software architecture.
- Database transactions and constraints.
- Responsive web interface development.

# 16. Project Information

| Information | Details |
|---|---|
| Project Name | EcoTrack |
| Project Type | Smart Waste Management Platform |
| Course | Web Engineering |
| Project Level | Advanced |
| Frontend | HTML5, CSS3, Bootstrap 5, JavaScript |
| Backend | PHP 8+ |
| Database | MySQL 8+ |
| Server | XAMPP / Apache |
| Architecture | Modular MVC-Inspired Architecture |
| Database Tables | 14 |
| User Roles | Admin, User, Collector |

# 17. License

This project is developed for educational and academic purposes as part of a university Web Engineering course.

The licensing and distribution terms can be defined by the project owner.

---

## 🌍 Our Mission

**"Making Waste Management Smarter, Recycling Easier, and Our Environment Greener."**

🌱 **EcoTrack – Every Waste Has a Better Destination!**

# BuildSync Pro – Construction Management System

### Streamlining Construction Operations Through Centralized Management

**BuildSync Pro** is a full-stack construction management application designed to simplify construction site operations through centralized project tracking, financial monitoring, user management, and real-time communication.

The platform provides a structured environment for managing multiple construction sites, allocating supervisors, monitoring project progress, tracking expenses, handling operational requests, and maintaining communication between project stakeholders.

Built using React, Node.js, Express, and SQL-based database technologies, BuildSync Pro aims to improve operational visibility and coordination across construction projects.

## Core Features

### 1. Construction Site Management
- Create and manage multiple construction sites.
- Maintain site information, locations, and project types.
- Assign supervisors to construction sites.
- Track project budgets and timelines.
- Monitor construction progress and project status.

### 2. Financial and Expense Management
- Record construction-related expenses.
- Categorize expenses for better financial organization.
- Associate expenses with specific construction sites.
- Maintain invoice references and expense descriptions.
- Track expenditure records.

### 3. User and Access Management
- Manage user accounts and authentication.
- Support role-based access.
- Assign site-specific permissions.
- Maintain account status and user information.
- Associate supervisors with construction projects.

### 4. Request Management
- Submit operational requests.
- Associate requests with construction sites.
- Maintain request descriptions and attachments.
- Track request statuses.
- Record responses and administrative replies.

### 5. Real-Time Communication
- Integrated Socket.IO communication.
- Site-specific communication rooms.
- Real-time client connection management.
- Support for user-to-user and broadcast messaging.

### 6. Activity Monitoring
- Maintain user activity logs.
- Record important application actions.
- Track activity timestamps.
- Support operational monitoring and accountability.

## Technology Stack

| Technology | Purpose |
|---|---|
| React 19 | Frontend development |
| Vite | Development server and build tool |
| Node.js | Backend runtime |
| Express.js | REST API framework |
| SQLite / MySQL | Relational database support |
| Socket.IO | Real-time communication |
| Axios | HTTP requests |
| Tailwind CSS | UI styling |
| Recharts | Data visualization |
| jsPDF | PDF generation |
| XLSX | Spreadsheet operations |
| Lucide React | Interface icons |

## Database Design

The application includes the following primary database entities:

- **Users:** User credentials, roles, site permissions, and account status.
- **Sites:** Construction site information, assigned supervisors, budgets, timelines, and progress.
- **Expenses:** Expense descriptions, amounts, categories, invoice references, and associated sites.
- **Requests:** Operational requests, descriptions, attachments, responses, and statuses.
- **Activity Logs:** Records of user actions and timestamps.
- **Chat Messages:** Sender, receiver, message content, and communication timestamps.

The database initialization supports SQLite and MySQL configurations, with relational constraints and indexing for frequently accessed records.

## Application Architecture

BuildSync Pro uses a client-server architecture:

**Frontend**
- React-based user interface.
- Component-driven application structure.
- Axios for API communication.
- Socket.IO client for real-time updates.

**Backend**
- Node.js and Express.js.
- REST API endpoints.
- Middleware for request handling.
- Socket.IO server for real-time communication.
- Centralized database initialization and management.

## Getting Started

### Prerequisites
- Node.js
- npm
- SQLite or MySQL, depending on the configured database mode.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Alwinantony-2004/construction_management.git
   ```

2. Navigate to the project directory:

   ```bash
   cd construction_management
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Configure the required environment variables in `.env`.

5. Start the frontend development server:

   ```bash
   npm run dev
   ```

6. Start the backend server separately:

   ```bash
   node server.js
   ```

*Note: The repository's current package scripts expose the Vite frontend commands. Backend startup is defined separately in `server.js`. Complete setup instructions should be updated to match the final project folder structure.*

## Project Objectives

- Centralize construction site operations.
- Improve financial visibility through expense tracking.
- Simplify supervisor and user allocation.
- Improve communication between project stakeholders.
- Maintain operational records and activity history.
- Support better coordination across construction projects.

## Developer

**Alwin Antony**

[GitHub Profile](https://github.com/Alwinantony-2004)

---

*BuildSync Pro – Bringing Construction Operations Together.*

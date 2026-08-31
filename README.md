# Hostel Lost & Found

A full-stack starter application for a hostel lost-and-found portal[cite: 1]. This platform provides a secure, easy-to-use system for a campus community to report, browse, and seamlessly claim lost belongings[cite: 1].

## 🛠️ Tech Stack

*   **Frontend**: HTML, CSS, and JavaScript[cite: 1].
*   **Backend**: Java 17 and Spring Boot[cite: 1].
*   **Database**: MySQL with Spring Data JPA[cite: 1].
*   **Build Tool**: Maven[cite: 1].

## ✨ Key Features

*   **Reporting & Browsing**: Users can submit lost or found item reports and search through approved public listings[cite: 1].
*   **Admin Verification Queue**: A dedicated admin dashboard is included to approve or reject pending reports before they become publicly visible[cite: 1].
*   **Secure Claims Flow**: Users can submit ownership claims for sensitive items, which admins can then process and verify[cite: 1].
*   **Domain-Restricted Registration**: Student registration is securely restricted to a configured hostel email domain (defaults to `@hostel.edu`)[cite: 1].
*   **Demo Mode**: The frontend works immediately out of the box using demo data before the backend is connected[cite: 1].

## 🚀 Getting Started

### 1. Run the Backend (Spring Boot + MySQL)

1.  Initialize your database by running the `backend/src/main/resources/schema.sql` script[cite: 1].
2.  Update your MySQL credentials (username and password) in the `backend/src/main/resources/application.properties` file[cite: 1].
3.  Open your terminal, navigate to the `backend` directory, and start the server using Maven[cite: 1]:
    ```bash
    cd backend
    mvn spring-boot:run
    ```
    *The API will run locally at `http://localhost:8081/api`*[cite: 1].

### 2. Run the Frontend

1.  Open your terminal and navigate to the `frontend` directory[cite: 1].
2.  Serve the files locally using Python[cite: 1]:
    ```bash
    cd frontend
    python3 -m http.server 8080
    ```
3.  To connect the UI to your live database, open `frontend/js/app.js` and set the `API_BASE` variable to `http://localhost:8081/api`[cite: 1].

## 📡 API Endpoints Overview

### Public & Items
*   `GET /api/items?category=&type=&q=` - Fetch approved, public items[cite: 1].
*   `GET /api/items/{id}` - Fetch a specific item[cite: 1].
*   `POST /api/items` - Submit a new lost/found report (goes to pending approval)[cite: 1].
*   `PUT /api/items/{id}` - Update an item[cite: 1].
*   `DELETE /api/items/{id}` - Delete an item[cite: 1].

### Claims
*   `POST /api/claims` - Submit a claim for an item[cite: 1].
*   `GET /api/claims/item/{itemId}` - View claims associated with a specific item[cite: 1].

### Authentication
*   `POST /api/auth/register` - Register a new student account[cite: 1].
*   `POST /api/auth/login` - Student login[cite: 1].

### Admin (Protected)
*   `GET /api/admin/items` - View all reports, including pending and rejected ones[cite: 1].
*   `PATCH /api/admin/items/{id}/status` - Approve, reject, or return an item[cite: 1].
*   `PATCH /api/admin/claims/{id}?status=APPROVED|REJECTED` - Process a submitted claim[cite: 1].

> **Note for Production:** The current password check is a development-only implementation[cite: 1]. Before deploying to production, replace it with BCrypt hashing and Spring Security/JWT, ensuring that all `/api/admin/**` endpoints are properly protected[cite: 1].

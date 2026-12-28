# Digital Document and Certificate Management System (DCMS)

**"Your Documents. Your Certificates. One Secure Digital World."**

A full-stack, responsive, enterprise-grade web application built with **Java 17**, **Spring Boot 3.x**, **Spring Security**, **Spring Data JPA / Hibernate**, **MySQL 8**, **Thymeleaf**, **Bootstrap 5**, **Chart.js**, **OpenPDF**, and **ZXing**.

---

## Core Modules

1. **Public Website & QR Verification (`/`, `/about`, `/features`, `/how-it-works`, `/contact`, `/verify`)**
   - Futuristic AI/IT glassmorphism interface with Dark/Light mode toggle.
   - Public certificate verification by Certificate ID or QR code (`VALID`, `REVOKED`, `NOT FOUND`) without exposing private user documents.
2. **Authentication & RBAC (`/login`, `/admin/login`, `/register`, `/verify-email`, `/forgot-password`, `/reset-password`)**
   - BCrypt password hashing (`strength = 12`), email verification tokens, password reset tokens, session management, CSRF protection, and `USER` / `ADMIN` role separation.
3. **User Workspace (`/user/**`)**
   - Live database-backed dashboard with Chart.js analytics, profile completion indicator, and document expiry reminders.
   - Secure document vault (PDF, JPG, JPEG, PNG) with magic-byte validation, randomized UUID storage filenames, search, category/date filtering, sorting, preview, download, and bulk delete.
   - Certificate application workflow with supporting document attachment and visual status timeline.
   - Digital certificate downloads and in-app/email notifications.
4. **Admin Control Center (`/admin/**`)**
   - User management (search, filter, activate/deactivate).
   - Document verification (`VERIFIED` / `REJECTED`) with remarks.
   - Certificate application review, approval, rejection with reason, and additional document requests.
   - Automated landscape PDF certificate generation (OpenPDF) with embedded ZXing QR codes and clear non-cryptographic visual signatory labeling.
   - Certificate revocation, CSV/PDF report exports, and permanent security audit logs.

---

## Prerequisites

- **Java 17+** (LTS)
- **Apache Maven 3.9+**
- **MySQL 8.0+**

---

## Database Setup

1. Start your MySQL 8.0 server.
2. Run the schema script (or let Spring JPA `ddl-auto=update` create tables automatically):
   ```sql
   source database/schema.sql;
   ```
   The database name is `digital_certificate_db`.

---

## Environment Variables

Copy `.env.example` to `.env` (or set system environment variables) before running:

```bash
DB_HOST=localhost
DB_PORT=3306
DB_NAME=digital_certificate_db
DB_USERNAME=root
DB_PASSWORD=your_mysql_password

# Optional first-run admin bootstrap (if no ADMIN exists in DB)
ADMIN_BOOTSTRAP_EMAIL=admin@dcms.local
ADMIN_BOOTSTRAP_PASSWORD=ChangeMe@Admin123

# Optional SMTP mail settings
MAIL_ENABLED=false
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password
```

---

## Running the Application

```bash
# Build and run tests
mvn test

# Start the Spring Boot server
mvn spring-boot:run
```

Then open: **http://localhost:8080**

---

## Project Structure

```
src/main/java/com/dcms/
├── config/         # SecurityConfig, DataInitializer
├── controller/     # PublicController, AuthController, UserDashboardController, AdminController
├── dto/            # Form & verification DTOs
├── entity/         # 11 JPA entities + 3 status enums (12 MySQL tables)
├── exception/      # GlobalExceptionHandler & custom exceptions
├── repository/     # Spring Data JPA repositories
├── security/       # CustomUserDetails, CustomUserDetailsService, RoleBasedAuthenticationSuccessHandler
└── service/        # Auth, Document, FileStorage, Certificate, CertificatePdf, QrCode, Notification, Report, AuditLog
```

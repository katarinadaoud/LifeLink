# HomeCare App

Our application is a full-stack healthcare management system built as a project in Webprogrammering at OsloMet. The application allows administrators, employees and patients to manage appointments, medications, and personal information using a role-based access model that controls what each user can see and do. We have built this with React + TypeScript on the frontend and .NET 8 Web API on the backend.

---

## Tech Stack

### Frontend
React + TypeScript + Vite + React Bootstrap + React Router + JWT authentication + Axios

### Backend
Node.js 22.19.0  
.NET 8 Web API  
Entity Framework Core 8  
Framework Core Tools 10.0.0  
SQLite  
ASP.NET Identity  
Repository and Service architecture  
AutoMapper  

---

## Project Structure

### Frontend (/homecare/src)

- appointments/
- assets/
- auth/
- emergency/
- home/
- medications/
- notifications/
- profile/
- search/
- shared/
- types/
- App.tsx
- main.tsx
- index.css

### Backend (/api)

- APILogs/ (API request logs)
- bin/ (Build output)
- Controllers/ (API endpoints)
- Data/ (Database context)
- DTOs/ (Data transfer objects)
- Migrations/ (EF Core migrations)
- Models/ (Domain entities)
- obj/ (Build artifacts)
- Properties/ (Assembly info)
- Repositories/ (Interfaces & implementations)
- api.http (Test requests)
- appsettings.json (Configuration)
- appsettings.Development.json
- auth.db (Identity DB)
- homecare.db (Main DB)
- Program.cs

---

## Installation

### Backend

```bash
cd api
dotnet restore
dotnet ef database update
```

### Frontend

```bash
cd ../homecare
npm install
```

---

## Running the Application

### Start backend

```bash
cd api
dotnet watch run
```

Backend base-URL is configured via `VITE_API_URL` in environment files.  
For local development use:

```
homecare/.env.development
VITE_API_URL=http://localhost:5090
```

### Start frontend

```bash
cd homecare
npm run dev
```

Frontend usually runs on http://localhost:5173/

---

## Unit Testing (Backend)

The project includes a dedicated test project: `/Homecare.Api.Tests`.

To run tests:

```bash
cd Homecare.Api.Tests
dotnet test
```

17 unit tests were implemented using xUnit and Moq, covering positive and negative CRUD scenarios, validation rules, repository failures, correct HTTP responses, and authorization behavior.

---

## Features

### Patients
- Create, update, delete patient
- View medical and personal info
- Linked medications and appointments

### Medications
- Full CRUD
- Validation on required fields
- Linked to specific patients

### Appointments
- Full CRUD
- Different views for patient vs employee

### Authentication & Roles
- JWT-based login
- Two roles: Patient and Employee
- Role-based UI and API access

---

## Security Configuration (Backend)

- CORS restricted to known frontend origins
- HTTPS redirection and HSTS enabled in non-Development environments
- JWT signing key removed from repository
- Separate development JWT configuration
- Strict JWT validation (issuer, audience, lifetime, signing key)

---

## Notifications

CRUD functionality for employee and patient

---

## Known Issues

Further recommended security hardening and improvements are described in the project documentation.

---

## Contributors

Susanne Gulbrandsen  
Katarina Briså Daoud  
Vilde Nerem  
Nahid Bani Hashem

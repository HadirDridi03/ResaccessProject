# Resaccess – Shared Equipment Booking Platform

A full-stack web application to **book and schedule access to shared equipment** (labs, devices, rooms…) in an organization.
It replaces manual booking (paper, messages, phone calls) with a **centralized, secure platform** that prevents booking conflicts and gives real-time visibility on availability.

> Academic project – 3rd year, Business Information Systems (Bachelor), team of 5.

---

## 🎯 Problem

In many institutions, equipment booking is still done manually. This leads to:
- double bookings and occupation conflicts,
- errors and lost requests,
- no clear view of what is available and when.

**Goal:** a single digital platform where users book equipment through a calendar and administrators manage equipment, users and requests.

## 👥 Users

| Role | Main actions |
|---|---|
| **Administrator** | Manage users and roles, add equipment, set equipment status (available / maintenance), validate or reject bookings |
| **User** (students, teachers, staff) | Create an account, view the equipment calendar, book equipment (date, duration, reason), view and edit booking history |

## ✨ Features

**Administrator**
- View, edit and delete users; assign roles (admin / user)
- Add new equipment
- Change equipment status (available / under maintenance)
- View all bookings and validate or reject them
- Dashboard with the weekly occupancy rate

**User**
- Sign up, log in, log out
- View and edit profile
- See equipment availability in a calendar
- Create a booking (date, duration, reason) – conflicting bookings are blocked by the API
- View booking history, edit or cancel bookings, export history to CSV

## 🏗️ Architecture

```mermaid
flowchart LR
    A["Frontend<br/>React.js"] -- "HTTP requests" --> B["Backend<br/>Node.js + Express<br/>(REST API, business logic)"]
    B -- "JSON responses" --> A
    B -- "Mongoose ODM" --> C[("MongoDB")]
    C --> B
```

Communication through a **REST API**, with **JWT tokens** for authentication.

## 📐 Design

**Use case diagram**

![Use case diagram](images/use-case-diagram.png)

**Class diagram** (based on the Mongoose models)

```mermaid
classDiagram
    direction LR
    class User {
        +ObjectId _id
        +String name
        +String email
        +String password
        +String role
        +String phone
        +String idNumber
        +Date createdAt
        +Date updatedAt
    }
    class Equipment {
        +ObjectId _id
        +String name
        +String category
        +String description
        +String photo
        +Boolean available
        +String start_time
        +String end_time
        +Date createdAt
        +Date updatedAt
    }
    class Reservation {
        +ObjectId _id
        +ObjectId user
        +ObjectId equipment
        +String date
        +String heureDebut
        +String heureFin
        +String motif
        +String status
        +Date createdAt
        +Date updatedAt
    }
    User "1" --> "0..*" Reservation : makes
    Equipment "1" --> "0..*" Reservation : is booked in
```

- `role`: `user` or `admin`
- `available`: `true` = available, `false` = under maintenance
- `status`: `pending`, `approved`, `rejected` or `annulée` (cancelled)
- `password` is stored hashed with Bcrypt

## 📸 Screenshots

**Landing page**

![Landing page](images/landing.png)

**User side – equipment catalogue with search and status filter**

![Equipment list](images/equipments.png)

**User side – my bookings (status, edit and cancel)**

![My bookings](images/my-reservations.png)

**Admin side – all bookings: search, CSV export, accept / refuse**

![All bookings](images/admin-reservations.png)

**Admin side – user management**

![User management](images/admin-users.png)

**Admin side – add new equipment**

![Add equipment](images/add-equipment.png)

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, React Router, Axios, CSS Modules (responsive design) |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Security | JWT (authentication), Bcrypt (password hashing) |
| Other | Multer (image upload) |
| Tools | Git, GitHub, Postman (API testing), Figma (UI design), VS Code |

## 📁 Project Structure

```
ResaccessProject/
├── Backend/            # Express REST API
│   ├── config/         # MongoDB connection
│   ├── controllers/    # Equipment & reservation logic
│   ├── middleware/     # JWT authentication, admin check
│   ├── models/         # Mongoose models: User, Equipment, Reservation
│   ├── routes/         # /api/auth, /api/equipments, /api/reservations, /api/users
│   ├── seedAdmin.js    # Creates a default admin account
│   └── server.js
├── Frontend/           # React app
│   └── src/
│       ├── api/        # Axios calls to the backend
│       ├── components/ # Navbars, calendar, weekly scheduler, auth forms
│       ├── pages/      # Admin and user pages
│       └── styles/     # One CSS file per component
└── package.json        # Runs backend + frontend together
```

## 🔌 Main API Endpoints

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Create an account |
| POST | `/api/auth/login` | Public | Log in, returns a JWT |
| GET | `/api/equipments` | Public | List equipment |
| GET | `/api/equipments/:id/calendrier` | Public | Booking calendar of one equipment |
| POST | `/api/equipments` | Admin | Add equipment (with photo) |
| PATCH | `/api/equipments/:id/status` | Admin | Change status (available / maintenance) |
| POST | `/api/reservations` | User | Create a booking (conflict check) |
| GET | `/api/reservations/my` | User | My bookings |
| GET | `/api/reservations` | Admin | All bookings |
| PUT | `/api/reservations/:id/approve` | Admin | Approve a booking |
| GET | `/api/users` | Admin | List users |

## ▶️ How to Run

**Requirements:** Node.js and a MongoDB database (local or MongoDB Atlas).

```bash
# 1. Clone the project
git clone https://github.com/HadirDridi03/ResaccessProject.git
cd ResaccessProject

# 2. Install dependencies
npm install
npm install --prefix Backend
npm install --prefix Frontend

# 3. Configure the backend
cp Backend/.env.example Backend/.env
# then fill in MONGO_URI and JWT_SECRET in Backend/.env

# 4. (Optional) create the default admin account
cd Backend && node seedAdmin.js && cd ..

# 5. Start backend + frontend
npm run dev
```

- Frontend: http://localhost:3000
- Backend API: http://localhost:5000

## 🔭 Future Improvements

- Mobile application
- Advanced usage statistics and reports
- Integration with other systems through APIs
- Extension to all equipment of an organization (modular architecture)

## 👩‍💻 Team

Hanin Hedhli · Jihen Souissi · Sabrine Elloumi · Ella Soussi · Hadir Dridi

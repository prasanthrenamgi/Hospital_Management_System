# 🏥 Hospital Management Web Application

A full stack web application for managing hospital appointments, patient records, and doctor availability. This project connects patients with doctors, allowing patients to book appointment times and allowing doctors to accept or reject appointment requests based on their availability. The project uses web technologies only and is implemented with MongoDB, Express.js, React.js, and Node.js as the technical stack.

## ✨ Features

### 👥 For Patients:
- Register an account with email address, username, and password and securely log in.
- Search for doctors by specialty, name, or available time slots.
- Book an appointment request for a chosen date and time.
- View the status of appointment requests (pending, accepted, rejected).
- View and update personal profile and medical history.
- Credentials and profile data are stored so returning patients can log in using their remembered email address and password.

### 🩺 For Doctors:
- Register and create a professional profile with specialty, qualifications, and available consultation time slots.
- Receive incoming appointment requests from patients.
- Accept or reject appointment requests based on availability.
- View a personal schedule of confirmed appointments.
- Update availability and profile information.

### 👑 For Administrators:
- Review and manage doctor registrations and patient accounts.
- Approve or reject doctor accounts if manual verification is required.
- View all appointments and filter by status, doctor, or patient.
- Delete or update doctor and patient records when necessary.

## 🛠️ Technology Stack

### -->Front End:
- **React.js** for building user interfaces.
- **React Router** for navigation and routing.
- **Context API** or **Redux** for application state management.
- **Axios** for making network requests.
- **Local Storage** for persisting small client side settings and remembered login credentials.
- **HTML5** and **Cascading Style Sheets (CSS)** for markup and styling.
- **JavaScript (ECMAScript 6 and above)** for client side logic.

### -->Back End:
- **Node.js** as the server runtime environment.
- **Express.js** as the web server framework.
- **MongoDB** for the database.
- **Mongoose** as the object data modeling library for MongoDB.
- **JSON Web Tokens (JWT)** for secure session authentication.
- **Bcrypt** for password hashing.
- **RESTful Application Programming Interface (API)** architecture for server client communication.

## 🖼 Screens

- **Landing Page** - Overview of the service and role selection.
- **Patient Registration and Login** - Forms for patient account creation and authentication.
- **Doctor Registration and Login** - Forms for doctor account creation and authentication.
- **Patient Dashboard** - Search doctors, book appointments, view appointment status, and manage profile.
- **Doctor Dashboard** - View incoming appointment requests, accept or reject requests, manage availability and profile.
- **Administrator Dashboard** - Review doctor registrations, manage users and appointments, and system settings.
- **Appointment Details** - Single view showing appointment information, patient notes, and status.

## 🚀 Getting Started

### Prerequisites
- Node.js version fourteen or higher installed on the development machine.
- MongoDB database server or a cloud hosted MongoDB service.
- A modern web browser for running the React.js front end.
- A code editor such as Visual Studio Code.

### ⬇️Installation

#### Front End :
1. Clone the repository
```bash
git clone https://github.com/Tarunkumar02/Hospital_Management.git
cd Hospital_Management_System 
```

2. Install dependencies
```bash
npm install
```

3. Run frontend server
```bash
npm start
```

### Backend :

1. Change to the back end directory:
```bash
  cd ../backend
```

2.Install dependencies:
```bash
   npm install
```

3. Create an environment configuration file with database connection details and secret keys:
```ini
    MONGODB_URI=your_mongodb_connection_string
    JWT_SECRET=your_json_web_token_secret
    PORT=5000
```

4.Run the back end server:
```bash
  npm run dev 
```

## 🔄 API Endpoints
### Patient Endpoints

- `POST /api/patients/register` - Register a new patient.
- `POST /api/patients/login` - Patient login.
- `GET /api/patients/:id` - Retrieve a patient profile.
- `PUT /api/patients/:id` - Update patient profile.

### Doctor Endpoints

- `POST /api/doctors/register` - Register a new doctor.
- `POST /api/doctors/login` - Doctor login.
- `GET /api/doctors/:id` - Retrieve a doctor profile.
- `PUT /api/doctors/:id` - Update doctor profile and availability.

### Appointment Endpoints

- `POST /api/appointments` - Create an appointment request.
- `GET /api/appointments/patient/:patientId` - List patient’s appointments.
- `GET /api/appointments/doctor/:doctorId` - List doctor’s appointments.
- `PUT /api/appointments/:id/accept` - Accept appointment request.
- `PUT /api/appointments/:id/reject` - Reject appointment request.
- `GET /api/appointments/:id` - Get appointment details.

### Administrator Endpoints

- `GET /api/admin/doctors/pending` - Get pending doctor registrations.
- `PUT /api/admin/doctors/:id/approve` - Approve doctor account.
- `PUT /api/admin/doctors/:id/reject` - Reject doctor account.
- `DELETE /api/admin/users/:id` - Delete user account.

## 🔒 Authentication and Security

**- Passwords** are securely hashed before storage.
**- Authentication** uses JSON Web Tokens (JWT) for session management.
- Protected routes require valid tokens for doctors and administrators.
**- Environment variables** store sensitive configuration securely.

## 📊Architecture

The application follows a modular service oriented architecture with separation of concerns between client side and server side:

```
hospital-management-web/
├── frontend/                    # React.js client
│   ├── public/                  # Static assets
│   └── src/
│       ├── components/          # Reusable UI components
│       ├── pages/               # Route pages
│       ├── services/            # API calls
│       ├── context/             # State management
│       └── index.js             # Entry point
└── backend/                     # Node.js server
    ├── src/
    │   ├── controllers/         # Request handlers
    │   ├── models/              # Database schemas
    │   ├── routes/              # API routes
    │   ├── middleware/          # Authentication and validation
    │   └── server.js            # Entry point
    └── config/                  # Configuration
```
## 🔍 Features In Detail

### Appointment Booking Flow
- Patients request appointments with doctors based on available time slots.
- Requests are marked as pending until doctors accept or reject.
- Accepted requests become confirmed and appear on both dashboards.
- Rejected requests notify patients automatically.

### Doctor Availability
- Doctors can define and modify available slots.
- The system ensures no double-booking of confirmed slots.

### Data Persistence
- Patient profiles and medical history persist in MongoDB.
- Returning patients can log in using saved credentials to access past data.

### Notifications
- Real-time UI notifications for appointment updates.
- Optional integration for email notifications and reminders.

## ✅ Validation and Error Handling
- Client-side and server-side validation ensures data consistency.
- Proper error messages and HTTP codes for clear debugging.
- Validation includes required fields, email formats, and future appointment times.


## 👨‍💻Developers

- **-Renamgi Prasanth** - Led the end-to-end design and development, managing both frontend and backend functionalities, database integration, and deployment.  
- **-Rakesh** - Assisted in development and contributed to enhancing system functionality and performance.

---

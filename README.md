# MediConnect - Online Healthcare Appointment & Pharmacy System

A comprehensive MERN stack healthcare platform for managing appointments, doctor-patient relationships, and pharmacy services.

## Features

### For Patients
- 🔍 Search and find doctors by specialization
- 📅 Book appointments with doctors
- 💊 Order medicines from pharmacy
- 📧 Email confirmations for accepted appointments
- 📱 View appointment history

### For Doctors
- 👥 Manage patient relationships (Accept/Reject)
- 🔔 Real-time notifications for new appointments
- 📊 Dashboard with patient statistics
- 🕐 Set weekly working hours
- 📧 Email notifications for new appointment requests

### For Pharmacists
- 💊 Manage medicine inventory
- 📦 Process orders
- 📊 View sales statistics

## Tech Stack

**Frontend:**
- React 18
- React Router
- Axios
- CSS3

**Backend:**
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT Authentication
- Nodemailer (Email service)
- Bcrypt (Password hashing)

## Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- Gmail account (for email notifications)

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file:
```env
MONGO_URI=mongodb://localhost:27017/mediconnect
JWT_SECRET=your-secret-key
PORT=5000
EMAIL_SERVICE=gmail
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password
```

4. Seed the database (optional):
```bash
node seedDoctors.js
node seedMedicines.js
node seedDoctorPatients.js
```

5. Start the server:
```bash
npm start
```

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open http://localhost:5173 in your browser

## Email Configuration

For Gmail:
1. Enable 2-Step Verification on your Google Account
2. Go to https://myaccount.google.com/apppasswords
3. Generate an App Password for "Mail"
4. Use that password in `EMAIL_PASSWORD` in `.env`

For testing, you can use [Mailtrap](https://mailtrap.io)

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/doctor/register` - Register doctor
- `POST /api/auth/doctor/login` - Doctor login

### Appointments
- `POST /api/patient/appointments` - Book appointment
- `GET /api/appointments` - Get user appointments

### Doctor Dashboard
- `GET /api/doctor/patients` - Get doctor's patients
- `PATCH /api/doctor/patients/:id/accept` - Accept patient
- `PATCH /api/doctor/patients/:id/reject` - Reject patient
- `GET /api/doctor/weekly-schedule` - Get weekly schedule
- `PUT /api/doctor/weekly-schedule` - Update weekly schedule

### Notifications
- `GET /api/notifications` - Get notifications
- `GET /api/notifications/unread-count` - Get unread count
- `PATCH /api/notifications/mark-all-read` - Mark all as read

### Pharmacy
- `GET /api/medicines` - Get all medicines
- `POST /api/pharmacy/orders` - Place order

## Project Structure

```
mediconnect-main/
├── backend/
│   ├── models/           # Mongoose models
│   ├── routes/           # API routes
│   ├── middleware/       # Auth middleware
│   ├── services/         # Email service
│   ├── seed*.js          # Database seeding scripts
│   └── server.js         # Express server
├── frontend/
│   ├── src/
│   │   ├── components/   # React components
│   │   ├── pages/        # Page components
│   │   ├── context/      # React context
│   │   └── App.jsx       # Main app component
│   └── index.html
└── README.md
```

## Key Features Implementation

### Notification System
- Real-time polling (30-second intervals)
- In-app notifications for doctors
- Email notifications for both doctors and patients
- Notification badge with unread count

### Doctor-Patient Workflow
1. Patient books appointment
2. Doctor receives notification
3. Patient appears in doctor's dashboard with "new" status
4. Doctor accepts/rejects patient
5. Patient receives email confirmation

### Weekly Schedule Management
- Doctors can set working hours for each day
- Toggle availability for specific days
- Save and update schedule

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License.

## Contact

For questions or support, please open an issue in the repository.

## Acknowledgments

- Built with MERN stack
- Email service powered by Nodemailer
- UI inspired by modern healthcare platforms

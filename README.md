# 🩺 MedCo — Next-Gen Full-Stack Telehealth & Doctor Consultation Platform

<p align="left">
  <img src="https://img.shields.io/badge/next.js-%23000000.svg?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB" alt="React" />
  <img src="https://img.shields.io/badge/node.js-%23339933.svg?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="TailwindCSS" />
  <img src="https://img.shields.io/badge/ZegoCloud-WebRTC-blueviolet.svg?style=for-the-badge&logo=webrtc&logoColor=white" alt="ZegoCloud" />
  <img src="https://img.shields.io/badge/Razorpay-Payments-blue.svg?style=for-the-badge&logo=razorpay&logoColor=white" alt="Razorpay" />
</p>

MedCo is a state-of-the-art, full-stack telehealth and doctor consultation application. Built using a modern technical stack—**Next.js 15 (App Router)** on the frontend and **Node.js/Express** on the backend—MedCo enables patients to easily discover specialists, book consultation slots, pay securely, and attend high-fidelity video/voice consultations directly in the browser. 

---

## 🏗️ Architecture & System Design

MedCo is designed as a decoupled full-stack application with web clients communicating with a stateless JSON API. The application delegates complex multimedia operations (WebRTC streaming) and payments (PCI-DSS compliance) to best-in-class third-party services.

```mermaid
graph TD
    classDef client fill:#38bdf8,stroke:#0369a1,stroke-width:2px,color:#fff;
    classDef server fill:#a78bfa,stroke:#6d28d9,stroke-width:2px,color:#fff;
    classDef db fill:#34d399,stroke:#047857,stroke-width:2px,color:#fff;
    classDef ext fill:#fb923c,stroke:#c2410c,stroke-width:2px,color:#fff;

    P["Patient Client (Next.js 15)"]:::client
    D["Doctor Dashboard (Next.js 15)"]:::client
    B["Express Backend API (Node.js)"]:::server
    DB[("MongoDB (Mongoose ODM)")]:::db
    
    G["Google OAuth (Passport.js)"]:::ext
    R["Razorpay Payment Gateway"]:::ext
    Z["ZegoCloud Media Server"]:::ext

    P -->|1. Search, Book & Pay| B
    D -->|Set availability & write notes| B
    B <-->|CRUD Operations| DB
    
    P -->|Auth Request| G
    D -->|Auth Request| G
    G -->|Callback Redirect & Token| B
    
    P -->|Initiate Checkout| R
    B -->|Create Order & Verify Signature| R
    
    P -->|Join WebRTC Session| Z
    D -->|Join WebRTC Session| Z
```

### Key Technical Patterns
* **Stateless JWT Authentication**: Secure sessions are stored in local storage and verified via express middlewares. The frontend syncs session state across pages utilizing a persistent **Zustand store** (`authStore`).
* **Conflict-Free Appointment Scheduling**: Handled at both the schema level (via a MongoDB compound unique index) and database validation queries to prevent overlapping reservations.
* **On-the-Fly WebRTC Room Orchestration**: Automatic generation of room credentials mapped to specific appointments, establishing secure peer-to-peer tunnels using **ZegoCloud**.

---

## 📂 Project Structure

```
MedCo/
├── backend/                  # Node.js/Express REST API
│   ├── config/               # Authentication & passport strategies configuration
│   ├── middleware/           # Express security, auth, validator, & response formatting middlewares
│   ├── modal/                # MongoDB (Mongoose) schema models
│   ├── routes/               # API endpoints (Auth, Doctor, Patient, Appointment, Payment)
│   ├── utils/                # Date and age helper utilities
│   ├── server.js             # Express application root entrypoint
│   └── package.json          # Backend npm configuration & scripts
│
├── frontend/                 # Next.js 15 App Router Frontend client
│   ├── public/               # Static assets & icons
│   └── src/
│       ├── app/              # Page layouts, route groups, and page components
│       ├── components/       # Shadcn UI primitives and modular UI sections
│       │   ├── auth/         # Login & Registration widgets
│       │   ├── BookingSteps/ # Appointment booking step wizard
│       │   ├── call/         # ZegoCloud WebRTC Call component
│       │   └── landing/      # Home sections (FAQ, Testimonials, Hero, Header, Footer)
│       ├── lib/              # Types, constants, and theme utilities
│       ├── service/          # API HTTP abstraction client
│       └── store/            # Client state stores (Auth, Doctor, Appointment)
│
└── start-dev.bat             # Multi-process Windows batch script for local development
```

---

## ⚡ Core Technical Features

### 🔐 Multi-Role JWT & Google OAuth Authenticator
* Dedicated authentication portals for both Patients and Doctors.
* Powered by **Passport.js (Google Strategy)** for single sign-on redirects.
* Credentials are cryptographically secured using `bcryptjs` (Windows-compatible hashing).

### 🔍 Dynamic Doctor Discovery Engine
* Scalable search API with multi-field regex filters (`name`, `specialization`, `hospitalInfo.name`).
* Advanced querying parameter validations for specialty categories, cities, fee ranges, and sorting logic (fees, experience, date).
* Full paginated search query support to maintain low-latency database responses.

### 📅 Doctor Availability & Conflict-Resolution Engine
* Flexible doctor configuration with custom start dates, end dates, slot duration parameters, and weekday exclusion filters.
* **Double-Booking Prevention**: Enforced via a Mongo compound unique key on `doctorId + date + slotStartIso`. Attempting to reserve an occupied slot will trigger a database level exception.

### 💳 PCI-Compliant Razorpay Billing Flow
* Fully integrated checkout flow. Orders are instantiated on the backend with automated conversion to paise (INR).
* **Payment Signature Verification**: Backend validates signatures using `crypto` HMAC-SHA256 tokens matching `razorpay_order_id | razorpay_payment_id` prior to confirming appointment slots.

### 🎥 Embedded 1-on-1 Telehealth Rooms
* Browser-embedded WebRTC voice and video streams powered by `@zegocloud/zego-uikit-prebuilt`.
* Features integrated text chats, screen sharing, participants listings, network quality status, and automatic call cleanup callbacks on disconnect.

---

## 🗄️ Database Schemas & Data Model

### `Doctor` Model
Holds clinical qualifications, onboarding verification, and availability presets.
```javascript
const doctorSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true, unique: true },
  password: { type: String },
  googleId: { type: String, unique: true, sparse: true },
  profileImage: { type: String, default: '' },
  specialization: { type: String, enum: [...] },
  category: [{ type: String, enum: [...] }],
  qualification: { type: String },
  experience: { type: Number },
  about: { type: String },
  fees: { type: Number },
  hospitalInfo: { name: String, address: String, city: String },
  availabilityRange: {
    startDate: { type: String },
    endDate: { type: String },
    excludedWeekdays: { type: [Number], default: [] }
  },
  dailyTimeRanges: [{ start: String, end: String }],
  slotDurationMinutes: { type: Number, default: 30 },
  isVerified: { type: Boolean, default: false },
  isActive: { type: Boolean, default: true }
});
```

### `Patient` Model
Stores medical details and automatically computes demographic metrics.
```javascript
const patientSchema = new mongoose.Schema({
  name: { type: String, required: true },
  email: { type: String, required: true, unique: true },
  password: { type: String },
  googleId: { type: String, unique: true, sparse: true },
  profileImage: { type: String, default: '' },
  phone: { type: String },
  dob: { type: Date },
  age: { type: Number },
  gender: { type: String, enum: ['male', 'female', 'other'] },
  bloodGroup: { type: String, enum: [...] },
  emergencyContact: { name: String, phone: String, relationship: String },
  medicalHistory: { allergies: String, currentMedications: String, chronicConditions: String },
  isVerified: { type: Boolean, default: false },
  isActive: { type: Boolean, default: true }
}, { timestamps: true });

// Pre-save hook: automatically computes and syncs patient age on DOB update
patientSchema.pre('save', function(next) {
  if (this.dob && this.isModified('dob')) {
    this.age = computeAgeFromDob(this.dob);
  }
  next();
});
```

### `Appointment` Model
Ensures data consistency and prevents booking collisions.
```javascript
const appointmentSchema = new mongoose.Schema({
  doctorId: { type: mongoose.Schema.Types.ObjectId, ref: "Doctor", required: true },
  patientId: { type: mongoose.Schema.Types.ObjectId, ref: "Patient", required: true },
  date: { type: Date, required: true },
  slotStartIso: { type: String, required: true },
  slotEndIso: { type: String, required: true },
  consultationType: { type: String, enum: ['Video Consultation', 'Voice Call'], default: 'Video Consultation' },
  status: { type: String, enum: ['Scheduled', 'Completed', 'Cancelled', 'In Progress'], default: 'Scheduled' },
  symptoms: { type: String, default: '' },
  zegoRoomId: { type: String, default: '' },
  prescription: { type: String, default: '' },
  notes: { type: String, default: '' },
  consultationFees: { type: Number, required: true },
  platformFees: { type: Number, required: true },
  totalAmount: { type: Number, required: true },
  paymentStatus: { type: String, enum: ['Pending', 'Paid', 'refunded'], default: 'Pending' },
  payoutStatus: { type: String, enum: ['Pending', 'Paid', 'Cancelled'], default: 'Pending' },
  payoutDate: { type: Date },
  paymentMethod: { type: String, default: 'Online' },
  razorpayOrderId: { type: String },
  razorpayPaymentId: { type: String },
  razorpaySignature: { type: String },
  paymentDate: { type: Date }
}, { timestamps: true });

// ENFORCES SLOT LOCKING AT THE DATABASE LEVEL
appointmentSchema.index({ doctorId: 1, date: 1, slotStartIso: 1 }, { unique: true });
```

---

## 🛠️ Configuration & Setup

### Prerequisites
* **Node.js** (v18 or higher)
* **MongoDB** (Local Community Edition or Atlas Cloud Database)
* **Razorpay Developer Account** (API credentials)
* **ZegoCloud Console Account** (Server secrets & App ID)
* **Google Developer Console Project** (OAuth ID & Secret keys)

### Environment Files Configuration

#### 1. Backend Environment Setup (`backend/.env`)
Create a file named `.env` in the `backend/` folder:
```env
# Server Runtime
PORT=8000
NODE_ENV=development

# Database Uri
MONGO_URI=mongodb://localhost:27017/doctor-consultation

# Stateless Session Key
JWT_SECRET=generate-a-strong-random-key-here

# CORS Policies (comma separated)
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001
FRONTEND_URL=http://localhost:3000

# Google SSO OAuth Credentials
GOOGLE_CLIENT_ID=your-google-oauth-client-id
GOOGLE_CLIENT_SECRET=your-google-oauth-client-secret
GOOGLE_CALLBACK_URL=http://localhost:8000/api/auth/google/callback

# Razorpay Sandbox Keys
RAZORPAY_KEY_ID=rzp_test_your_key_id
RAZORPAY_KEY_SECRET=your_razorpay_secret_key
```

#### 2. Frontend Environment Setup (`frontend/.env.local`)
Create a file named `.env.local` in the `frontend/` folder:
```env
# Backend API Integration Endpoint
NEXT_PUBLIC_API_URL=http://localhost:8000/api

# ZegoCloud WebRTC Keys
NEXT_PUBLIC_ZEGOCLOUD_APP_ID=1234567890
NEXT_PUBLIC_ZEGOCLOUD_SERVER_SECRET=your_zegocloud_server_secret
```

---

## 🚀 Running the Platform

### Option A: The Windows Batch Script Launcher (Recommended)
Double-click `start-dev.bat` in the project root directory. This script performs the following tasks:
1. Opens a command terminal running the Backend development server on port `8000`.
2. Opens a command terminal running the Next.js development server on port `3000`.
3. Verifies both endpoints are listening.

### Option B: Manual Execution
To spin up the instances manually, open two independent terminals and run:

**Terminal 1 (Backend):**
```bash
cd backend
npm install
npm run dev
```

**Terminal 2 (Frontend):**
```bash
cd frontend
npm install
npm run dev
```

---

## 📖 API Endpoint Documentation

The Backend exposes endpoints wrapped in clean, custom response helpers:

| Endpoint Route | HTTP Method | Auth Role | Description |
|---|---|---|---|
| **`/health`** | GET | Public | Database & API status response |
| **`/api/auth/doctor/register`** | POST | Public | Register new doctor account |
| **`/api/auth/doctor/login`** | POST | Public | Authenticate doctor (returns token) |
| **`/api/auth/patient/register`** | POST | Public | Register new patient account |
| **`/api/auth/patient/login`** | POST | Public | Authenticate patient (returns token) |
| **`/api/auth/google`** | GET | Public | Initializes Google SSO Consent flow |
| **`/api/doctor/list`** | GET | Public | Query filtered/sorted doctor listings |
| **`/api/doctor/me`** | GET | Doctor | Retrieve authenticated doctor profile |
| **`/api/doctor/onboarding/update`** | PUT | Doctor | Complete clinic & availability schedule |
| **`/api/doctor/dashboard`** | GET | Doctor | Retrieve revenue metrics, appointments, KPIs |
| **`/api/patient/me`** | GET | Patient | Retrieve patient medical file & profile |
| **`/api/patient/onboarding/update`**| PUT | Patient | Update medical record details |
| **`/api/appointment/booked-slots/:dId/:date`**| GET | Public | Return already reserved slots for a date |
| **`/api/appointment/book`** | POST | Patient | Place a lock on a slot & schedule meeting |
| **`/api/appointment/join/:id`** | GET | Auth User | Join the consultation room |
| **`/api/appointment/end/:id`** | PUT | Auth User | Conclude call & submit prescriptions |
| **`/api/payment/create-order`** | POST | Patient | Create a checkout session (Razorpay Order) |
| **`/api/payment/verify-payment`** | POST | Patient | Verify signature & confirm slot reservation |

---

## 🛠️ Developer & Debugging Guidelines

### 💡 API Standard Response Middleware
The backend injects standard output helpers to make frontend deserialization consistent. Located at `backend/middleware/response.js`, these include:
* `res.ok(data, message, meta)`: Returns HTTP 200 with structured data.
* `res.created(data, message, meta)`: Returns HTTP 201.
* `res.badRequest(message, errors)`: Returns HTTP 400 with details.
* `res.unauthorized(message)`: Returns HTTP 401.
* `res.forbidden(message)`: Returns HTTP 403.
* `res.notFound(message)`: Returns HTTP 404.
* `res.serverError(message, errors)`: Returns HTTP 500.

> [!WARNING]
> **Catch-Block Syntax Warning**:
> In several catch blocks within `backend/routes/appointment.js` (e.g., lines 41, 80, 104, 189, etc.), there is a syntax anomaly where a comma is used instead of a dot (e.g., `res, serverError(...)`). While this syntax evaluates without syntax errors in Node.js, it will trigger a runtime `ReferenceError` during server errors because `serverError` is not defined in the global scope. Maintainers should patch these to `res.serverError(...)` when modifying appointment routes.

### 📌 Client State Management
* Avoid using local component states for shared flags (like authentication status). Always refer to `userAuthStore` inside `frontend/src/store/authStore.ts`.
* Next.js static asset routes are located under `frontend/public`. Keep path references relative (e.g. `/images/avatar.jpg`).

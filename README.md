# DentaStream — An Integrated Web Application for Clinical Workflow Automation

> A Next.js-powered dental clinic management platform that automates appointment scheduling, billing, patient records, and clinical workflows across patient, doctor, and admin portals.

---

## Project Information

| Field | Details |
|-------|---------|
| Subject | System Integration and Architecture (SIA) |
| Academic Year | 2025–2026 |
| Project Category | Web Development |
| Instructor | Ma'am Divine Grace Caabay |

### Members

* Nestor Jann C. Asag
* Darcy Jay T. Clerigo
* John Paul D. Macanas
* Lawrence F. Magnetico

---

## Project Description

DentaStream is a full-stack web application designed to streamline and automate the clinical workflows of a dental practice. The platform provides three dedicated portals — for patients, doctors, and administrators — each tailored to the specific needs of their role. Patients can request and track appointments, view and settle billing statements through integrated payment options including QR Ph, and manage their personal health profiles. Doctors gain a clear view of their chair schedules and assigned patients, while the admin portal serves as the command center for the entire clinic.

The system was built to eliminate the inefficiencies of manual, paper-based dental clinic operations — reducing scheduling conflicts, payment delays, and fragmented patient records. DentaStream integrates real-time appointment approval workflows, automated billing management, and report and analytics dashboards to give clinic administrators full operational visibility. The platform is deployed on Vercel and built with modern web technologies to ensure a fast, responsive, and accessible experience across all devices.

---

## Features

* **Multi-Portal Access** — Separate, role-based portals for Patients, Doctors, and Admins, each with a dedicated dashboard and feature set tailored to their responsibilities
* **Patient Appointment Requests** — Patients can submit appointment requests specifying their preferred date, time, and dental concern, which are then reviewed and scheduled by the admin
* **Admin Appointment Management** — Admins can view all appointments, review pending requests, approve or reject them, and assign a specific chair and time slot for scheduling
* **Doctor Chair Schedule** — Doctors have a dedicated view of their daily and upcoming chair assignments, giving them a clear picture of their patient schedule
* **Patient Billing & Payments** — Patients can view itemized billing statements and settle balances online through integrated payment options including QR Ph
* **Patient Medical Records & Profile** — Patients can maintain their personal profile including health information relevant to dental care
* **Doctor Patient List** — Doctors can view the list of patients assigned to them for reference during consultations and follow-ups
* **Admin Patient Management** — Admins can view and manage all registered patients on the platform
* **Admin Billing Management** — Admins have full visibility over all billing records across the clinic, enabling them to track payments and outstanding balances
* **Reports & Analytics** — Admins can access a comprehensive analytics dashboard with insights on appointments, billing, and clinic activity trends
* **Staff Management** — Admins can manage clinic staff accounts, roles, and access permissions from a centralized panel
* **Admin Settings** — Configurable platform settings accessible to admins for managing clinic-level preferences
* **Messaging Integration** — A messaging tab for patients that integrates with Facebook Messenger for direct communication with the clinic
* **Password Reset** — Secure self-service password reset flow for all users
* **Responsive Design** — Clean, professional UI optimized for both desktop and mobile access

---

## Technologies Used

* **Next.js** — React-based full-stack web framework powering both the frontend and backend API routes
* **React** — Component-based UI library for building the interactive user interfaces across all portals
* **Tailwind CSS** — Utility-first CSS framework for consistent and responsive styling
* **PostgreSQL** — Relational database for storing all clinic, patient, appointment, and billing data
* **Prisma** — ORM for type-safe database access and schema management
* **NextAuth.js** — Authentication library for handling user sessions, login, and role-based access control
* **QR Ph / Payment Integration** — QR code-based payment support for settling patient billing statements
* **Vercel** — Cloud deployment and hosting platform
* **Facebook Messenger** — Integrated as the messaging channel for patient-clinic communication

---

## Installation Guide

### Prerequisites

* Node.js 18+
* npm or yarn
* Git
* A PostgreSQL database instance

### Steps

1. Clone the repository

```bash
git clone https://github.com/johnpaulmacanas/PSU-DentBook.git
```

2. Navigate into the project folder

```bash
cd PSU-DentBook
```

3. Install dependencies

```bash
npm install
```

4. Create your environment file — copy the example below and save it as `.env` in the project root

```env
DATABASE_URL=your-postgresql-connection-string
NEXTAUTH_SECRET=your-nextauth-secret
NEXTAUTH_URL=http://localhost:3000
```

> Generate a `NEXTAUTH_SECRET` by running:
> ```bash
> openssl rand -base64 32
> ```

5. Run database migrations

```bash
npx prisma migrate dev
```

6. Seed the database (if a seed file is available)

```bash
npx prisma db seed
```

7. Start the development server

```bash
npm run dev
```

8. Open your browser and go to `http://localhost:3000`

---


## Screenshots

### Login Page
> Unified login page for patients, doctors, and admins to access their respective portals.

![Login Page](https://i.imgur.com/tCkEwjE.png)

### Password Reset
> Self-service password reset flow allowing users to securely recover their account access.

![Password Reset](https://i.imgur.com/dgLXLMB.png)

### Patient Portal — Dashboard
> Patient home screen showing an overview of upcoming appointments, billing summaries, and quick navigation to key features.

![Patient Dashboard](https://i.imgur.com/27ceTKI.png)

### Patient Portal — Appointments
> Patient view of all scheduled and past appointments, including status indicators and appointment details.

![Patient Appointments](https://i.imgur.com/eUXd5BP.png)

### Patient Portal — Request Appointment
> Form where patients submit a new appointment request by selecting their preferred date, time, and dental concern.

![Request Appointment](https://i.imgur.com/LDzH2C7.png)

### Patient Portal — Billings
> Patient billing page listing all outstanding and paid billing statements with itemized details.

![Patient Billings](https://i.imgur.com/PaHoyeB.png)

### Patient Portal — Paying a Bill
> The payment flow where a patient initiates payment for a selected billing statement.

![Pay Bill](https://i.imgur.com/XTJAXO5.png)

### Patient Portal — QR Ph Payment
> QR Ph-based payment screen where patients can scan a QR code to complete payment via their banking or e-wallet app.

![QR Ph Payment](https://i.imgur.com/ioPZeHk.png)

### Patient Portal — Profile
> Patient profile settings page for managing personal information and health details.

![Patient Profile](https://i.imgur.com/oVWx3OI.png)

### Patient Portal — Messaging
> Messaging tab that redirects patients to Facebook Messenger for direct communication with the clinic.

![Patient Messaging](https://i.imgur.com/tbNT3ve.png)

### Doctor Portal — Dashboard
> Doctor's home screen displaying an overview of today's schedule, assigned patients, and upcoming chair assignments.

![Doctor Dashboard](https://i.imgur.com/kpClEuy.png)

### Doctor Portal — Chair Schedule
> Dedicated schedule view showing the doctor's assigned dental chairs and patient appointments by date and time.

![Doctor Chair Schedule](https://i.imgur.com/lukwl1K.png)

### Doctor Portal — Patients
> List of patients currently assigned to the doctor, with access to relevant patient details.

![Doctor Patients](https://i.imgur.com/AfOm9PX.png)

### Admin Portal — Dashboard
> Platform-wide overview for admins showing key stats: total patients, doctors, appointments, and billing activity.

![Admin Dashboard](https://i.imgur.com/Pkyts97.png)

### Admin Portal — Appointments
> Full list of all clinic appointments across all doctors, with status tracking and management controls.

![Admin Appointments](https://i.imgur.com/gsgizct.png)

### Admin Portal — Pending Appointment Requests
> Queue of patient-submitted appointment requests awaiting admin review and scheduling.

![Pending Requests](https://i.imgur.com/WnH7PBB.png)

### Admin Portal — Approving & Scheduling a Request
> Admin workflow for reviewing a pending appointment request, approving it, and assigning a chair and time slot.

![Approve Appointment](https://i.imgur.com/3oNdBmG.png)

### Admin Portal — Patients
> Admin page listing all registered patients on the platform with their profile and account details.

![Admin Patients](https://i.imgur.com/4B1ggAA.png)

### Admin Portal — Billing
> Clinic-wide billing management page for tracking all patient billing records, payment statuses, and outstanding balances.

![Admin Billing](https://i.imgur.com/ob1K7Oi.png)

### Admin Portal — Reports & Analytics
> Analytics dashboard providing admins with visual reports on appointment trends, billing performance, and clinic activity.

![Reports and Analytics](https://i.imgur.com/FQYLwKR.png)

### Admin Portal — Staff Management
> Staff management page where admins can view, add, and manage clinic staff accounts and their roles.

![Staff Management](https://i.imgur.com/g4I15qJ.png)

### Admin Portal — Settings
> Platform settings panel for configuring clinic-level preferences and system options.

![Admin Settings](https://i.imgur.com/iJ0WBu9.png)

---

## Live Demo

* **Live URL:** https://dentastream01.vercel.app/

---

## Video Demonstration

* **Video Link:** https://drive.google.com/file/d/1M0QEdlEJu1r_WwlUvKuBO5Yd7MfoLnHu/view

---

## Future Improvements

* **Video / Tele-Consultation** — Integrate WebRTC-based video calling to allow doctors to conduct remote dental consultations for follow-ups and minor concerns
* **Automated Appointment Reminders** — Send SMS or email reminders to patients before their scheduled appointments to reduce no-shows
* **Electronic Health Records (EHR)** — Expand patient profiles to include full dental records, treatment history, X-ray uploads, and clinical notes per consultation
* **Mobile Application** — Develop a companion mobile app using Flutter or React Native for on-the-go access by patients and clinic staff
* **Cloudinary Media Storage** — Migrate uploaded images and patient documents to Cloudinary for persistent and scalable cloud storage
* **Push Notifications** — Real-time in-app and browser notifications for appointment approvals, billing updates, and new messages
* **Multi-branch Support** — Allow the platform to manage multiple clinic branches under a single admin account with branch-level reporting
* **Rating & Feedback System** — Enable patients to rate their experience and leave feedback after completed consultations
* **Inventory Management** — Track dental supplies and equipment inventory directly within the admin portal
* **Multi-language Support** — Add Filipino (Tagalog) language support to make the platform more accessible to a wider patient base

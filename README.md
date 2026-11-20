# HowToSell V2 — Sales Consultancy Lead Intake, Waitlist & CRM Backend API (`Howtosell_server_V2`)

A Node.js, Express, and MongoDB REST API for the **HowToSell V2** B2B sales consultancy platform, handling multi-step client qualification applications, automated tier-based waitlist opt-ins, transactional email notifications via **Nodemailer**, and role-protected admin CRM operations.

## Overview & Who It's For
**HowToSell Server V2** powers the backend workflow for B2B sales consultancy lead qualification and client management (`Howtosell_client`). Prospective clients submit structured qualification applications (company details, team size, investment tier, timeline, and core sales challenges). The API validates required fields, triggers confirmation and internal alert emails, manages waitlist opt-ins for early-stage applicants, and exposes authenticated admin endpoints for lead tracking.

## Tech Stack
- **Runtime & Framework:** Node.js (`>=20.0.0`), Express.js (`express`, `express-async-errors`)
- **Database & ODM:** MongoDB with Mongoose 8 (`mongoose`)
- **Transactional Email:** Nodemailer (`nodemailer`) with HTML confirmation, verification & password-reset templates
- **Security & Middleware:** PBKDF2 password encryption, bearer token authorization, CORS (`cors`), `dotenv`
- **Deployment:** Vercel Serverless (`vercel.json`)

## Project Structure
```text
Howtosell_server_V2/
├── src/
│   ├── configs/
│   │   └── dbConnection.js         # MongoDB connection setup
│   ├── controllers/
│   │   ├── admin.js                # Admin account management controllers
│   │   ├── auth.js                 # Admin login, token issue & logout controllers
│   │   └── user.js                 # Lead intake, waitlist opt-in & CRM update controllers
│   ├── helpers/
│   │   ├── confirmationEmail.js    # Applicant confirmation email dispatcher
│   │   ├── emailVerification.js    # Email format & deliverability helper
│   │   ├── forgotPassVerify.js     # Password recovery verification helper
│   │   ├── passwordEncrypt.js      # PBKDF2 password hashing utility
│   │   └── sendEmail.js            # Internal lead notification email helper
│   ├── middlewares/
│   │   ├── authorization.js        # Bearer token authentication guard
│   │   └── findSearchSortPage.js   # Generic search, filter, sort & pagination middleware
│   ├── models/
│   │   ├── admin.js                # Admin Mongoose model
│   │   ├── token.js                # Session token Mongoose model
│   │   └── user.js                 # Applicant / CRM lead Mongoose model
│   ├── routes/
│   │   ├── admin.js                # /api/admin routes
│   │   ├── auth.js                 # /api/auth routes
│   │   └── user.js                 # /api/user routes (create, list, update, waitlist)
│   └── errorHandler.js             # Express centralized error handler
├── index.js                        # Express app setup and route registration
├── POSTMAN_TEST.md                 # Postman verification guide & sample payloads
├── WAITLIST_CHANGES.md             # Waitlist data model and endpoint documentation
├── vercel.json                     # Vercel serverless routing configuration
├── .env.example                    # Environment variable template
├── LICENSE                         # MIT License
└── ROADMAP.md                      # Planned 25+ hour development roadmap
```

## Getting Started

### Prerequisites
- Node.js `>=20.0.0`
- MongoDB instance (local or MongoDB Atlas)

### Installation & Local Development
1. Clone the repository:
   ```bash
   git clone https://github.com/Umutplvn/Howtosell_server_V2.git
   cd Howtosell_server_V2
   ```
2. Copy the environment variable template:
   ```bash
   cp .env.example .env
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```

## Core API Endpoints
- `POST /api/user/create` — Submit a qualified client application (10 required fields)
- `POST /api/user/waitlist` — Opt in an existing applicant to the consultancy waitlist (`joinedWaitlist`, `waitlistJoinedAt`)
- `GET /api/user/list` — Retrieve paginated/filtered leads (Admin)
- `PUT /api/user/update/:userId` — Update lead connection status (`connected`, `connectedBy`) and CRM notes
- `POST /api/auth/login` — Authenticate admin user

## Planned Work & Roadmap
See [ROADMAP.md](./ROADMAP.md) for the 25+ hour backend engineering roadmap.

## License
Distributed under the **MIT License**. See [LICENSE](./LICENSE) for details.

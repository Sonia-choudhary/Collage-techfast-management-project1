# College TechFest Website

A team project for planning, organizing, and managing a college technical festival through a central website. The platform is intended to help students discover events, register individually or in teams, view schedules and announcements, and help organizers manage events, registrations, and festival information.

> **Project status:** Planning / development  
> **Repository:** `college-techfest-website`  
> **Suggested stack:** MERN (MongoDB, Express.js, React, Node.js)

---

## Table of Contents

- [1. Project Overview](#1-project-overview)
- [2. Objectives](#2-objectives)
- [3. Scope and Features](#3-scope-and-features)
- [4. User Roles](#4-user-roles)
- [5. Suggested Technology Stack](#5-suggested-technology-stack)
- [6. Project Planning: Phases, Tasks, and Activities](#6-project-planning-phases-tasks-and-activities)
- [7. Suggested Team Responsibilities](#7-suggested-team-responsibilities)
- [8. Application Workflow](#8-application-workflow)
- [9. Proposed File Structure](#9-proposed-file-structure)
- [10. Database Design](#10-database-design)
- [11. MongoDB Database Models](#11-mongodb-database-models)
- [12. Suggested API Endpoints](#12-suggested-api-endpoints)
- [13. Installation and Setup](#13-installation-and-setup)
- [14. Environment Variables](#14-environment-variables)
- [15. Development Workflow with Git](#15-development-workflow-with-git)
- [16. Testing and Quality Checklist](#16-testing-and-quality-checklist)
- [17. Deployment Plan](#17-deployment-plan)
- [18. Future Enhancements](#18-future-enhancements)
- [19. Contribution Guidelines](#19-contribution-guidelines)
- [20. License](#20-license)

---

## 1. Project Overview

**College TechFest Website** is a web-based platform for a college's technical festival. A typical fest involves multiple technical and non-technical events, student participants, teams, coordinators, schedules, venues, registrations, and announcements. Managing this information manually can become difficult.

This project aims to bring these activities into one place:

- Students can explore the fest and browse event details.
- Participants can create an account and register for events.
- Team-based events can collect team and member information.
- Organizers can create and update event information.
- Coordinators can view registrations and manage participant lists.
- Visitors can view the event schedule, venue information, FAQs, and announcements.

The repository can be developed as a team project using GitHub issues, branches, pull requests, code reviews, and milestone-based planning.

### Problem Statement

College festivals often share information through multiple channels, while registrations and participant lists may be maintained separately. This can lead to outdated information, duplicate entries, communication gaps, and additional work for organizers.

The website provides a centralized and consistent way to publish fest information and manage registrations.

---

## 2. Objectives

1. Provide a responsive and accessible website for the college fest.
2. Display event descriptions, rules, dates, venues, prizes, and coordinators.
3. Provide secure user registration and login.
4. Support individual and team-based event registrations.
5. Prevent duplicate registrations where applicable.
6. Give authorized organizers tools to manage events and registrations.
7. Publish announcements and schedule updates in one place.
8. Make the project easy for a student team to develop, test, and maintain.

---

## 3. Scope and Features

### Public website

- Home page with fest name, theme, dates, and highlights.
- About page describing the festival and organizing institution.
- Events page with categories and event cards.
- Event details page with rules, eligibility, timings, venue, and prizes.
- Schedule page.
- Sponsors and gallery sections.
- Contact information and FAQs.
- Responsive navigation and footer.

### Participant features

- Sign up, login, and logout.
- View and update basic profile details.
- Browse and search events.
- Register for an individual event.
- Create or join a team for team events (if enabled).
- View registration status and event details.
- Receive important announcements (in-app or email, depending on implementation).

### Organizer / administrator features

- Protected organizer dashboard.
- Create, edit, publish, and archive events.
- Set event capacity, registration deadlines, and team-size limits.
- View, filter, and export registrations.
- Update registration status when required.
- Publish announcements.
- Manage event coordinators and basic fest content.

### Suggested MVP (minimum viable product)

Build these first:

1. Home page and event listing.
2. Event details.
3. User sign-up and login.
4. Event registration.
5. Organizer login and event management.
6. Organizer view of registrations.
7. Responsive design and basic validation.

Team invitations, payment integration, certificates, QR check-in, and analytics can be added after the MVP.

---

## 4. User Roles

| Role | Permissions |
|---|---|
| Visitor | View public pages, events, schedules, and announcements |
| Participant | Visitor permissions plus profile and event registration |
| Event coordinator | View/manage assigned event information and registrations, according to permissions |
| Admin | Manage users, events, registrations, announcements, and fest content |

Do not rely on frontend role checks alone. Every protected backend endpoint must verify the user's identity and permissions.

---

## 5. Suggested Technology Stack

This README proposes the **MERN stack**. The team can replace individual technologies if the project has already selected a different stack.

| Layer | Suggested technology | Purpose |
|---|---|---|
| Frontend | React + Vite | Build the user interface |
| Styling | CSS / Tailwind CSS | Responsive layout and styling |
| Routing | React Router | Client-side page navigation |
| Backend | Node.js + Express.js | REST API and application logic |
| Database | MongoDB | Store users, events, registrations, and announcements |
| ODM | Mongoose | Define and validate MongoDB documents |
| Authentication | JWT + bcrypt | Login sessions and password hashing |
| API testing | Postman / Bruno | Test backend endpoints |
| Version control | Git + GitHub | Team collaboration and source control |
| Deployment | Vercel (frontend), Render/Railway (API), MongoDB Atlas (database) | Host the application |

Use maintained package versions and keep dependencies updated.

---

## 6. Project Planning: Phases, Tasks, and Activities

Use the following as a project checklist. Assign an owner and target date to each task in GitHub Projects or a project tracker.

### Phase 1 — Initiation and requirement gathering

- [ ] Confirm project objective and problem statement.
- [ ] Identify the target users and user roles.
- [ ] Meet the faculty guide / fest committee to gather requirements.
- [ ] List technical and non-technical events to be supported.
- [ ] Collect event details: name, description, rules, category, date, time, venue, capacity, fee (if any), and coordinator.
- [ ] Identify individual versus team events.
- [ ] Define the MVP and features for later releases.
- [ ] Record assumptions, constraints, and dependencies.
- [ ] Create GitHub repository and add project collaborators.
- [ ] Create initial README and project board.

**Deliverables:** Problem statement, requirements list, scope, repository, and initial project plan.

### Phase 2 — Analysis and system design

- [ ] Write functional requirements (what users can do).
- [ ] Write non-functional requirements (security, performance, accessibility, responsiveness).
- [ ] Create user stories and acceptance criteria.
- [ ] Draw use-case diagram.
- [ ] Draw application architecture diagram.
- [ ] Design database entities and relationships.
- [ ] Define API routes and request/response formats.
- [ ] Create wireframes for all major pages.
- [ ] Decide validation rules and error-handling conventions.
- [ ] Review the design with the team and faculty guide.

**Deliverables:** Requirements specification, wireframes, database design, API plan, and architecture.

### Phase 3 — UI/UX design

- [ ] Choose fest name, logo, theme, colors, and typography.
- [ ] Design desktop and mobile layouts.
- [ ] Design navigation, footer, and reusable components.
- [ ] Design home page.
- [ ] Design event listing and event detail pages.
- [ ] Design sign-up, login, and profile screens.
- [ ] Design registration flow and confirmation state.
- [ ] Design organizer dashboard and forms.
- [ ] Check contrast, keyboard navigation, labels, and readable text.
- [ ] Review designs with the team before implementation.

**Deliverables:** Approved page layouts, design system, and reusable UI component plan.

### Phase 4 — Repository and development setup

- [ ] Create frontend and backend folders.
- [ ] Initialize React with Vite.
- [ ] Initialize Node.js and Express.
- [ ] Configure environment variables.
- [ ] Connect backend to MongoDB.
- [ ] Add linting and formatting tools.
- [ ] Add a health-check endpoint.
- [ ] Configure CORS for the frontend origin.
- [ ] Add a `.gitignore` file.
- [ ] Create development branches and pull-request rules.

**Deliverables:** Running frontend, running API, database connection, and team development workflow.

### Phase 5 — Backend development

- [ ] Create User model and authentication endpoints.
- [ ] Hash passwords before saving them.
- [ ] Implement login and token verification.
- [ ] Implement role-based authorization middleware.
- [ ] Create Event model and event CRUD endpoints.
- [ ] Create Registration model and registration endpoints.
- [ ] Prevent duplicate registrations for the same participant and event.
- [ ] Validate team size and event capacity.
- [ ] Create Announcement model and endpoints.
- [ ] Add centralized error handling and request validation.
- [ ] Add pagination, filtering, and sorting where needed.
- [ ] Test endpoints using Postman or Bruno.

**Deliverables:** Documented and tested REST API.

### Phase 6 — Frontend development

- [ ] Build shared header, navigation, footer, and layout.
- [ ] Build home page.
- [ ] Build event listing with category filters.
- [ ] Build event details page.
- [ ] Build sign-up and login forms.
- [ ] Connect authentication to backend.
- [ ] Build participant profile page.
- [ ] Build event registration form.
- [ ] Build registration history/status page.
- [ ] Build organizer dashboard.
- [ ] Build event create/edit forms.
- [ ] Build registration management table.
- [ ] Add loading, empty, success, and error states.
- [ ] Make every page responsive.

**Deliverables:** Connected frontend with the agreed MVP features.

### Phase 7 — Integration

- [ ] Connect all frontend pages to the API.
- [ ] Verify authentication persistence and logout.
- [ ] Verify protected routes and role permissions.
- [ ] Verify registration and duplicate-registration handling.
- [ ] Verify event capacity and deadline handling.
- [ ] Verify organizer updates appear on public pages.
- [ ] Test API error messages and frontend feedback.
- [ ] Resolve integration conflicts and document API changes.

**Deliverables:** End-to-end working application.

### Phase 8 — Testing and quality assurance

- [ ] Test sign-up, login, logout, and invalid credentials.
- [ ] Test public event browsing and event details.
- [ ] Test successful and unsuccessful registrations.
- [ ] Test duplicate registration prevention.
- [ ] Test event capacity and registration deadline rules.
- [ ] Test team registration if implemented.
- [ ] Test unauthorized access to admin routes.
- [ ] Test forms with missing and invalid values.
- [ ] Test on mobile, tablet, and desktop screen sizes.
- [ ] Test keyboard navigation and form labels.
- [ ] Test API behavior for missing records and server errors.
- [ ] Fix bugs and run regression tests.
- [ ] Ask a small group of students to perform user acceptance testing.

**Deliverables:** Test checklist, bug list, and release candidate.

### Phase 9 — Deployment and launch

- [ ] Create production database in MongoDB Atlas.
- [ ] Configure production environment variables.
- [ ] Deploy backend API.
- [ ] Deploy frontend.
- [ ] Configure frontend API base URL and CORS.
- [ ] Configure domain and HTTPS if available.
- [ ] Create initial admin account securely.
- [ ] Add real event data and verify it.
- [ ] Test production registration flow.
- [ ] Check logs, backups, and error reporting.
- [ ] Obtain approval from the fest committee before public launch.

**Deliverables:** Live website and deployment notes.

### Phase 10 — Maintenance and post-fest activities

- [ ] Monitor errors and registration issues during the fest.
- [ ] Update schedules and announcements when approved.
- [ ] Support coordinators with participant lists.
- [ ] Back up required data.
- [ ] Archive completed events.
- [ ] Collect feedback from participants and organizers.
- [ ] Prepare project report and presentation.
- [ ] Document lessons learned and future improvements.

**Deliverables:** Maintenance log, feedback summary, and final project report.

### Suggested milestone plan

| Milestone | Target period (example) | Completion criteria |
|---|---|---|
| M1: Requirements approved | Week 1 | Scope, user stories, and MVP agreed |
| M2: Design completed | Week 2 | Wireframes, database, and API plan reviewed |
| M3: Foundation ready | Week 3 | Frontend, backend, and database run locally |
| M4: Core features ready | Weeks 4–5 | Authentication, events, and registrations work |
| M5: Integration complete | Week 6 | Frontend and backend connected |
| M6: Testing complete | Week 7 | Critical bugs fixed and UAT completed |
| M7: Launch ready | Week 8 | Production deployment verified |

This is an example timeline, not a fixed deadline. Adjust it to the fest date, team size, and course schedule.

---

## 7. Suggested Team Responsibilities

Adapt these roles to the number of team members. One person may handle more than one responsibility.

| Role | Main responsibilities |
|---|---|
| Project lead | Planning, task allocation, meetings, progress tracking, and final integration |
| UI/UX designer | Wireframes, visual design, responsive behavior, and usability |
| Frontend developer(s) | React pages, components, forms, routing, and API integration |
| Backend developer(s) | Express API, authentication, authorization, validation, and business logic |
| Database lead | Data models, indexes, database setup, and backup planning |
| QA / tester | Test cases, bug reports, regression testing, and acceptance testing |
| Documentation / deployment lead | README, API documentation, setup guide, deployment, and project report |

### Team meeting routine

- Hold a short progress meeting once or twice a week.
- Each member shares completed work, next tasks, and blockers.
- Keep tasks in GitHub Issues or Projects.
- Record important decisions in the repository.
- Review pull requests before merging into the main branch.

---

## 8. Application Workflow

### Participant workflow

1. Visitor opens the website.
2. Visitor browses fest information and available events.
3. Participant creates an account or logs in.
4. Participant opens an event detail page.
5. Participant submits the registration form.
6. Backend validates the user, event, deadline, capacity, and duplicate-registration rules.
7. Registration is stored in MongoDB.
8. Participant sees a confirmation and can view registration status.

### Organizer workflow

1. Organizer logs in using an authorized account.
2. Backend verifies identity and organizer permissions.
3. Organizer creates or updates an event.
4. Published event appears on the public website.
5. Organizer views registrations and filters the participant list.
6. Organizer updates registration status or publishes announcements.

### High-level architecture

```text
Participant / Organizer
          |
          v
     React Frontend
          |
       REST API
          |
          v
    Express + Node.js
       |        |
       v        v
   MongoDB   Auth / Validation
```

---

## 9. Proposed File Structure

The following is a suggested MERN monorepo structure. Add or remove files as the implementation evolves.

```text
college-techfest-website/
│
├── client/                         # React frontend
│   ├── public/
│   │   ├── images/
│   │   └── favicon.ico
│   │
│   ├── src/
│   │   ├── assets/                 # Images, icons, fonts
│   │   ├── components/             # Reusable UI components
│   │   │   ├── common/
│   │   │   ├── layout/
│   │   │   └── events/
│   │   ├── pages/                  # Route-level pages
│   │   │   ├── Home.jsx
│   │   │   ├── About.jsx
│   │   │   ├── Events.jsx
│   │   │   ├── EventDetails.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Profile.jsx
│   │   │   └── Dashboard.jsx
│   │   ├── context/                # Auth/global state
│   │   ├── hooks/                  # Custom React hooks
│   │   ├── services/               # API client and requests
│   │   ├── routes/                 # Frontend route definitions
│   │   ├── utils/                  # Helper functions
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
│
├── server/                         # Node.js / Express backend
│   ├── src/
│   │   ├── config/
│   │   │   └── db.js
│   │   ├── controllers/            # Request handlers
│   │   ├── middleware/             # Auth, roles, errors
│   │   ├── models/                 # Mongoose schemas
│   │   │   ├── User.js
│   │   │   ├── Event.js
│   │   │   ├── Registration.js
│   │   │   └── Announcement.js
│   │   ├── routes/                 # Express route definitions
│   │   ├── validators/             # Request validation
│   │   ├── services/               # Business logic
│   │   ├── utils/
│   │   └── app.js
│   ├── .env.example
│   ├── package.json
│   └── server.js
│
├── docs/                           # Project documentation
│   ├── requirements.md
│   ├── api-documentation.md
│   ├── database-design.md
│   ├── meeting-notes/
│   └── diagrams/
│
├── .gitignore
├── LICENSE
└── README.md
```

### Folder responsibilities

- `client/src/components`: reusable buttons, cards, navigation, forms, and event components.
- `client/src/pages`: full pages connected to frontend routes.
- `client/src/services`: API calls, keeping network logic out of UI components.
- `server/src/models`: MongoDB document structures and indexes.
- `server/src/controllers`: translate HTTP requests into application actions.
- `server/src/services`: reusable business rules, such as registration checks.
- `server/src/middleware`: authentication, role checks, and error handling.
- `docs`: diagrams, requirements, meeting notes, and API documentation.

---

## 10. Database Design

The sample implementation below uses MongoDB with Mongoose. It is a starting point for the MVP, not a complete production database.

### Main collections

| Collection | Purpose | Important fields |
|---|---|---|
| `users` | Participant and organizer accounts | name, email, passwordHash, role |
| `events` | Fest event information | title, description, category, date, venue, capacity |
| `registrations` | Participant registrations | user, event, status, teamName, teamMembers |
| `announcements` | Fest-wide or event-specific updates | title, message, event, createdBy |

### Relationships

- One user can have many registrations.
- One event can have many registrations.
- Each registration links one user to one event.
- An announcement may apply to the whole fest or a specific event.
- An event can be managed by an organizer/coordinator.

### Simplified relationship diagram

```text
USER 1 -------- * REGISTRATION * -------- 1 EVENT

USER 1 -------- * ANNOUNCEMENT (createdBy)

EVENT 1 ------- * ANNOUNCEMENT (optional event reference)
```

### Important database rules

- Email addresses must be unique.
- A user should not register for the same event more than once unless the event rules explicitly allow it.
- Event capacity and registration deadline must be checked on the backend.
- Passwords must be hashed; never store plain-text passwords.
- Use references (`ObjectId`) to connect users, events, and registrations.
- Validate all client-submitted values on the server.

---

## 11. MongoDB Database Models

The following code is a starter implementation for the `server/src/models/` folder. It assumes Node.js, Express, MongoDB, and Mongoose.

### 11.1 Install backend dependencies

From the `server` directory:

```bash
npm init -y
npm install express mongoose dotenv cors bcryptjs jsonwebtoken
npm install --save-dev nodemon
```

### 11.2 Database connection — `server/src/config/db.js`

```javascript
const mongoose = require("mongoose");

async function connectDB() {
  try {
    await mongoose.connect(process.env.MONGO_URI);
    console.log("MongoDB connected");
  } catch (error) {
    console.error("MongoDB connection failed:", error.message);
    process.exit(1);
  }
}

module.exports = connectDB;
```

### 11.3 User model — `server/src/models/User.js`

```javascript
const mongoose = require("mongoose");
const bcrypt = require("bcryptjs");

const userSchema = new mongoose.Schema(
  {
    name: {
      type: String,
      required: true,
      trim: true,
      maxlength: 80
    },
    email: {
      type: String,
      required: true,
      unique: true,
      lowercase: true,
      trim: true,
      index: true
    },
    passwordHash: {
      type: String,
      required: true,
      select: false
    },
    phone: {
      type: String,
      trim: true
    },
    college: {
      type: String,
      trim: true
    },
    role: {
      type: String,
      enum: ["participant", "coordinator", "admin"],
      default: "participant"
    }
  },
  { timestamps: true }
);

// Call this before saving a newly created/changed password.
userSchema.methods.setPassword = async function (plainPassword) {
  this.passwordHash = await bcrypt.hash(plainPassword, 12);
};

userSchema.methods.comparePassword = function (plainPassword) {
  return bcrypt.compare(plainPassword, this.passwordHash);
};

module.exports = mongoose.model("User", userSchema);
```

**Note:** The registration controller should call `user.setPassword(password)` before `user.save()`. When logging in, query with `.select("+passwordHash")` before calling `comparePassword`. Never return `passwordHash` in an API response.

### 11.4 Event model — `server/src/models/Event.js`

```javascript
const mongoose = require("mongoose");

const eventSchema = new mongoose.Schema(
  {
    title: {
      type: String,
      required: true,
      trim: true,
      maxlength: 120
    },
    slug: {
      type: String,
      required: true,
      unique: true,
      lowercase: true,
      trim: true
    },
    description: {
      type: String,
      required: true
    },
    category: {
      type: String,
      required: true,
      trim: true
    },
    eventType: {
      type: String,
      enum: ["individual", "team"],
      default: "individual"
    },
    date: {
      type: Date,
      required: true
    },
    registrationDeadline: {
      type: Date
    },
    venue: {
      type: String,
      required: true,
      trim: true
    },
    capacity: {
      type: Number,
      min: 1
    },
    minTeamSize: {
      type: Number,
      default: 1,
      min: 1
    },
    maxTeamSize: {
      type: Number,
      default: 1,
      min: 1
    },
    fee: {
      type: Number,
      default: 0,
      min: 0
    },
    rules: [{ type: String }],
    prizes: [{ type: String }],
    coordinator: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User"
    },
    status: {
      type: String,
      enum: ["draft", "published", "completed", "cancelled"],
      default: "draft"
    }
  },
  { timestamps: true }
);

module.exports = mongoose.model("Event", eventSchema);
```

### 11.5 Registration model — `server/src/models/Registration.js`

```javascript
const mongoose = require("mongoose");

const teamMemberSchema = new mongoose.Schema(
  {
    name: { type: String, required: true, trim: true },
    email: { type: String, trim: true, lowercase: true }
  },
  { _id: false }
);

const registrationSchema = new mongoose.Schema(
  {
    user: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User",
      required: true
    },
    event: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "Event",
      required: true
    },
    teamName: {
      type: String,
      trim: true
    },
    teamMembers: [teamMemberSchema],
    status: {
      type: String,
      enum: ["pending", "confirmed", "rejected", "cancelled"],
      default: "pending"
    }
  },
  { timestamps: true }
);

// Enforce one registration per user per event at database level.
registrationSchema.index({ user: 1, event: 1 }, { unique: true });

module.exports = mongoose.model("Registration", registrationSchema);
```

### 11.6 Announcement model — `server/src/models/Announcement.js`

```javascript
const mongoose = require("mongoose");

const announcementSchema = new mongoose.Schema(
  {
    title: {
      type: String,
      required: true,
      trim: true,
      maxlength: 150
    },
    message: {
      type: String,
      required: true
    },
    event: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "Event",
      default: null
    },
    createdBy: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User",
      required: true
    },
    published: {
      type: Boolean,
      default: false
    },
    publishAt: {
      type: Date,
      default: Date.now
    }
  },
  { timestamps: true }
);

module.exports = mongoose.model("Announcement", announcementSchema);
```

### 11.7 Example server entry point — `server/server.js`

```javascript
require("dotenv").config();

const app = require("./src/app");
const connectDB = require("./src/config/db");

const PORT = process.env.PORT || 5000;

async function startServer() {
  await connectDB();

  app.listen(PORT, () => {
    console.log(`API server running on port ${PORT}`);
  });
}

startServer();
```

### 11.8 Minimal Express app — `server/src/app.js`

```javascript
const express = require("express");
const cors = require("cors");

const app = express();

app.use(cors({
  origin: process.env.CLIENT_URL,
  credentials: true
}));
app.use(express.json());

app.get("/api/health", (req, res) => {
  res.json({ status: "ok", message: "TechFest API is running" });
});

// Mount route modules here as they are implemented.
// app.use("/api/auth", require("./routes/authRoutes"));
// app.use("/api/events", require("./routes/eventRoutes"));
// app.use("/api/registrations", require("./routes/registrationRoutes"));
// app.use("/api/announcements", require("./routes/announcementRoutes"));

module.exports = app;
```

### Database implementation notes

The models define the data shape; they do not implement all business rules. Build the controller/service layer to enforce:

1. Only authorized organizers can create, edit, or delete events.
2. Only published events should appear in public event listings.
3. Registrations must be rejected after the deadline.
4. Capacity must be checked safely on the backend. For high-concurrency registration, use an atomic update or transaction strategy rather than relying only on a frontend count.
5. Team size must satisfy the event's `minTeamSize` and `maxTeamSize`.
6. Catch MongoDB duplicate-key errors and return a clear `409 Conflict` response.
7. Validate IDs, dates, strings, and numeric fields.
8. Protect admin creation: do not allow public sign-up to choose the `admin` role.

For production, also consider rate limiting, secure cookie/token handling, audit logs, backups, and privacy requirements.

---

## 12. Suggested API Endpoints

Prefix: `/api`

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/auth/register` | Public | Create participant account |
| POST | `/auth/login` | Public | Log in |
| GET | `/auth/me` | Logged-in user | Get current user |
| GET | `/events` | Public | List published events |
| GET | `/events/:id` | Public | Get event details |
| POST | `/events` | Organizer/Admin | Create event |
| PATCH | `/events/:id` | Organizer/Admin | Update event |
| DELETE | `/events/:id` | Admin | Delete/archive event |
| POST | `/registrations` | Participant | Register for an event |
| GET | `/registrations/me` | Participant | View own registrations |
| GET | `/events/:id/registrations` | Assigned coordinator/Admin | View event registrations |
| PATCH | `/registrations/:id/status` | Organizer/Admin | Update registration status |
| GET | `/announcements` | Public | View published announcements |
| POST | `/announcements` | Organizer/Admin | Create announcement |
| PATCH | `/announcements/:id` | Organizer/Admin | Update announcement |

Use consistent HTTP status codes, validate request bodies, and return predictable JSON responses. Document exact request and response examples in `docs/api-documentation.md`.

---

## 13. Installation and Setup

### Prerequisites

Install:

- Node.js (current LTS version recommended)
- npm
- MongoDB locally or a MongoDB Atlas account
- Git
- A code editor such as Visual Studio Code

### 13.1 Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/college-techfest-website.git
cd college-techfest-website
```

Replace `YOUR-USERNAME` with the GitHub account or organization that owns the repository.

### 13.2 Start the backend

```bash
cd server
npm install
```

Create a `.env` file using the example below, then start the server:

```bash
npm run dev
```

Add these scripts to `server/package.json`:

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  }
}
```

### 13.3 Start the frontend

Open a second terminal:

```bash
cd client
npm install
npm run dev
```

Vite will print the local frontend URL, usually `http://localhost:5173`.

### 13.4 Verify the backend

Open:

```text
http://localhost:5000/api/health
```

Expected response:

```json
{
  "status": "ok",
  "message": "TechFest API is running"
}
```

The exact response depends on your implementation.

---

## 14. Environment Variables

Create `server/.env`:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/college_techfest
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
```

Create `client/.env`:

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

Add matching placeholder files named `.env.example` to the repository, but **never commit real `.env` files, database credentials, JWT secrets, or API keys**.

Generate a strong secret for `JWT_SECRET` and keep production secrets in the hosting provider's environment-variable settings.

---

## 15. Development Workflow with Git

Use a simple branch-based workflow:

- `main`: stable code suitable for release.
- `develop`: shared integration branch (optional for a small team).
- `feature/<short-name>`: new features.
- `fix/<short-name>`: bug fixes.
- `docs/<short-name>`: documentation updates.

### Example workflow

```bash
git checkout -b feature/event-listing
# Make and test your changes
git add .
git commit -m "feat: add event listing page"
git push -u origin feature/event-listing
```

Then open a pull request on GitHub, request a review, address feedback, and merge after checks pass.

### Suggested commit message format

- `feat: add event registration`
- `fix: prevent duplicate registrations`
- `docs: update installation instructions`
- `style: improve mobile navigation`
- `test: add authentication tests`
- `refactor: separate event service logic`

### Suggested GitHub Issues

Create one issue for each independently testable task. Include:

- Task description
- Expected result / acceptance criteria
- Assignee
- Priority
- Labels such as `frontend`, `backend`, `database`, `design`, `testing`, and `documentation`

---

## 16. Testing and Quality Checklist

Before marking a feature complete, verify:

- [ ] It meets its acceptance criteria.
- [ ] Inputs are validated on both frontend and backend where appropriate.
- [ ] Loading, empty, success, and failure states are handled.
- [ ] Protected actions check permissions on the backend.
- [ ] No secrets or personal data are exposed in logs or responses.
- [ ] The page works on mobile and desktop.
- [ ] Keyboard navigation and form labels are usable.
- [ ] Relevant tests pass.
- [ ] The pull request has been reviewed.
- [ ] Documentation is updated if behavior or setup changed.

Suggested test layers:

- **Unit tests:** validation and business rules.
- **API/integration tests:** authentication, event CRUD, and registration.
- **UI tests:** forms, navigation, and important user journeys.
- **Manual acceptance tests:** participant and organizer workflows.

---

## 17. Deployment Plan

A possible student-friendly deployment arrangement:

| Component | Example hosting |
|---|---|
| React frontend | Vercel or Netlify |
| Express backend | Render or Railway |
| MongoDB database | MongoDB Atlas |

Deployment checklist:

1. Create a production MongoDB database and restricted database user.
2. Configure production environment variables in the hosting dashboard.
3. Set the backend CORS origin to the deployed frontend domain.
4. Deploy the API and verify its health endpoint.
5. Set the frontend API base URL to the deployed API.
6. Deploy the frontend.
7. Test registration and organizer flows using production URLs.
8. Enable HTTPS and review database backups and access permissions.

Hosting providers and free-tier limits can change; confirm current terms before selecting a provider.

---

## 18. Future Enhancements

Once the MVP is stable, consider:

- Email verification and password reset.
- Email notifications for registration confirmations and schedule changes.
- Team creation, invitation links, and team leader management.
- QR-code tickets and on-site check-in.
- Certificate generation and download.
- Payment integration, if the fest charges registration fees.
- Waitlists for full events.
- Event feedback and ratings.
- Search, filters, and personalized recommendations.
- Admin analytics for registrations and attendance.
- Sponsor management and gallery CMS.
- Progressive Web App (PWA) support.

Implement payment handling and personal-data features only with appropriate security, consent, and institutional approval.

---

## 19. Contribution Guidelines

Contributions from team members are welcome.

1. Check existing GitHub Issues before starting work.
2. Discuss large changes with the project lead.
3. Create a feature or fix branch.
4. Keep changes focused and follow the existing code style.
5. Test your changes locally.
6. Update documentation when necessary.
7. Open a pull request with a clear description and screenshots for UI changes.
8. Request at least one team review before merging.

---

## 20. License

Add the license approved by your college or project team. If the project is intended to be open source, choose an appropriate license (for example, MIT) and add the corresponding `LICENSE` file. Do not claim a license until that file and the team's approval are in place.

---

## Project Note

This README describes a proposed implementation and planning baseline for `college-techfest-website`. Confirm the final feature list, technology stack, event rules, team assignments, and deployment choices with your project team and faculty guide. Update this document as the actual implementation changes.

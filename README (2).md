# 🎉 College TechFest Website

### Project Planning • Development Roadmap • Database Design

> **Repository:** `college-techfest-website`\
> **Project type:** Team-based college fest website\
> **Purpose:** Plan, design, build, test, and launch a central website
> for the college technical fest.

------------------------------------------------------------------------

## 📌 1. Project Overview

The College TechFest Website will act as the official online platform
for the college's technical fest. It will help students discover events,
view schedules, register for competitions and workshops, receive
announcements, and find important fest information.

The website will also provide an administrative area where authorized
organizers can manage events, registrations, participants, schedules,
announcements, and other fest-related information.

### Main goals

-   Present all fest information in one place.
-   Make event discovery and student registration simple.
-   Reduce manual registration and record-keeping.
-   Help organizers manage events and participants efficiently.
-   Provide a responsive experience on mobile, tablet, and desktop.
-   Keep participant information organized and accessible to authorized
    users.

### Proposed user roles

  -----------------------------------------------------------------------
  Role                                Responsibilities
  ----------------------------------- -----------------------------------
  Visitor                             Browse fest details, events,
                                      schedules, FAQs, and announcements

  Participant                         Create an account, register for
                                      events, and view registration
                                      status

  Event Coordinator                   Manage assigned events and review
                                      registrations

  Admin                               Manage users, events,
                                      registrations, schedules,
                                      announcements, and website content
  -----------------------------------------------------------------------

> **Planning note:** Confirm the final roles and permissions with the
> team before implementation. A small fest may not need a separate
> coordinator role.

------------------------------------------------------------------------

## ✨ 2. Proposed Website Features

### Public website

-   **Home page:** Fest name, theme, dates, venue, hero section, and key
    highlights.
-   **About page:** Fest introduction, objectives, college details, and
    organizing team.
-   **Events page:** List of technical and non-technical events with
    categories and filters.
-   **Event details:** Description, rules, eligibility, team size,
    venue, date, time, and registration deadline.
-   **Schedule page:** Day-wise event timetable.
-   **Announcements:** Important updates, changes, and notices.
-   **Gallery:** Photos and highlights from the fest.
-   **Sponsors:** Sponsor details and logos.
-   **FAQs and Contact:** Common questions, contact details, and support
    information.

### Participant features

-   Sign up, log in, and log out.
-   View and update basic profile information.
-   Browse available events.
-   Register for individual or team events.
-   View registration confirmation and registration history.
-   Cancel a registration when the event rules allow it.
-   View announcements and schedule updates.

### Admin features

-   Secure admin login and role-based access.
-   Create, edit, publish, unpublish, and delete events.
-   Set event capacity, eligibility, deadlines, and team-size limits.
-   View, search, filter, and export registrations.
-   Approve or reject registrations if the event requires approval.
-   Manage schedules, announcements, sponsors, and gallery items.
-   View basic dashboard statistics.
-   Maintain an activity/audit history for important admin actions.

------------------------------------------------------------------------

## 🧭 3. Project Scope and Deliverables

### Minimum viable product (MVP)

The first working release should include:

1.  Responsive home page and fest information pages.
2.  Event listing and event detail pages.
3.  Participant registration and login.
4.  Event registration with duplicate-registration protection.
5.  Participant dashboard showing registered events.
6.  Admin dashboard for event and registration management.
7.  Basic schedule and announcements.
8.  Database integration and deployment.

### Optional enhancements

-   QR-code based participant check-in.
-   Email confirmation and reminder notifications.
-   Payment integration for paid events.
-   Certificate generation and download.
-   Attendance tracking.
-   Live leaderboard or results.
-   Sponsor enquiry form.
-   Analytics dashboard.

Keep optional features outside the MVP unless the team has enough time
and resources.

### Final deliverables

-   Source code in this GitHub repository.
-   README and project documentation.
-   Database schema and migrations.
-   Tested and deployed website.
-   Admin usage instructions.
-   Final project demonstration and presentation.

------------------------------------------------------------------------

## 🗂️ 4. Suggested Repository File Structure

The following is a proposed structure for a full-stack application.
Adapt folder names to the framework selected by the team.

``` text
college-techfest-website/
│
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── package.json
├── package-lock.json
│
├── docs/
│   ├── project-plan.md
│   ├── requirements.md
│   ├── database-schema.md
│   ├── api-documentation.md
│   ├── ui-wireframes/
│   └── meeting-notes/
│
├── public/
│   ├── favicon.ico
│   ├── images/
│   │   ├── logo/
│   │   ├── banners/
│   │   ├── events/
│   │   ├── sponsors/
│   │   └── gallery/
│   └── fonts/
│
├── src/
│   ├── assets/
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── components/
│   │   ├── common/
│   │   ├── layout/
│   │   ├── events/
│   │   └── forms/
│   │
│   ├── pages/
│   │   ├── Home/
│   │   ├── About/
│   │   ├── Events/
│   │   ├── EventDetails/
│   │   ├── Schedule/
│   │   ├── Announcements/
│   │   ├── Gallery/
│   │   ├── Contact/
│   │   ├── Auth/
│   │   ├── ParticipantDashboard/
│   │   └── AdminDashboard/
│   │
│   ├── services/
│   │   ├── api/
│   │   ├── auth/
│   │   └── validation/
│   │
│   ├── hooks/
│   ├── context/
│   ├── routes/
│   ├── utils/
│   ├── styles/
│   └── main.js
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── validators/
│   ├── utils/
│   └── server.js
│
├── database/
│   ├── migrations/
│   ├── seeds/
│   └── schema.sql
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── end-to-end/
│
└── .github/
    ├── ISSUE_TEMPLATE/
    └── workflows/
```

### Folder responsibilities

  -----------------------------------------------------------------------
  Folder                              Purpose
  ----------------------------------- -----------------------------------
  `docs/`                             Requirements, plans, diagrams, API
                                      notes, and meeting records

  `public/`                           Static files served directly by the
                                      website

  `src/components/`                   Reusable interface elements

  `src/pages/`                        Full website pages or route-level
                                      views

  `src/services/`                     API calls, authentication helpers,
                                      and validation

  `server/controllers/`               Handles incoming requests and
                                      responses

  `server/models/`                    Database models and data access

  `server/routes/`                    API endpoint definitions

  `server/middleware/`                Authentication, authorization, and
                                      request processing

  `database/`                         SQL schema, migrations, and seed
                                      data

  `tests/`                            Automated tests

  `.github/`                          Issue templates and CI workflows
  -----------------------------------------------------------------------

> This is a suggested full-stack layout, not a requirement to use a
> particular framework. If the project uses a single backend framework
> or a different frontend setup, adjust it while keeping
> responsibilities clearly separated.

------------------------------------------------------------------------

## 🧱 5. Database Design

### Recommended database

A relational database such as **PostgreSQL** or **MySQL** is recommended
because users, events, registrations, teams, schedules, and
announcements have clear relationships.

The schema below is a starting design. Review it against the final event
rules before creating migrations.

### Entity relationship overview

``` text
USERS ─────────────< REGISTRATIONS >──────────── EVENTS
  │                       │                         │
  │                       └──────< TEAM_MEMBERS     │
  │                                                 │
  └──< ADMIN_ACTIVITY_LOGS                          │
                                                    │
EVENTS ─────────────< EVENT_SCHEDULES               │
                                                    │
USERS (created_by) ─────────────────────────────────┘

ANNOUNCEMENTS (created_by → USERS)
SPONSORS
GALLERY_ITEMS (uploaded_by → USERS)
```

### Table 1: `users`

Stores participant and administrator account information.

  -----------------------------------------------------------------------
  Column                  Type                    Rules / Description
  ----------------------- ----------------------- -----------------------
  `id`                    BIGINT                  Primary key

  `full_name`             VARCHAR(120)            Required

  `email`                 VARCHAR(255)            Required, unique

  `password_hash`         VARCHAR(255)            Required; never store
                                                  plain-text passwords

  `phone`                 VARCHAR(20)             Optional

  `college_name`          VARCHAR(180)            Optional

  `student_id`            VARCHAR(80)             Optional

  `role`                  VARCHAR(20)             `participant`,
                                                  `coordinator`, or
                                                  `admin`

  `created_at`            TIMESTAMP               Account creation time

  `updated_at`            TIMESTAMP               Last update time
  -----------------------------------------------------------------------

### Table 2: `events`

Stores all fest events and competitions.

  -------------------------------------------------------------------------
  Column                    Type                    Rules / Description
  ------------------------- ----------------------- -----------------------
  `id`                      BIGINT                  Primary key

  `title`                   VARCHAR(180)            Required

  `slug`                    VARCHAR(200)            Unique URL-friendly
                                                    identifier

  `description`             TEXT                    Event details

  `category`                VARCHAR(80)             Technical, cultural,
                                                    gaming, etc.

  `rules`                   TEXT                    Event rules and
                                                    instructions

  `venue`                   VARCHAR(180)            Event location

  `event_date`              DATE                    Event date

  `start_time`              TIME                    Start time

  `end_time`                TIME                    End time

  `registration_deadline`   TIMESTAMP               Last registration
                                                    date/time

  `capacity`                INT                     Maximum number of
                                                    registrations; nullable
                                                    if unlimited

  `min_team_size`           INT                     Minimum members;
                                                    default 1

  `max_team_size`           INT                     Maximum members;
                                                    default 1

  `status`                  VARCHAR(20)             `draft`, `published`,
                                                    or `cancelled`

  `created_by`              BIGINT                  Foreign key to
                                                    `users.id`

  `created_at`              TIMESTAMP               Creation time

  `updated_at`              TIMESTAMP               Last update time
  -------------------------------------------------------------------------

### Table 3: `registrations`

Connects participants to events. For team events, one registration
represents one team entry; the participant who creates it is the team
leader.

  -----------------------------------------------------------------------
  Column                  Type                    Rules / Description
  ----------------------- ----------------------- -----------------------
  `id`                    BIGINT                  Primary key

  `event_id`              BIGINT                  Foreign key to
                                                  `events.id`

  `user_id`               BIGINT                  Foreign key to
                                                  `users.id`; registering
                                                  user/team leader

  `registration_code`     VARCHAR(40)             Unique confirmation
                                                  code

  `team_name`             VARCHAR(120)            Optional; used for team
                                                  events

  `status`                VARCHAR(20)             `pending`, `confirmed`,
                                                  `rejected`, or
                                                  `cancelled`

  `registered_at`         TIMESTAMP               Registration time

  `updated_at`            TIMESTAMP               Last status update
  -----------------------------------------------------------------------

**Important constraints:** - Add a unique constraint on (`event_id`,
`user_id`) if one user can register only once per event. - Validate
event capacity inside a database transaction to prevent overbooking. -
Define whether capacity counts teams or individual participants. - Do
not allow registration after the deadline or for unpublished/cancelled
events.

### Table 4: `team_members`

Stores members belonging to a team registration.

  -----------------------------------------------------------------------
  Column                  Type                    Rules / Description
  ----------------------- ----------------------- -----------------------
  `id`                    BIGINT                  Primary key

  `registration_id`       BIGINT                  Foreign key to
                                                  `registrations.id`

  `user_id`               BIGINT                  Foreign key to
                                                  `users.id`, nullable if
                                                  external/non-account
                                                  members are allowed

  `member_name`           VARCHAR(120)            Name of the member

  `member_email`          VARCHAR(255)            Optional contact email

  `is_leader`             BOOLEAN                 Identifies the team
                                                  leader

  `created_at`            TIMESTAMP               Record creation time
  -----------------------------------------------------------------------

Add a rule to prevent the same user being added multiple times to one
team. Decide whether every team member must have an account.

### Table 5: `event_schedules`

Stores individual schedule entries for events.

  Column            Type           Rules / Description
  ----------------- -------------- ----------------------------
  `id`              BIGINT         Primary key
  `event_id`        BIGINT         Foreign key to `events.id`
  `schedule_date`   DATE           Schedule date
  `start_time`      TIME           Start time
  `end_time`        TIME           End time
  `venue`           VARCHAR(180)   Room or venue
  `notes`           TEXT           Optional instructions

### Table 6: `announcements`

Stores fest notices and updates.

  Column           Type           Rules / Description
  ---------------- -------------- -------------------------------------
  `id`             BIGINT         Primary key
  `title`          VARCHAR(180)   Required
  `content`        TEXT           Announcement content
  `priority`       VARCHAR(20)    `normal`, `important`, or `urgent`
  `is_published`   BOOLEAN        Controls public visibility
  `publish_at`     TIMESTAMP      Optional scheduled publication time
  `created_by`     BIGINT         Foreign key to `users.id`
  `created_at`     TIMESTAMP      Creation time

### Table 7: `sponsors`

Stores sponsor details displayed on the website.

  Column            Type           Rules / Description
  ----------------- -------------- ---------------------------
  `id`              BIGINT         Primary key
  `name`            VARCHAR(160)   Sponsor name
  `logo_url`        TEXT           Logo image path or URL
  `website_url`     TEXT           Optional website
  `sponsor_level`   VARCHAR(80)    Title, gold, silver, etc.
  `display_order`   INT            Controls display order
  `is_active`       BOOLEAN        Visibility status

### Table 8: `gallery_items`

Stores images or media references from the fest.

  Column           Type           Rules / Description
  ---------------- -------------- ---------------------------
  `id`             BIGINT         Primary key
  `title`          VARCHAR(160)   Image title
  `image_url`      TEXT           Stored file path or URL
  `caption`        TEXT           Optional caption
  `uploaded_by`    BIGINT         Foreign key to `users.id`
  `is_published`   BOOLEAN        Public visibility
  `created_at`     TIMESTAMP      Upload record time

### Table 9: `admin_activity_logs`

Records important administrative actions for accountability.

  Column          Type           Rules / Description
  --------------- -------------- ---------------------------
  `id`            BIGINT         Primary key
  `user_id`       BIGINT         Foreign key to `users.id`
  `action`        VARCHAR(120)   Example: `EVENT_UPDATED`
  `entity_type`   VARCHAR(80)    Example: `event`
  `entity_id`     BIGINT         ID of the affected record
  `details`       JSON / JSONB   Optional action details
  `created_at`    TIMESTAMP      Action time

### Database rules and best practices

-   Use primary keys and foreign keys for all related records.
-   Add indexes to frequently searched fields such as `email`, `slug`,
    `event_id`, `user_id`, `status`, and event dates.
-   Use unique constraints for email, event slug, registration code, and
    duplicate registration prevention.
-   Store passwords only as secure hashes using a suitable
    password-hashing algorithm.
-   Use transactions for registration, team creation, and capacity
    checks.
-   Use UTC for stored timestamps and display times in the fest's local
    timezone.
-   Use migrations so every team member can reproduce the same database
    structure.
-   Define retention and deletion rules for participant data after the
    fest.

------------------------------------------------------------------------

## 🔄 6. Complete Project Activities and Workflow

The project should be completed in phases. Each phase has tasks and a
clear output so the team can track progress.

### Phase 1 --- Team setup and requirement collection

**Activities** - Form the project team and assign a team lead. -
Identify the target users and their needs. - Meet fest organizers to
collect requirements. - Confirm fest name, theme, dates, venue, event
categories, and contact details. - List all required pages and
features. - Separate MVP features from optional enhancements. - Record
assumptions, dependencies, and constraints.

**Deliverables** - Project scope document. - Functional and
non-functional requirements. - Initial task list and team responsibility
chart.

### Phase 2 --- Planning and task management

**Activities** - Break the project into small tasks. - Estimate effort
and set deadlines. - Assign one owner to every task. - Identify
dependencies (for example, registration cannot be completed before the
event data model is agreed). - Create GitHub Issues for tasks and
bugs. - Create a GitHub Project board with `Backlog`, `To do`,
`In progress`, `Review`, and `Done`. - Hold short progress meetings and
update task status.

**Deliverables** - Project timeline. - GitHub Issues and Project
board. - Task ownership list.

### Phase 3 --- UI/UX design

**Activities** - Study other fest websites for design inspiration. -
Decide the color palette, typography, spacing, and visual theme. - Draw
low-fidelity wireframes for all major pages. - Design desktop and mobile
layouts. - Create reusable components such as navbar, footer, event
card, buttons, and forms. - Review designs with teammates and
organizers. - Check readability, accessibility, and navigation flow.

**Deliverables** - Approved wireframes or mockups. - Design system
(colors, fonts, spacing, components). - Page navigation map.

### Phase 4 --- Repository and development environment setup

**Activities** - Create the GitHub repository:
`college-techfest-website`. - Add this README and the initial folder
structure. - Select the frontend, backend, database, and hosting
platform. - Add `.gitignore` and `.env.example`. - Define branch naming
and commit message conventions. - Configure linting/formatting and basic
CI checks if applicable. - Ensure every developer can run the project
locally.

**Deliverables** - Working repository. - Development setup
instructions. - Shared coding and Git workflow.

### Phase 5 --- Database and backend development

**Activities** - Finalize the ER diagram and database schema. - Create
database migrations and seed data. - Build authentication and
authorization. - Implement user profile APIs. - Implement event
creation, listing, editing, and publishing APIs. - Implement
registration and team-member APIs. - Implement schedule, announcement,
sponsor, and gallery APIs. - Add server-side validation and consistent
error responses. - Add pagination, filtering, and search where
required. - Protect admin routes with role-based authorization.

**Deliverables** - Database migrations and seed data. - API endpoints. -
API documentation. - Backend tests.

### Phase 6 --- Frontend development

**Activities** - Build the shared layout, navigation, and footer. -
Develop the home and information pages. - Build event listing, filters,
and event detail pages. - Build sign-up, login, and profile pages. -
Build participant dashboard and registration flow. - Build schedule and
announcements pages. - Build admin dashboard and management screens. -
Connect frontend pages to backend APIs. - Add loading, empty, success,
and error states. - Make all pages responsive.

**Deliverables** - Complete participant-facing website. - Admin
interface. - Connected frontend and backend.

### Phase 7 --- Integration and testing

**Activities** - Test all pages on desktop and mobile screen sizes. -
Test sign-up, login, logout, and access permissions. - Test
registration, duplicate prevention, team-size rules, deadlines, and
capacity limits. - Test admin event and announcement management. - Test
invalid form inputs and API errors. - Check navigation links, images,
and page loading. - Run security checks for authentication,
authorization, and input validation. - Fix bugs and retest affected
features. - Ask a small group of students to try the website and provide
feedback.

**Deliverables** - Test cases and results. - Bug list with resolved
status. - Release candidate approved by the team.

### Phase 8 --- Deployment and launch

**Activities** - Choose hosting for the frontend and backend. -
Provision the production database. - Configure environment variables and
secrets securely. - Run production migrations and create the initial
admin account securely. - Configure HTTPS and domain settings. - Test
the deployed site and all production integrations. - Add real fest
content, events, schedules, and announcements. - Take a database backup
before launch. - Share the website with students and organizers.

**Deliverables** - Live website. - Production database. - Deployment
notes and backup plan.

### Phase 9 --- Maintenance and post-fest work

**Activities** - Monitor errors and user feedback during the fest. -
Publish schedule changes and urgent announcements. - Help participants
with registration issues. - Back up important data. - Archive event
results and gallery content. - Export required registration records for
organizers. - Review what worked and what should improve next time. -
Remove or anonymize personal data according to the agreed retention
policy.

**Deliverables** - Final project report. - Archived fest content. -
Lessons-learned document.

------------------------------------------------------------------------

## 🧪 7. Testing Checklist

Use this checklist before launch.

### Website and usability

-   [ ] All navigation links work.
-   [ ] Pages display correctly on mobile, tablet, and desktop.
-   [ ] Images have appropriate alternative text.
-   [ ] Forms show clear validation messages.
-   [ ] Loading, empty, and error states are handled.
-   [ ] Important information is easy to find.

### Authentication and permissions

-   [ ] Users can register and log in.
-   [ ] Invalid credentials are rejected.
-   [ ] Passwords are never stored in plain text.
-   [ ] Participants cannot access admin pages or APIs.
-   [ ] Admin routes require authentication and authorization.
-   [ ] Logout invalidates the session/token as designed.

### Event registration

-   [ ] Published events are visible to participants.
-   [ ] Draft and cancelled events cannot accept registrations.
-   [ ] Registration closes at the configured deadline.
-   [ ] Duplicate registrations are prevented.
-   [ ] Team-size limits are enforced.
-   [ ] Event capacity cannot be exceeded.
-   [ ] Participants can view their registration status.

### Admin and data

-   [ ] Admin can create and update events.
-   [ ] Admin can view and filter registrations.
-   [ ] Announcements can be published and unpublished.
-   [ ] Schedule updates appear correctly.
-   [ ] Important admin actions are logged.
-   [ ] Database backup and restore procedure is documented.

------------------------------------------------------------------------

## 🔐 8. Security, Privacy, and Reliability

-   Hash passwords with a modern password-hashing algorithm such as
    Argon2id or bcrypt.
-   Never commit `.env`, API keys, database passwords, or private
    credentials.
-   Validate and sanitize all user input on the server.
-   Use parameterized queries or a safe ORM to reduce SQL injection
    risk.
-   Enforce authorization on the backend, not only by hiding frontend
    buttons.
-   Apply rate limiting to login and other abuse-prone endpoints.
-   Use HTTPS in production.
-   Restrict uploaded file types and sizes; store uploads safely.
-   Collect only participant data that the fest genuinely needs.
-   Restrict access to registration exports and admin reports.
-   Define how long participant data will be retained and how it will be
    deleted.

------------------------------------------------------------------------

## 👥 9. Team Roles and Responsibilities

A team member may handle more than one role depending on team size.

  -----------------------------------------------------------------------
  Role                                Main responsibilities
  ----------------------------------- -----------------------------------
  Project Lead                        Planning, task assignment,
                                      meetings, progress tracking, final
                                      integration

  UI/UX Designer                      Wireframes, visual design,
                                      responsive layouts, usability

  Frontend Developer                  Pages, components, forms, API
                                      integration

  Backend Developer                   APIs, authentication, business
                                      logic, authorization

  Database Developer                  ER diagram, schema, migrations,
                                      constraints, backups

  QA / Tester                         Test cases, bug reporting,
                                      regression testing

  Documentation / Deployment Owner    README, API docs, setup guide,
                                      deployment and release notes
  -----------------------------------------------------------------------

### Team working rules

-   Assign a clear owner and due date to every task.
-   Keep the `main` branch stable.
-   Develop features in separate branches.
-   Use pull requests for merging changes.
-   Ask at least one teammate to review each pull request.
-   Do not commit generated files, secrets, or local configuration.
-   Update documentation when a feature or API changes.
-   Communicate blockers early rather than waiting until the deadline.

------------------------------------------------------------------------

## 🌿 10. Git and GitHub Workflow

### Suggested branches

  Branch                          Purpose
  ------------------------------- -------------------------------------------------
  `main`                          Stable, tested code
  `develop`                       Combined development work, if the team needs it
  `feature/homepage`              Homepage implementation
  `feature/authentication`        Login and registration
  `feature/event-management`      Event pages and admin management
  `fix/registration-validation`   Bug fixes

### Suggested workflow

1.  Pick an issue from the GitHub Project board.
2.  Create a branch from the agreed base branch.
3.  Implement only the task covered by that issue.
4.  Test the change locally.
5.  Commit with a clear message.
6.  Open a pull request and link the related issue.
7.  Request review from a teammate.
8.  Resolve feedback and merge after approval.
9.  Move the issue to `Done`.

### Commit message examples

``` text
feat: add event listing page
feat: implement participant login
fix: prevent duplicate event registration
docs: update database schema
test: add registration validation tests
```

------------------------------------------------------------------------

## 🗓️ 11. Suggested Development Timeline

A sample six-week plan is provided below. Adjust it to the actual fest
date, team size, and feature scope.

  -----------------------------------------------------------------------
  Week                    Focus                   Expected outcome
  ----------------------- ----------------------- -----------------------
  1                       Requirements, planning, Scope, designs, tasks,
                          wireframes, repository  project setup
                          setup                   

  2                       Database,               Database and core APIs
                          authentication, backend 
                          foundation              

  3                       Event management and    Event and registration
                          registration APIs       backend

  4                       Public pages and        Main participant
                          participant dashboard   experience

  5                       Admin dashboard,        Complete integrated
                          integration, and        application
                          testing                 

  6                       Bug fixes, deployment,  Live and tested website
                          content entry, launch   
  -----------------------------------------------------------------------

### Milestones

-   **M1:** Requirements and design approved.
-   **M2:** Database and authentication completed.
-   **M3:** Event browsing and registration working.
-   **M4:** Admin management completed.
-   **M5:** Testing and user review completed.
-   **M6:** Website deployed and ready for the fest.

------------------------------------------------------------------------

## ✅ 12. Initial GitHub Task Backlog

Create one GitHub Issue for each task below and assign an owner.

### Planning and design

-   [ ] Collect requirements from fest organizers.
-   [ ] Finalize MVP and optional features.
-   [ ] Prepare wireframes for all pages.
-   [ ] Finalize colors, fonts, and UI components.
-   [ ] Prepare ER diagram and API endpoint list.

### Project setup

-   [ ] Create repository folders and starter application.
-   [ ] Configure `.gitignore` and `.env.example`.
-   [ ] Add local setup instructions.
-   [ ] Agree on branches, commits, and pull request rules.

### Backend and database

-   [ ] Create database and migrations.
-   [ ] Implement user authentication.
-   [ ] Implement role-based authorization.
-   [ ] Implement event APIs.
-   [ ] Implement registration and team APIs.
-   [ ] Implement schedule and announcement APIs.
-   [ ] Implement sponsor and gallery APIs.
-   [ ] Add validation, error handling, and tests.

### Frontend

-   [ ] Build shared navbar and footer.
-   [ ] Build home and about pages.
-   [ ] Build event listing and detail pages.
-   [ ] Build sign-up and login pages.
-   [ ] Build participant dashboard.
-   [ ] Build event registration forms.
-   [ ] Build schedule and announcements pages.
-   [ ] Build admin dashboard.
-   [ ] Make all pages responsive.

### Quality and release

-   [ ] Test authentication and permissions.
-   [ ] Test registration edge cases.
-   [ ] Test mobile and desktop layouts.
-   [ ] Fix high-priority bugs.
-   [ ] Review accessibility and security basics.
-   [ ] Deploy frontend, backend, and database.
-   [ ] Add real fest content.
-   [ ] Perform final launch checklist.
-   [ ] Prepare final demo and project report.

------------------------------------------------------------------------

## 📏 13. Definition of Done

A task can be marked **Done** when:

-   The agreed functionality is implemented.
-   The code follows the team's conventions.
-   Validation and error handling are included.
-   Relevant tests pass.
-   The change has been reviewed and merged.
-   Documentation is updated where necessary.
-   The feature works in the target environment.

The project is ready for launch when all MVP features are complete,
critical bugs are resolved, participant and admin flows have been
tested, production configuration is secure, and the organizers approve
the website.

------------------------------------------------------------------------

## 📚 14. Documentation to Maintain

Keep these documents updated in the `docs/` folder:

  -----------------------------------------------------------------------
  Document                            What it should contain
  ----------------------------------- -----------------------------------
  `project-plan.md`                   Scope, phases, timeline,
                                      milestones, team responsibilities

  `requirements.md`                   Functional and non-functional
                                      requirements

  `database-schema.md`                ER diagram, tables, relationships,
                                      constraints

  `api-documentation.md`              Endpoints, request/response
                                      examples, authentication rules

  `meeting-notes/`                    Decisions, action items, and
                                      meeting outcomes

  `ui-wireframes/`                    Approved page layouts and design
                                      references
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 🚀 15. Getting Started

Before development begins, the team should:

1.  Agree on the frontend and backend technologies.
2.  Select PostgreSQL or MySQL and finalize the schema.
3.  Confirm the fest's real event data and registration rules.
4.  Create GitHub Issues from the initial backlog.
5.  Assign owners and deadlines.
6.  Build the MVP before starting optional enhancements.

After the stack is selected, add exact installation commands,
environment variable names, database setup steps, and run scripts to
this section. Do not add real credentials to the README.

------------------------------------------------------------------------

## 🤝 16. Contribution

All team members are expected to:

-   Work on assigned GitHub Issues.
-   Keep branches focused on one feature or fix.
-   Test changes before opening pull requests.
-   Review teammates' pull requests respectfully.
-   Keep the README and technical documentation current.
-   Avoid committing secrets or personal participant data.

------------------------------------------------------------------------

## 📄 17. Project Information

  -----------------------------------------------------------------------
  Item                                Details
  ----------------------------------- -----------------------------------
  Repository                          `college-techfest-website`

  Project                             College TechFest Website

  Description                         Team project for planning and
                                      building the college fest website

  Status                              Planning / Development

  Maintained by                       College project team

  License                             To be decided by the team
  -----------------------------------------------------------------------

------------------------------------------------------------------------

```{=html}
<p align="center">
```
**Built together. Celebrated together. 🎊**

*One platform for every event, every participant, and every fest
moment.*

```{=html}
</p>
```

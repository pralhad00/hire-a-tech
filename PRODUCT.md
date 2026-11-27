# HireATech: PRODUCT.md

## 1. What is HireATech?

HireATech is a web platform that connects homeowners in Birtamod, Jhapa with local technicians (plumbers, electricians, handymen).

- A customer finds a technician, compares prices and ratings, and books a visit or a service.
- It is a marketplace only. We do not employ technicians, do the repairs, collect payments, or take commissions.
- Payment happens directly between customer and technician.
- The platform is Birtamod-only, English-only, and priced in NPR.
- For this project the app runs on a local machine and is not hosted online.

For how it is built (stack, security, database internals), see `TECHNICAL.md`.

---

## 2. Roles

| Role | What they do |
|---|---|
| Customer | Searches and browses technicians, books, tracks bookings, leaves reviews |
| Technician | Sets up profile, services, prices and schedule; accepts or rejects bookings; does the job |
| Admin | Approves technicians, manages users, categories, services and bookings |

- Each role has its own login page and its own dashboard.
- There is only one admin, with no admin roles or levels.
- The admin account is created manually in the database. There is no admin signup.
- The admin login is at a hidden URL that is not linked anywhere on the site.
- Access is always checked on the server for every request, not just by hiding pages.

---

## 3. Modules and features

### Module 1: Accounts and login

**Customer**
- Signup with email, username, phone, area and password.
- Login, logout, edit account details.
- No self-deletion of accounts.

**Technician**
- Signup with email, username, phone, categories and password.
- New technicians start as **pending** and are hidden from the public until the admin approves them.
- Admin can approve or reject. A rejected technician cannot re-apply.

**Admin**
- Login only, with no public signup.
- Failed logins are limited to prevent guessing.

**Login verification (all roles)**
- Every login has two steps: email and password first, then a one-time code sent to the user's email.
- This applies to customers, technicians and the admin.
- The code expires quickly, works once, and allows only a few wrong attempts.

**Password reset**
- Forgot-password uses a one-time code (OTP) sent to the user's email.
- The code expires quickly, works once, and allows only a few wrong attempts.
- The app never reveals whether an email exists.

**Account status**
- Every user has a status (active, suspended, deleted). Rows are never removed.
- Suspended or deleted users cannot log in and do not appear on the site.
- When a **technician** is suspended, their pending and accepted bookings are cancelled automatically and the customers are notified. Bookings already in progress are left alone.
- When a **customer** is suspended, their pending and accepted bookings are cancelled automatically. The technician sees them as cancelled on their dashboard and is notified.

### Module 2: Categories and services

- The admin creates categories (for example Plumbing, Electrical, Handyman).
- Each category has **10 predefined services**, managed by the admin.
- A technician can choose at most **3 categories**.
- A technician can choose at most **5 services per category**, only from the predefined list.
- Technicians cannot create their own services.
- Each service a technician offers has a price that the technician sets.
- Categories and services are deactivated instead of deleted when no longer needed.

### Module 3: Search and discovery

Customers find technicians in two ways. Both lead to the same booking flow.

**A. Search (a main feature)**
- Keyword matching on service names.
- Alternative names (for example "faucet fitting" finds Tap installation).
- Typo-tolerant matching.
- Phonetic (sounds-like) matching.
- English search words only.
- Results show technician name, service, service price, visit charge and average rating.

**B. Browse categories**
1. Open Services and pick a category.
2. See the technicians in it.
3. Open a technician's page with their details and services.
4. Pick a service to book, or book a plain visit.

Only approved, active technicians appear in search and browse.

### Module 4: Technician profile and pricing

A technician manages:
- Personal details and an "about" section.
- Categories and services offered.
- The price for each service and one **visit charge**.
- Weekly schedule (see Module 5).

The technician sets prices, not the platform. There are no profile photos.

### Module 5: Availability and booking

**Time slots**
- Four fixed slots: **Morning, Noon, Evening, Night**.
- The technician ticks which slots they work on each weekday.
- The technician can also mark specific dates as **days off**.
- A slot is bookable only if it is in the weekly schedule, not on a day off, and not already taken.
- Past dates and slots cannot be booked.
- If a technician marks a date as a day off and it already has pending or accepted bookings, those bookings are cancelled automatically and the customers are notified. Bookings in progress are not affected.
- A customer cannot hold two active bookings in the same date and slot, even with different technicians.

**Two booking types**
- **Service booking:** the customer picks a specific service. Estimated cost = service price + visit charge.
- **Visit booking:** no service is picked. Only the visit charge applies, and the technician quotes the price after inspecting.

Both types:
- One booking is for one technician, one date and one slot.
- The customer picks their area and can add an optional landmark note (for example "near the temple").
- The price and visit charge are **saved on the booking** at booking time, so later price changes never affect old bookings.
- The price shown is only an estimate. The real price is settled between customer and technician.
- The phone number and landmark are shown to **both sides only once the booking is accepted**. The technician then calls the customer.

**Booking journey**
1. The customer books, and the booking is **Pending**.
2. The technician accepts or rejects.
3. If accepted, the technician later starts the work (**In progress**).
4. The technician marks it **Completed**.

**Statuses**

| Status | Meaning |
|---|---|
| Pending | Waiting for the technician |
| Accepted | Technician agreed |
| In progress | Work has started |
| Completed | Work finished (marked by the technician only) |
| Rejected | Technician declined |
| Cancelled | Cancelled by customer, technician or admin |
| Expired | Technician did not respond in time |

**Response timeout**
- The technician has **2 minutes** to respond (a demo value; it is a configurable platform setting).
- After that the booking becomes **Expired**, cannot be accepted, and the slot is free again.
- Both customer and technician are notified.

**Double-booking is not allowed**
- A technician can never have two active bookings for the same date and slot.
- Rejected, cancelled and expired bookings free the slot.

**Cancellation rules**

| Status | Customer | Technician | Admin |
|---|---|---|---|
| Pending | Cancel | Accept or reject | Cancel |
| Accepted | Cancel | Start work or cancel | Cancel |
| In progress | No | Mark completed | Cancel |
| Completed, Rejected, Cancelled, Expired | No | No | No |

The system records who cancelled the booking and keeps a history of every status change.

### Module 6: Reviews and ratings

- A customer can review only a **Completed** booking.
- One review per booking, with a 1 to 5 star rating and a written comment.
- Reviews cannot be edited.
- A technician's average rating is calculated from their reviews.

### Module 7: Dashboards

**Customer**
- View all bookings, their status and details.
- Cancel eligible bookings and review completed ones.
- Edit account information.

**Technician**
- See pending requests and accept or reject them.
- See upcoming bookings, jobs in progress and completed job count.
- See average rating.
- Edit profile, services, prices, schedule and days off.

**Admin**
- See total customers, total technicians and booking counts by status.
- Approve or reject technicians.
- View, suspend and reactivate users.
- View and cancel bookings.
- Manage categories and services.

Graphs and extra statistics are decided during development.

### Module 8: Notifications

- Notifications are **in-app only**: a bell icon with a list, plus the booking status on the dashboard.
- Both customer and technician are notified when a booking changes (new request, accepted, rejected, expired, cancelled, in progress, completed).
- The only emails the app sends are the login code and the password-reset code.

---

## 4. Priorities

| Priority | Features |
|---|---|
| Must have | Login and roles, technician approval, categories and services, profiles and pricing |
| Must have | Search (including typo and phonetic) and category browsing |
| Must have | Weekly schedule and days off, booking, statuses, double-booking protection |
| Must have | Reviews, customer / technician / admin dashboards, in-app notifications |
| Must have | Security: password hashing, SQL injection protection, role checks on every request |
| Secondary | Dashboard graphs and extra statistics |

---

## 5. Out of scope

- Online payments and commission.
- Chat between customer and technician.
- Maps and location tracking.
- Multiple cities and Nepali language.
- Profile photo uploads.
- Customers posting jobs for technicians to bid on.
- Review editing and moderation.
- SMS or email notifications (except the login and password-reset codes).
- Customer self-deletion of accounts.
- Undoing a cancellation.

---

## 6. Open decisions

**Filled in during development** (the database is designed so these are just data, so the schema does not depend on them):
- The categories and the 10 services under each.
- The fixed list of Birtamod areas.
- The alternative search names for each service.

**Settled:** the cancellation rules (the table in Module 5, "Option A"). No open decisions remain, so database design can start.

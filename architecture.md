# MarketPulse Architecture

## 1. Architectural Pattern

MarketPulse uses a **decoupled monorepo** (`client/` + `server/`) with a **3-layer backend architecture**:

1. **Routes (`server/src/routes/`):** Map HTTP endpoints to validation rules, auth/role middleware, and controllers.
2. **Controllers (`server/src/controllers/`):** Parse request parameters/body, call services, and format HTTP responses.
3. **Services (`server/src/services/`):** Contain all business logic (authentication, RBAC rules, intent scoring, campaign targeting, analytics aggregation, notifications) independent of Express `req`/`res`.
4. **Models (`server/src/models/`):** Mongoose schemas, indexes, and persistence hooks.

---

## 2. Database Design (`marketpulse`)

1. `User` — Accounts, hashed passwords (`bcryptjs`), and RBAC roles (`admin`, `sales_manager`, `sales_rep`, `marketing_manager`)
2. `Company` — Jewellery B2B target accounts, firmographics, and computed `intentScore` / `intentCategory`
3. `Contact` — People associated with each `Company`
4. `Lead` — Sales pipeline deals (`New` → `Contacted` → `Qualified` → `Proposal` → `Negotiation` → `Won` / `Lost`), Jewellery ERP requirements, `statusHistory`
5. `Activity` — Visitor tracking events with deduplication keys
6. `Campaign` — Account-based marketing campaigns and targeting criteria
7. `CampaignAccount` — Links targeted companies to campaigns and tracks enquiries/conversions
8. `Task` — Follow-up tasks assigned to users and linked to companies/leads
9. `Notification` — Persistent notification history delivered in real time via Socket.IO

---

## 3. Security & Auth Flow (Module 1)

- Passwords are hashed with `bcryptjs` (salt rounds = 10) inside a Mongoose pre-save hook; `passwordHash` has `select: false` so it is never returned in queries by default.
- Authentication uses stateless **JWT Bearer tokens** (`Authorization: Bearer <token>`).
- **Bootstrap & Privilege Escalation Protection:** On a completely empty database (`User.countDocuments() === 0`), the first registered user becomes `admin` so the platform can be initialized. Subsequent public `/api/auth/register` requests always receive the default `sales_rep` role—arbitrary `role` elevation via public signup is ignored. Only an authenticated `admin` can create users with elevated roles or change user roles via `/api/users`.
- **RBAC Middleware:** `protect` verifies the JWT and attaches `req.user`; `authorize(...roles)` restricts endpoint access by role.

---

## 4. Company & Account Management Architecture (Module 2)

- **Model (`server/src/models/Company.js`):** Stores jewellery B2B target accounts with firmographics (`companyName`, `website`, `industry`, `companySize`, `annualRevenue`, `businessType`, `gstNumber`), location/contact fields (`country`, `state`, `city`, `fullAddress`, `contactEmail`, `contactPhone`), `companyDescription`, `accountStatus` (`Active`, `Inactive`, `Prospect`), and references to `User` (`accountOwner`, `createdBy`) with Mongoose `timestamps`.
- **GSTIN Uniqueness:** Uses a sparse unique index on `gstNumber` combined with service-layer duplicate checks (`409 Conflict`) and pre-validation normalization so blank/optional GST values remain unset while non-empty GSTINs are strictly unique.
- **RBAC & Ownership Enforcement (`server/src/routes/accountRoutes.js`, `server/src/services/accountService.js`):**
  - All `/api/accounts` routes require `protect` (valid JWT + active user).
  - `admin` and `sales_manager` can view, create, update, reassign ownership, and delete any account.
  - `sales_rep` can view accounts, create self-owned accounts, and update only accounts where `accountOwner` matches their user ID (`403` otherwise); deletion is forbidden.
  - `marketing_manager` has read-only access (`GET /api/accounts`, `GET /api/accounts/stats`, `GET /api/accounts/:id`) and receives `403` on create/update/delete.
- **Safe Deletion:** `deleteAccount` inspects registered Mongoose association models (`Contact`, `Lead`, `Task`, `Activity`, `CampaignAccount`) before removing a `Company` document so future modules cannot leave orphaned references.

---

## 5. Contacts & Lead Management Architecture (Module 3)

- **Contact Model (`server/src/models/Contact.js`):** Stores B2B stakeholders linked to a `Company` (`account`) and `User` (`contactOwner`, `createdBy`) with `firstName`, `lastName`, auto-computed `fullName`, `jobTitle`, `businessEmail`, `phone`, `alternatePhone`, `linkedinUrl`, `department`, `contactStatus` (`Active`, `Inactive`), `contactSource`, `contactType` (`Decision Maker`, `Influencer`, `End User`, `Other`), `location` (`country`, `state`, `city`), `notes`, and `tags`.
  - **Per-Account Email Uniqueness:** Enforces `{ account: 1, businessEmail: 1 }` as a compound unique index plus service-layer `409 Conflict` validation so the same email cannot be duplicated within one company while remaining allowed across different accounts.
- **Lead Model (`server/src/models/Lead.js`):** Stores Jewellery ERP sales opportunities linked to `Company` (`account`), `Contact` (`contact`), and `User` (`leadOwner`, `createdBy`) with `leadTitle`, `leadSource`, `industry`, `businessType`, `leadStatus` (`New`, `Contacted`, `Qualified`, `Proposal`, `Negotiation`, `Won`, `Lost`), `leadPriority` (`Low`, `Medium`, `High`), `estimatedDealValue`, `expectedClosingDate`, `leadDescription`, `painPoints`, `erpRequirements`, `competitorInfo`, `tags`, `lostReason`, `wonAt`, `lostAt`, and `statusHistory`.
  - **Account-Contact Integrity:** `resolveAccountAndContact` verifies both documents exist and that `contact.account` matches `account._id` (`400` otherwise).
  - **Pipeline & Status History Logic (`server/src/services/leadService.js`):** Every status change appends an entry to `statusHistory` (`fromStatus`, `toStatus`, `changedBy`, `note`, `changedAt`). Transitioning to `Lost` requires a non-empty `lostReason`; transitioning to `Won` records `wonAt` without auto-promoting leads based on `estimatedDealValue`. Pipeline aggregations compute per-stage counts, deal values, conversion percentages, and Won vs Lost metrics from MongoDB.
- **RBAC & Ownership Enforcement (`server/src/routes/contactRoutes.js`, `server/src/routes/leadRoutes.js`):**
  - `admin` and `sales_manager` can view, create, update, reassign ownership, and delete any contact or lead.
  - `sales_rep` can create self-owned contacts/leads and view or update only records where they are the owner or creator (`403` otherwise); deletion is restricted to `admin` and `sales_manager`.
  - `marketing_manager` has read-only access to contacts, leads, stats, and pipeline endpoints (`403` on mutations).
  - Deleting a `Contact` referenced by any `Lead` is blocked with `409 Conflict` to preserve referential integrity.
- **Frontend Routes (`client/src/App.jsx`):**
  - Contacts: `/contacts`, `/contacts/new`, `/contacts/:id`, `/contacts/:id/edit`
  - Leads & Pipeline: `/leads`, `/leads/new`, `/leads/:id`, `/leads/:id/edit`

---

## 6. Website Visitor Tracking Architecture (Module 4)

- **Tracking SDK (`server/public/tracker.js`):** Served statically by Express (`/tracker.js`) and loaded by the public JewelsERP site (`/jewelserp/*`). Manages anonymous `visitorId` and `sessionId`, UTM parameters, device/browser detection, `sendBeacon` session termination, and explicit consent grant/withdrawal without fingerprinting.
- **Database Models:**
  - `Visitor` (`server/src/models/Visitor.js`): Stores anonymous visitor counters, first/last UTM & referrer attribution, `consentStatus`, `isKnownLead`, and `lastHeartbeatAt`.
  - `VisitorSession` (`server/src/models/VisitorSession.js`): Tracks `sessionStart`, `sessionEnd`, `duration`, `landingPage`, `exitPage`, `pageViews`, and `trafficChannel` (`Direct`, `Organic`, `Referral`, `Paid`, `Social`).
  - `VisitorEvent` (`server/src/models/VisitorEvent.js`): Deduplicates interactions by unique `eventId` and strips sensitive keys (`password`, `token`, `card`, etc.) from `eventMetadata`.
  - `PageView` (`server/src/models/PageView.js`): Records page URLs, titles, referrers, and time on page (`duration`).
  - `WebsiteLead` (`server/src/models/WebsiteLead.js`): Stores voluntary demo/contact submissions linked to `visitorId`/`sessionId` and references converted `Company`, `Contact`, and `Lead` records.
- **Public API Security & Privacy:**
  - Public `/api/tracking/*` and `POST /api/website-leads` endpoints enforce `express-validator` schemas, sliding-window IP rate limiting (`server/src/middleware/rateLimitMiddleware.js`), CORS origin checks, and consent checks (`withdrawn`/`denied` skips recording). Raw IP addresses are never persisted in MongoDB.
  - Data retention is supported via `TRACKING_RETENTION_DAYS` (default `180`) and `DELETE /api/tracking/retention` (Admin only).
- **Authenticated Socket.IO (`server/src/config/socket.js`):**
  - Verifies JWT Bearer tokens during the Socket.IO handshake (`io.use(...)`), authorizes `intelligence:subscribe` for active internal roles, and broadcasts non-PII live events (`visitor:new`, `visitor:pageview`, `visitor:event`, `visitor:session_end`, `websitelead:new`) to `room:website-intelligence`.

---

## 7. Buying Intent Scoring Architecture (Module 5)

- **Signal Detection & Deduplication (`server/src/services/intentService.js`):** Module 4 `VisitorEvent`s trigger `processEventForIntent`, which deduplicates by `eventId` in `IntentSignal`, respects visitor consent, enforces daily per-rule frequency caps, and applies configurable weights from `IntentConfig`.
- **Scoring & Decay:** `recalculateVisitorIntent` aggregates signals within `activityWindowDays`, applies `recencyMultiplier` for recent activity, adds returning-visitor bonuses, subtracts inactivity decay after `inactivityThresholdDays`, clamps scores to `[0, 100]`, and appends `scoreHistory`.
- **Real-Time & Background Processing:** Emits `intent:score_updated`, `intent:category_changed`, `intent:signal_detected`, `intent:high_intent_visitor`, and `intent:high_intent_account` via Socket.IO. `server/src/services/backgroundJobs.js` runs lock-guarded periodic recalculation and retention cleanup.

---

## 8. Campaign Management Architecture (Module 6)

- **Models:** `Campaign`, `CampaignAudience`, `CampaignRecipient` (unique `{ campaignId, email }`), `CampaignEvent`, `CampaignWorkflow`, `EmailTemplate`.
- **Email Provider Abstraction (`server/src/services/emailService.js`):** Uses SMTP when `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, and `EMAIL_FROM` are configured; otherwise operates in explicit Development Simulation mode (`isSimulated: true`) without claiming real delivery.
- **Privacy & Compliance:** Enforces global unsubscribe status before sending, escapes personalization variables, and protects campaign mutations with `admin`, `marketing_manager`, and `sales_manager` RBAC.

---

## 9. Advanced Analytics Architecture (Module 7)

- **Aggregation Layer (`server/src/services/analyticsService.js`):** Uses MongoDB `$match`, `$group`, `$project`, `$lookup`, and `$sort` pipelines across `Company`, `Contact`, `Lead`, `Visitor`, `VisitorSession`, `PageView`, `WebsiteLead`, `IntentScore`, `IntentSignal`, `Campaign`, and `CampaignRecipient`.
- **RBAC Enforcement (`server/src/routes/analyticsRoutes.js`):** `sales_rep` is scoped to owned/created records and blocked from global marketing spend (`403`); `marketing_manager` is blocked from individual salesperson revenue performance (`403`).

---

## 10. Tasks & Real-Time Notifications Architecture (Module 8)

- **Models:** `Task` (`title`, `assignedTo`, `createdBy`, `company`, `lead`, `priority`, `status`, `dueDate`, `category`, `notes`) and `Notification` (`recipient`, `type`, `title`, `message`, `relatedEntityType`, `relatedEntityId`, `dedupKey`, `isRead`).
- **Real-Time Delivery (`server/src/services/notificationService.js`):** Emits `notification:new` exclusively to `user:<recipientId>` rooms over authenticated Socket.IO connections.
- **Scheduled Maintenance (`server/src/services/backgroundJobs.js`):** Runs `syncOverdueTasks()` and `checkUpcomingTaskReminders()` with `dedupKey` deduplication.

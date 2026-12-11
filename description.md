# MarketPulse – Project Description

## Overview

**MarketPulse** is an educational B2B Sales & Marketing Intelligence Platform modeled after modern account-based marketing (ABM) and CRM platforms such as Demandbase, HubSpot, and Salesforce.

## Target Domain

The platform is tailored for an **ERP software vendor selling to the jewellery industry**, including:
- Jewellery Manufacturers
- Jewellery Wholesalers
- Jewellery Retailers
- Bullion & Gemstone Traders

## Core Capabilities (8 Modules)

1. **Authentication & User Management:** JWT authentication, bcrypt hashing, and 4-role RBAC (`Admin`, `Sales Manager`, `Sales Representative`, `Marketing Manager`).
2. **Company & Account Management:** Full account directory with search, filtering, sorting, pagination, and firmographics.
3. **Contacts & Lead Management:** Contact directory, pipeline status tracking, owner assignment, notes, and follow-ups.
4. **Website Visitor Tracking:** Public 10-page **JewelsERP** demonstration website (`/jewelserp/*`) powered by a privacy-first JavaScript tracking SDK (`tracker.js`), real-time Socket.IO Website Intelligence dashboard (`/intelligence`), 7 Recharts analytics visualizations, and Website Lead capture with one-click CRM Contact & Lead conversion.
5. **Buying Intent Scoring:** Rule-based buying signal detection, configurable 0–100 intent scoring with recency/decay, account-level intent aggregation, lead prioritization, and modular sales recommendations.
6. **Campaign Management:** Criteria-based audience segmentation, ABM targeting, email campaign builder with SMTP/simulation delivery, nurturing workflows, and campaign analytics.
7. **Analytics Dashboard:** Real-time MongoDB aggregation KPIs, 6 dedicated Recharts analytics views, global date-range filtering, RBAC scoping, and CSV exports.
8. **Tasks & Notifications:** Task management (List & Kanban views, automatic Overdue detection) and persistent real-time Socket.IO notifications.

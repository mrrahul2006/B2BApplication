MarketPulse is a full-stack B2B sales and marketing intelligence platform designed for businesses that sell ERP solutions to jewellery manufacturers, wholesalers, and retailers. It brings customer-account information, contacts, sales leads, website engagement, buying-intent signals, marketing campaigns, business analytics, tasks, and notifications together in one workspace.

The project demonstrates how a business can connect marketing engagement with sales follow-up: website activity can contribute to an account's rule-based intent score, helping a sales team prioritize accounts and manage its next actions.
Project scope: MarketPulse is an educational B2B SaaS implementation. Its buying-intent engine uses configurable rules, and visitor-to-company identification is simulated where applicable. It should not be interpreted as a commercial-grade visitor identification or predictive-AI service.

Contents

- At a Glance
- Why MarketPulse?
- What the Platform Does
- Technology Stack
- Application Architecture
- How MarketPulse Works
- Data Model
- Security and Access Control
- Project Structure
- Getting Started
- Environment Configuration
- Useful Development Commands
- Screenshots
- Current Scope and Limitations
- Future Enhancements
- Testing and Quality Checks
- Project Information
  At a Glance
  Area Description
  Product type B2B sales and marketing intelligence platform
  Intended users Admins, sales managers, sales representatives, marketing managers
  Business context ERP vendors serving jewellery manufacturers, wholesalers, and retailers
  Application architecture React frontend, Express/Node.js backend, MongoDB database
  Communication REST APIs and Socket.IO
  Intent analysis Configurable, rule-based scoring from 0 to 100
  Main goal Turn customer and website-engagement data into organized sales and marketing actions

Why MarketPulse?
B2B sales teams often work with information spread across spreadsheets, email conversations, standalone CRM tools, and website analytics. This makes it difficult to see the complete customer journey or decide which prospective customer should receive attention first.

Common challenges include:

- Company and contact information being scattered across different places.
- Leads being difficult to track through the sales process.
- Website engagement not being connected clearly to sales follow-up.
- Sales teams having limited visibility into which accounts show stronger interest.
- Campaign performance being difficult to review alongside lead outcomes.
- Managers lacking a consolidated view of sales and marketing activity.
- Follow-up tasks and team notifications being handled inconsistently.
  MarketPulse addresses these challenges by bringing the relevant information and workflows into one application.
  What the Platform Does
  MarketPulse provides a connected set of capabilities rather than a collection of unrelated record-management screens.
  Customer and account workspace
  The platform provides a central place to manage business accounts, company details, contacts, account ownership, and related sales opportunities. Users can find and organize records using available search, filtering, sorting, and pagination features.
  Lead and sales-pipeline management
  Contacts and leads can be associated with companies and assigned to responsible users. Lead stages provide visibility into the sales process, while follow-up information helps teams keep track of next steps. The lead pipeline supports table and Kanban-style workflows where implemented.
  Website engagement tracking
  The demonstration JewelsERP website includes a tracking client that sends supported visitor activity to the MarketPulse backend. Tracked interactions can include page views, visits to important pages, brochure downloads, and website enquiries, depending on the configured tracking events.
  Buying-intent analysis
  MarketPulse evaluates recorded engagement signals using configurable scoring rules. The resulting score is normalized to a range of 0–100 and grouped into Low, Medium, and High intent categories. This provides a transparent way to prioritize accounts based on observed activity.
  Campaign management
  Marketing users can organize campaigns and define target audiences using supported company or account criteria. Campaign-related records and performance information help teams review engagement and lead outcomes.
  Business analytics
  The analytics experience brings together business indicators such as company, contact, and lead totals, high-intent accounts, campaign activity, lead-stage distribution, and sales trends. Dashboard values should be sourced from application data rather than treated as static sample figures.
  Tasks and real-time notifications
  Users can create and assign follow-up tasks, associate them with relevant business records, set due dates, and track progress. Socket.IO supports real-time notification delivery, while MongoDB stores notification history.
  Technology Stack
  The project uses the MERN stack with supporting libraries for routing, data visualization, authentication, validation, and real-time communication.
  Layer Technology Purpose
  Frontend React 18 Component-based user interface
  Frontend tooling Vite Development server and frontend build tooling
  Styling Tailwind CSS Utility-first styling and shared visual design
  Routing React Router Client-side navigation and route protection
  API communication Axios HTTP requests to the backend
  Data visualization Recharts Dashboard charts and business analytics
  Icons Lucide React Consistent interface iconography
  Real-time client Socket.IO Client Receiving real-time application events
  Backend runtime Node.js JavaScript server runtime
  Backend framework Express.js REST API and middleware layer
  Authentication JSON Web Token (jsonwebtoken) Token-based authentication
  Password security bcryptjs Password hashing
  Validation express-validator and Mongoose validation Request and document validation
  HTTP security Helmet Security-related HTTP headers
  Database MongoDB Persistent document database
  ODM Mongoose MongoDB schemas, models, references, and queries
  Real-time server Socket.IO Bidirectional event communication
  Development utilities Morgan, CORS, dotenv Request logging, cross-origin configuration, and environment configuration

The table describes the technology stack documented for this project. Check the relevant package.json files if you change dependencies or need to confirm the exact installed versions.
Application Architecture
The frontend communicates with the backend through REST APIs. Protected requests carry an authentication token. The backend applies route handling, authentication/authorization middleware, validation, and business logic before interacting with MongoDB through Mongoose.

Socket.IO provides a separate real-time communication channel for events such as notifications.

```mermaid
flowchart TD
    U[User] --> FE[React Frontend]
    FE -->|Axios REST requests| API[Express.js API]
    FE <-->|Socket.IO events| RT[Socket.IO Server]
    API --> MW[Routes and Middleware]
    MW --> AUTH[Authentication and Role Checks]
    AUTH --> CTRL[Controllers and Business Logic]
    CTRL --> ODM[Mongoose Models]
    ODM --> DB[(MongoDB)]
    RT --> AUTH
    RT --> DB
```

Business workflow
The following diagram summarizes the intended relationship between website engagement, account intelligence, and sales execution.

```mermaid
flowchart LR
    WEB[JewelsERP Demo Website] --> ACT[Visitor Activity Collection]
    ACT --> SCORE[Rule-Based Intent Scoring]
    SCORE --> CRM[Company and Lead Workspace]
    CRM --> EXEC[Campaigns and Sales Follow-ups]
    EXEC --> INSIGHT[Analytics and Business Insights]
    EXEC --> TASKS[Tasks and Notifications]
```

Important distinction: the workflow represents the application's data flow. Visitor activity does not automatically prove the identity of an anonymous real-world company. Any visitor-to-company association used in this educational implementation is simulated or based on available application context.
How MarketPulse Works

1. A user signs in. The frontend sends credentials to the backend. After successful authentication, the application uses the returned token for protected requests.
2. The team manages business records. Users with the appropriate permissions work with companies, contacts, and leads. Records can be related so that account and sales information is easier to follow.
3. The demonstration website records engagement. The JewelsERP tracking client sends supported events, such as page views or form interactions, to the backend.
4. Engagement signals contribute to intent. The intent-scoring logic evaluates configured signals and updates the relevant score. The score helps users distinguish lower-engagement accounts from accounts showing stronger interest.
5. Sales and marketing teams take action. Teams can manage campaigns, work with leads, and organize follow-up tasks around the available account information.
6. Managers review performance. Analytics views summarize available application data so users can monitor sales and marketing activity.
7. Users receive notifications. Relevant events can be delivered through Socket.IO, and notification records are retained in MongoDB.
   Data Model
   MarketPulse uses MongoDB with Mongoose models. The documented data areas include:
   Data area Purpose
   Users User accounts, credentials, roles, and profile information
   Companies B2B account and organization details
   Contacts People associated with companies
   Leads Sales opportunities, ownership, stages, and follow-up information
   Visitor records Website visitor and session information
   Activity records Page views and tracked website events
   Intent configuration and scores Scoring rules, account scores, and supporting signals
   Campaign records Campaign definitions, audiences, recipients, and events
   Tasks Assigned work, due dates, priorities, and completion status
   Notifications User-specific notification history and read state

The following simplified relationship diagram illustrates the core CRM and task relationships. It is conceptual; refer to the Mongoose schemas for the exact fields and cardinalities.

```mermaid
erDiagram
    USER ||--o{ COMPANY : owns
    COMPANY ||--o{ CONTACT : has
    COMPANY ||--o{ LEAD : associated_with
    CONTACT ||--o{ LEAD : associated_with
    USER ||--o{ LEAD : manages
    COMPANY ||--o{ TASK : related_to
    USER ||--o{ TASK : assigned_to
    USER ||--o{ NOTIFICATION : receives
    COMPANY ||--o| INTENT_SCORE : has
```

Security and Access Control
The application is designed with the following security mechanisms:

- Password hashing: user passwords are hashed with bcryptjs before storage.
- Token-based authentication: JWTs are used to authenticate protected API requests.
- Role-based access control: application roles include Admin, Sales Manager, Sales Representative, and Marketing Manager.
- Protected routes: frontend route guards and backend middleware help restrict access to protected functionality.
- Request validation: Express validation and Mongoose schema validation help reject invalid input.
- Security headers: Helmet is used to configure HTTP security headers.
- Environment configuration: secrets and environment-specific settings are loaded from environment variables rather than committed source code.
  Do not commit .env files, database credentials, JWT secrets, or API keys to source control.
  Project Structure
  The repository structure documented for MarketPulse is shown below. Some files may vary as development continues; use the actual repository as the source of truth.
  MarketPulse/
  ├── client/ # React + Vite frontend
  │ ├── src/
  │ │ ├── api/ # Axios API modules
  │ │ ├── components/ # Shared layout and UI components
  │ │ ├── constants/ # Roles, statuses, and shared constants
  │ │ ├── context/ # Authentication and toast contexts
  │ │ ├── pages/ # Application pages and JewelsERP demo
  │ │ ├── routes/ # Protected and role-based routes
  │ │ └── utils/ # Shared utilities and tracking client
  │ └── package.json
  ├── server/ # Node.js + Express backend
  │ ├── src/
  │ │ ├── config/ # Database and application configuration
  │ │ ├── controllers/ # Request handlers
  │ │ ├── middleware/ # Authentication, authorization, validation
  │ │ ├── models/ # Mongoose models
  │ │ ├── routes/ # Express API routes
  │ │ ├── seeds/ # Development seed scripts
  │ │ └── server.js # Server entry point and Socket.IO setup
  │ ├── .env.example
  │ └── package.json
  ├── presentation/ # Project presentation assets, if present
  └── README.md # Main project documentation
  Getting Started
  Follow these steps to run the project locally. The commands below reflect the documented client/ and server/ structure. If your local scripts differ, check the corresponding package.json.
  Prerequisites
  Install the following:
- Node.js (18 or later recommended)
- npm (included with Node.js)
- MongoDB locally, or a MongoDB Atlas database
- Git

1. Clone the repository
   git clone <your-repository-url>
   cd MarketPulse
   Replace <your-repository-url> with the URL of your Git repository. If the repository folder has a different name, enter that folder instead.
2. Configure the backend
   cd server
   npm install
   Create a .env file using the example:

macOS / Linux
cp .env.example .env
Windows PowerShell
Copy-Item .env.example .env
Open server/.env and set the values for your environment. See Environment Configuration. 3. Start the backend
npm run dev
The documented local backend address is:
http://localhost:5000
If the port is changed in your environment configuration, use the configured port. 4. Configure and start the frontend
Open a second terminal:
cd client
npm install
npm run dev
Vite commonly serves the local frontend at:
http://localhost:5173
Open the URL printed by Vite in your terminal. 5. Database seed data (optional)
The project documentation references the following backend seed scripts:
cd server
npm run seed
npm run seed:accounts
npm run seed:m3
Run only the scripts that exist in the current server/package.json, and review their behavior before running them against a database containing data you need to keep.
Environment Configuration
The backend example environment file is documented as server/.env.example.
Variable Purpose Example for local development
PORT Express and Socket.IO server port 5000
NODE_ENV Runtime environment development
MONGO_URI MongoDB connection string mongodb://127.0.0.1:27017/marketpulse
JWT_SECRET Secret used to sign JWTs Use a long, random private value
JWT_EXPIRES_IN Token expiration duration 7d
CLIENT_URL Frontend origin used for CORS and Socket.IO configuration http://localhost:5173

Example configuration (replace secret values with your own):
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://127.0.0.1:27017/marketpulse
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=7d
CLIENT_URL=http://localhost:5173
Keep real credentials private. The example above is for local setup only; do not reuse its placeholder secret in a deployed environment.
Useful Development Commands
Run commands from the relevant folder.
Task Command
Install backend dependencies cd server && npm install
Start backend in development cd server && npm run dev
Install frontend dependencies cd client && npm install
Start frontend in development cd client && npm run dev
Build frontend cd client && npm run build
Run backend tests cd server && npm test

These commands depend on scripts defined in each package.json. If a command is unavailable, inspect the scripts section and use the command configured by the project.
Screenshots
Add screenshots of the running application here to help readers understand the product visually. Use genuine screenshots from the current application rather than mockups presented as implemented features.

Suggested screenshots:
Application area Screenshot
Main workspace docs/images/dashboard.png
Company and account workspace docs/images/companies.png
Contacts and lead pipeline docs/images/leads.png
Visitor intelligence docs/images/visitor-intelligence.png
Buying-intent analytics docs/images/intent-analytics.png
Campaign workspace docs/images/campaigns.png
Tasks and notifications docs/images/tasks-notifications.png

Once the images are added to the repository at those paths, they can be displayed with Markdown, for example:
![MarketPulse dashboard](docs/images/dashboard.png)
Current Scope and Limitations
MarketPulse is an educational project intended to demonstrate a connected B2B sales and marketing workflow. Its current scope should be understood with the following limitations:

- Simulated visitor identification: anonymous visitor-to-company matching is simulated where applicable. The application does not claim commercial-grade identification through third-party IP enrichment.
- Rule-based intent scoring: scores are generated using configured rules and tracked signals. They are not predictions from a trained machine-learning model.
- Demonstration business context: the JewelsERP website is used to demonstrate how website engagement can feed into the sales-intelligence workflow.
- Integration scope: external CRM, advertising, and email-delivery integrations should be considered available only if they are explicitly configured and implemented in the running application.
  Future Enhancements
  The following are potential next steps, not claims about existing functionality:
- AI-assisted company and account summaries.
- A sales assistant that can answer questions about account activity.
- Natural-language search across companies, contacts, and leads.
- Predictive lead scoring trained on historical conversion data.
- More advanced buying-intent analysis.
- Email marketing and campaign-delivery integrations.
- Integrations with external CRM platforms.
- Scheduled executive reports and automated performance summaries.
- Expanded visitor intelligence using compliant, consent-aware data sources.
  Testing and Quality Checks
  Before presenting or deploying the application, verify the following in the current environment:
- Authentication and role permissions work as expected.
- Company, contact, and lead operations persist correctly.
- Website tracking events are stored and displayed correctly.
- Intent scores follow the configured scoring rules.
- Campaign records and analytics reflect actual stored data.
- Tasks can be assigned and their statuses updated.
- Notifications are saved and delivered to the intended user.
- Socket.IO reconnects and handles authenticated sessions correctly.
- The frontend production build completes successfully.
- No secrets or private environment files are committed.
  Useful checks, if the corresponding scripts are configured:

# Backend tests

cd server
npm test

# Frontend production build

cd ../client
npm run build
Project Information
Field Details
Project name MarketPulse
Project category B2B Sales & Marketing Intelligence
Application type Full-stack web application
Technology MERN stack
Developer Rahul Kumar
Institution Parul University
Degree B.Tech, Computer Science Engineering
Academic session 2024–2028

<p align="center">
  <strong>MarketPulse</strong><br />
  Turning business engagement into organized sales intelligence.
</p>

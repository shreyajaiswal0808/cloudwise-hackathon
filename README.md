<<<<<<< HEAD
# CloudWise

## Project overview

| | |
| --- | --- |
| Student | [Enter your full name] |
| Roll number | 2500320101118 |
| Hackathon problem | 2 · CloudWise |
| Summary | Compare cloud costs, simulate traffic-driven scaling, and share workload scenarios. |

Enter a day of traffic by hand or start with the College ERP or Food delivery template. CloudWise recommends a service and deployment model, calculates a month of costs, and shows which hours run short of capacity. Save two scenarios to compare them by their links.

## System parameters

The ABES Cloud rate card and scaling settings are in [config.js](config.js). Costs are simulated in INR for a 30-day month (720 hours).

| Option | Price | Capacity |
| --- | --- | --- |
| Small VM (2 vCPU, 4 GB) | ₹4/hour | 100 req/s |
| Medium VM (4 vCPU, 8 GB) | ₹8/hour | 200 req/s |
| Large VM (8 vCPU, 16 GB) | ₹16/hour | 400 req/s |
| Reserved VM | 40% off, billed for 720 hours | Same as on-demand |
| PaaS instance | ₹6/hour | 150 req/s |
| SaaS subscription | ₹150/user/month | Unlimited |
| On-premise server | ₹2,40,000 over 36 months plus ₹3,000/month | 400 req/s |
| Storage | ₹2/GB/month | |
| Outbound transfer | ₹5/GB | |

CloudWise sizes each hour at 70% target utilization, with a minimum of one instance. For example, 140 req/s needs two Small VMs because each contributes 70 req/s at the target. The simulator applies a one-hour scale-up delay and lets PaaS add one instance per hour. It flags an SLA breach when incoming traffic exceeds the raw capacity of the instances actually running.

The monthly table prices the planned capacity. The simulator measures the cost and availability of delayed scaling against fixed peak provisioning. The mixed plan compares reserved capacity plus on-demand peaks, and the break-even chart counts the on-premise purchase upfront.

## Technical architecture

```mermaid
flowchart LR
    User["Browser"] --> App["Render Free · CloudWise frontend and Express API"]
    Repo["GitHub · source repository"] --> App
    App --> DB["MongoDB Atlas · cloudwise.scenarios"]
```

| Layer | Service | Cloud model |
| --- | --- | --- |
| Frontend | Static HTML, CSS, and JavaScript served by the same Render web service as the API. | PaaS hosting manages delivery. |
| Backend | Express API on Render | PaaS runs the Node.js service and manages the runtime. |
| Database | MongoDB Atlas, one scenarios collection | Managed database PaaS handles database operations. |
| Source control | Public GitHub repository | SaaS hosts the code and commit history. |

The estimate API calculates results from the request. Only saved scenario inputs go into MongoDB, so share links work after an app restart. The app needs no object storage.

## Proof of zero cost

The app uses Render Free for the frontend and API, MongoDB Atlas M0 for saved scenarios, and a free public GitHub repository.

[Confirm before submission that no payment card was entered and no paid plan was started.]

## Scaling to 800 users

At 800 concurrent users, the Render Free service would likely bottleneck first if many requests arrived during a cold start. Each estimate only processes 24 hourly values. Scenario reads and saves also use the Atlas connection pool, so a burst of database traffic could introduce a separate queue.

The API can scale across instances because it keeps no session state on the server. A CDN could serve static assets while multiple API instances or serverless functions handle estimates. All instances would share Atlas. I would measure API latency and Atlas connection usage before setting a larger pool or increasing instance count.

## Setup and API

Use Node.js 20.16 or newer.

```powershell
npm ci
Copy-Item .env.example .env
npm test
npm start
```

Open http://localhost:3000. Set environment variables in your local `.env` or hosting dashboard.

| Variable | Purpose |
| --- | --- |
| `MONGODB_URI` | Atlas or local MongoDB connection string. Required to save scenarios. |
| `MONGODB_DB` | Database name. Defaults to `cloudwise`. |
| `ROLL_NO` | University roll number returned by the health endpoint. |
| `PORT` | Local server port. Defaults to `3000`. |
| `RENDER_API_URL` | Used only by the optional standalone frontend build. Leave blank when running the Node server. |

Render supplies `RENDER_GIT_COMMIT`. Its build command is `npm ci` and its start command is `npm start`. The Node server serves the pages from `public/`. The frontend and API share the same origin.

| Method | Route | What it does |
| --- | --- | --- |
| GET | `/health` | Returns the roll number, problem number, and deployed commit. |
| GET | `/api/rules` | Returns the recommendation rules and rate card. |
| POST | `/api/estimate` | Returns recommendations, costs, hourly simulation, mixed plan, and break-even results. |
| POST | `/api/scenarios` | Saves a workload and returns a share link. |
| GET | `/api/scenarios/:id` | Loads a saved workload with its estimate. |

Both POST routes accept this workload format. The `name` field is optional when saving.

```json
{
  "name": "College ERP",
  "users": 120,
  "traffic": [5,5,5,5,5,10,25,70,130,180,210,210,160,185,200,180,130,95,55,35,25,15,10,5],
  "storage": 40,
  "transfer": 80,
  "osControl": false,
  "campusData": true
}
```

Evaluators can use the app without a login. Anyone with a scenario URL can view that scenario.

## Important links

- [Live app on Render](https://cloudwise-api-9vqv.onrender.com/)
- [Backend health](https://cloudwise-api-9vqv.onrender.com/health)
- [Public GitHub repository](https://github.com/rajjaiswal3858/assesment)
- [Saved College ERP example](https://cloudwise-api-9vqv.onrender.com/scenario/6b2fa72958baa30e5c866892)
- Demo video — [Add the unlisted YouTube or shared Drive URL]

## Declaration

I used OpenAI Codex to assist with implementation, tests, documentation, and deployment. [Complete the individual-work and event-window declaration before submitting.]
=======
# cloudwise-hackathon
>>>>>>> 3d2ec5b83237b8228c7275e65cc7d55e25d75d39

# Muhammad Uzair: Senior Product and AI Engineer

> Senior engineer with 6+ years building products end to end: AI features, backend, web, mobile and cloud. Two health apps he helped build were acquired by CVS. He works today on a U.S. telehealth platform whose orders grew 11x in a year, and on Outpost, an AI-native company workspace.

This is the complete text version of https://uzair004.github.io, for people and AI tools. It says what he did himself and what was team work.

## At a glance

- **Level:** senior engineer, technical lead experience (led a backend team at DigiStaff; reviews architecture and mentors at Algorithm)
- **Experience:** 6+ years in product engineering
- **Works in:** AI engineering, product engineering, forward deployed engineering, full-stack and backend
- **Industries:** U.S. healthcare and telehealth, workforce management, digital identity, marketplaces, business software
- **Core stack:** TypeScript, Node.js, NestJS, React, Next.js, React Native, Python, PostgreSQL, MongoDB, AWS
- **AI stack:** Claude, OpenAI, Gemini, LangGraph, MCP, RAG, vector search, voice AI, structured outputs, guardrails
- **Location:** Pakistan. Works U.S. or European hours. Open to senior roles, remote or with relocation
- **Education:** BSc Computer Science, University of Peshawar, GPA 3.78 of 4
- **Contact:** the "Email me" button on https://uzair004.github.io, or https://www.linkedin.com/in/uzair004

## Domain knowledge

- **Telehealth and e-prescribing (CarePortals):** orders (more than 80,000 a year), medical intake, three physician networks, lab tests, prescriptions (more than 50,000 recorded), 15 pharmacy and fulfillment partners, subscriptions and refills, HSA and FSA payments, rules that differ by state
- **Health records and wearables (Augi Passport, Augi Echo):** FHIR medical records, lab biomarkers, vitals, sleep and activity data, developmental milestones, therapy activities, clinician review
- **Staffing and workforce (DigiStaff):** job posting, applicant screening, compliance documents, shift scheduling, time and attendance, timesheets, payroll
- **Digital identity and e-KYC (meraID):** ID card OCR, face match, national ID checks, passwordless sign-in, digital signatures
- **HR and finance operations (Outpost):** recruiting, leave, payroll and overtime, projects, invoices, cash flow
- **Marketplaces and payments (AKASH):** practitioner verification, bookings, wallets, commission, refunds, payouts

## Strongest results

| Result | Where | His part |
|---|---|---|
| Two health apps acquired by CVS | Augi Health (Echo and Passport) | Built Echo's AI features and AI platform, and Passport's health data platform |
| 12 weeks from first commit to App Store submission | Augi Echo | Largest contributor on the team |
| Orders up 11x in a year, 40+ clinics, 50 states | CarePortals | Platform result by the whole team. He ships payments, subscriptions and pharmacy integrations |
| Users doubled, 15,000 to nearly 30,000 | DigiStaff | Led the backend team through the growth |
| AWS spend down 45%, more than $23,000 a year saved in total | DigiStaff | Led the analysis, the client decision and the delivery |
| $12 to process 10,000 resumes, against $215 or more from vendors | DigiStaff | Designed and built the AI pipeline and search |
| About $20,000 a year avoided | Augi Passport | Compared six options, then designed and built the platform in-house |
| Logging a moment: 2 to 3 minutes of typing down to about 10 seconds of speech | Augi Echo | Built the voice AI features |
| Payment confirmation from 83 seconds to 7, in testing | CarePortals | Redesigned the flow |
| 4 shared devices instead of up to 12, one server instead of six | DigiStaff | Designed and built the shared check-in system |
| About 5 minutes of downtime to move a live database | DigiStaff | Planned it, carried it out and published the method |
| Pakistan's first digital identity app, about 10,000 identity checks | meraID, at ProductBox | Core developer |

## What he is a strong match for

- **AI engineer:** AI features in products real people use: agents with tools and human approval, RAG with checkable sources, voice AI, structured extraction, several AI vendors with failover, safety for medical data, and cost control.
- **Product engineer:** decides what to build and what it is worth, then ships it: build-or-buy, a first release in 12 weeks, checkout and payments, and growth on a shared platform.
- **Forward deployed engineer:** works with the client directly: presents options with costs and risks, fits new software into systems the client already has, and measures the savings afterwards.
- **Full-stack engineer:** interface, service, AI, data and cloud. React, Next.js and React Native in front, Node.js and NestJS behind, on AWS.
- **Backend or platform engineer:** event-driven systems, multi-tenant data, payments, queues, live migrations and infrastructure as code.

## How he works

- **Ownership:** takes a problem from the first decision to production and to the bill afterwards.
- **With AI agents:** he sets the goal, the rules and the trade-offs. Agents plan, build, test and do a first review. He decides what ships and owns the result. At Algorithm, agents also handle support, triage, releases and code review for his team.
- **With clients:** explains choices in plain words, with cost and risk side by side.
- **With engineers:** reviews architecture and code, and mentors junior engineers.

## Experience

### CarePortals, Senior Software Engineer (2026 to present)
U.S. telehealth platform behind more than 40 online clinics in all 50 states. Works on payments (including HSA and FSA cards), subscriptions and pharmacy integrations, from interface to backend.

### Augi Health, Senior Software Engineer (2025 to 2026)
Two digital health products, both acquired by CVS: Echo, a care app for families of autistic children and their clinicians, and Passport, a health records and wearables app. Built AI features, the shared AI platform and the health data platform.

### Algorithm, Senior Software Engineer (2025 to present)
Builds the agentic AI layer and backend services of Outpost, an AI-native company workspace. Built the client-system integration of an AI voice receptionist for a U.S. service business. Reviews architecture and mentors engineers.

### DigiStaff, Senior Backend Engineer (2024 to 2025)
Workforce platform in Canada for hiring, shifts, check-in and payroll. Led the backend team while users doubled to nearly 30,000, cut AWS spend by 45%, and built AI resume search and a shared check-in system.

### ProductBox, Full-Stack and Backend Engineer (2021 to 2024)
Product studio in Pakistan. Core developer of meraID, the country's first digital identity app. Also worked on hiring and supply-chain products.

### Vacuole, Software Engineer (2020 to 2021)
Multi-currency online marketplace for independent makers.

### Freelance: AKASH
Wellness marketplace with bookings, live video, wallets and payouts. Built the backend from the first line and most of the admin dashboard.

## Questions a hiring team asks, answered with evidence

### Has he shipped AI that real people depend on, or only demos?

Shipped. The clearest case is Augi Echo, a care app for families of autistic children. Parents record what happened in their own words, and AI turns it into health records, follow-up tasks and a weekly update. Logging a moment went from two to three minutes of typing to about ten seconds of speech.

What separates it from a demo is what happens when things go wrong:

- **An AI vendor goes down.** Each vendor has its own queue, so one outage does not stop the product. Work waits instead of being retried in a loop, which would multiply cost.
- **A release lands in the middle of a job.** The server gives running AI jobs 120 seconds to finish. He accepted slower releases so a parent never loses a note.
- **A clinician acts on an answer.** The assistant can only cite from a fixed list of the child's records and published research, so it cannot invent a source.

The app was built and sent to the App Store in 12 weeks, and was later acquired by CVS. He has also shipped AI in DigiStaff (resume search) and works on the agent in Outpost.

### How does he decide what to build, and what not to?

He puts a cost and a risk next to each option before writing code. Three examples:

- **Build instead of buy.** A vendor wanted more than $2,000 a month for wearable data in Augi Passport, and its data had no hourly detail. He compared six alternatives. One could not handle updates to past readings, and another was far more than the product needed. He built it in-house, which avoided about $20,000 a year. The price was owning the system, and he says so openly.
- **Build on cheap parts instead of a finished service.** Resume parsing vendors charged between $215 and $1,640 for 10,000 resumes. He designed a pipeline that does it for about $12.
- **Question the manual.** A device vendor recommended separate fingerprint devices and a server for each of six client companies. The real problem was matching a scan to the right company, which software could solve. Four devices and one server did the job.

### Can he own a risky change from start to finish?

Yes. At DigiStaff, the database behind every client company was about to lose support, and there was no direct upgrade path. His steps:

1. He studied the problem first, then wrote two complete plans, each with its own steps, checks and way back.
2. He compared them on complexity, risk, downtime, testing, application changes and rollback, and presented the options to the client.
3. They chose to upgrade in place. It was harder to undo, but no service had to change, and a final snapshot covered the added risk.
4. The new database joined as a copy, caught up while people kept working, and took over with about five minutes of downtime.
5. He then tuned it from the real load. The AWS bill fell by about 45%, measured on the actual invoices. With shared servers added, savings passed $23,000 a year.

He published the method afterwards so other engineers could use it.

### Has he led people?

Yes, as a hands-on lead. At DigiStaff he led a small backend team that took over a live platform for many client companies. They first had to rebuild an understanding of how it worked, then kept payroll, attendance and notifications running while users grew from about 15,000 to nearly 30,000. At Algorithm he leads architecture and code reviews and mentors junior engineers. His style is to explain the reason behind a change, so the next decision is better too.

He has not managed a large department, and does not claim to.

### Is he right for a forward deployed or client-facing role?

It fits how he already works: learn how the client really operates, fit into what they have, then prove the result.

- **AI voice receptionist, U.S. service business.** The client's own system had to stay as it was. He built a layer between it and the voice agent, so either side can change without breaking the other. The AI answers, books the job and passes the caller to staff when it should not decide. He also found and fixed a production bug in that handover.
- **DigiStaff, Canada.** He explained options, costs and risks to the client's decision makers in plain words, then delivered what they chose.
- **meraID, Pakistan.** He wrote the guide and built the API that outside engineering teams used to add digital sign-in. Partners ask for the result instead of receiving a callback, because not every partner could offer a public address.

### Does he understand healthcare and sensitive data?

He has worked on three U.S. health products: CarePortals, Augi Echo and Augi Passport. That covers medical records in the FHIR standard, wearables, prescriptions, labs, pharmacies and HSA/FSA card payments. Two decisions show how he thinks about it:

- **Medicine is not a normal retry.** If sending a prescription order fails, the system does not simply try again, because sending twice is worse than sending late. It alerts staff, and a person decides.
- **AI gets the least access that works.** In patient chat on CarePortals, built by the team, account tools exist only after a verified login and return approved fields. The rule is in the code, so a clever message cannot talk the AI out of it.

### Can he be trusted with money and payments?

Payments have been a main part of his work at CarePortals. After paying with a health card, patients waited on a loading screen for the processor's confirmation, which took 83 seconds. He split the problem in two: show the order right away as pending, and mark it paid only when the signed confirmation arrives. The wait fell to about 7 seconds in testing, and a repeated message cannot create a second order or charge. He later checked a pricing change against about 192,000 real cart and promotion combinations and got identical results.

For AKASH, he designed wallets and payouts for practitioners: earnings stay pending until the session is over, a payment that arrives after a booking expires is refunded once, and a failed payout returns to the balance.

### Is he a backend engineer who also does some frontend?

His deepest experience is in backend and cloud, and he ships the rest of the product too. At Augi he built the clinician assistant from the React interface to the service and the safety checks, and worked across the React Native apps, including charts and health data from the phone. At CarePortals he delivers features from the interface to the event handlers behind it. For AKASH he built the backend and most of the admin dashboard.

### How does he use AI agents in his own work?

As a team he is responsible for. He writes down the goal, the rules and what "done" means. Agents plan, build and test, and a separate one reviews, because the author of a change is a poor judge of it. He decides on trade-offs and what ships. The skill that matters is still judgement: knowing whether code that works is also the right code.

### How fast does he deliver?

Augi Echo went from its first commit to App Store submission in 12 weeks, with a mobile app, a clinician dashboard, a backend and AI features. He had the most commits on that team. Speed came from deciding early what not to build and from making failures safe, so releases could keep going.

### Where is he less of a fit?

Research roles that train new AI models, pure visual design, and management roles with no hands-on engineering. His strength is turning AI and software into products that work and pay off.

## Products in detail

In this section, "I" is Muhammad.

### CarePortals: Telehealth platform, U.S.

11x more orders in a year, with twice the clinics. A telehealth platform that takes a patient from order to medical intake, physician review, lab tests, prescription and pharmacy, in all 50 states.

What it handles: Orders a year (80,000+), Medical intake forms (400+), Physician networks (3), Prescriptions (50,000+), Pharmacy partners (15), Orders renew automatically (4 in 10).

**On screen:** CarePortals clinic console. The orders chart rises 11 times in one year. A list shows orders at physician review, sent to pharmacy and shipped. On a phone, a patient follows a treatment from payment to physician approval, pharmacy, delivery and the next refill.

#### 11x more orders in a year

A clinic brings its brand. CarePortals runs the rest.

- **My role:** I ship payments, subscriptions and pharmacy integrations, from interface to backend.
- **Results:** 11x more orders in a year; 40+ clinics, twice as many as before; 80,000+ orders a year, in all 50 states
- **One codebase, many brands:** Stores, health records, CRM, help desk and automation are configured per clinic instead of being built per clinic.
- **Growth without new servers to manage:** Orders grew 11x and clinics doubled on the same multi-tenant, serverless foundation.
- **Events connect the parts:** Checkout publishes a fact, and other services react. New behavior can be added without touching checkout.
- **27 services behind stable contracts:** Adapters hide each partner’s protocol. The pharmacy integration I built adds new pharmacies through configuration.
- **Built with:** Multi-tenant SaaS, Next.js and React, NestJS, AWS serverless, Healthcare

#### 27 services working as one

One prescription touches a clinician, a lab, a pharmacy and a payment. Patients see one simple order.

- **My role:** A team platform. I design and ship its pharmacy and payment integrations.
- **Results:** 27 connected services; 15 pharmacy partners; 50,000+ prescriptions
- **Events instead of a long chain:** Each change is published once, and independent services react to it. A broken workflow cannot block a pharmacy order.
- **Queues protect the database:** Serverless can scale faster than a database accepts connections. Limited workers turn a burst into a short wait.
- **Send once, even if asked twice:** Cloud events can be delivered more than once. A fresh check before every send stops the second one.
- **A person instead of a retry:** For medicine, a duplicate is worse than a delay. Failed sends raise an alert, and staff decide.
- **Wait for days without running:** Step Functions hold a follow-up for days, then return it to the queue. Nothing runs or costs compute meanwhile.
- **Built with:** EventBridge, SQS, Step Functions, Partner APIs, Healthcare integrations

#### Patients stop waiting at checkout

Patients used to watch a loading screen after paying. Now they see their order.

- **My role:** I redesigned the confirmation flow, then extended it to subscriptions.
- **Decision:** Showed the order right away instead of making patients wait. 83 seconds became 7.
- **Results:** 7 s to confirm a payment in testing; 83 s before the redesign; 1 charge even if a message arrives twice
- **Two messages, no fixed order:** The return page is fast but proves nothing. The webhook is reliable but slow. Waiting for it left patients on a loading screen.
- **Create the order on return:** The order appears at once as pending. In testing, the wait fell from 83 seconds to 7.
- **Only the webhook confirms money:** A signed webhook is the single source of truth for payment, whichever message arrives first.
- **Make duplicates harmless:** An atomic claim allows one winner, so repeated messages cannot create a second order or a second charge.
- **Built with:** Payments, HSA and FSA cards, Webhooks, Subscriptions, MongoDB

#### An AI front desk for online healthcare

Patients get quick answers about orders, and a real clinician when it matters.

- **My role:** A team product. I’m a senior engineer on the platform, across payments, subscriptions and pharmacy.
- **Results:** 40+ U.S. clinics on the platform; 50 states covered; 11x more orders in a year
- **One chat, very different risks:** A late parcel and a new symptom can arrive in the same conversation.
- **Permissions live in code:** Account tools exist only after a verified login and return approved fields, never the raw record. A prompt cannot override that.
- **Urgent symptoms take a direct route:** Red flags skip the normal questions and go straight to the medical team.
- **Separate queues, clear ownership:** Support, pharmacy and medical requests go to the people responsible for each.
- **Built with:** Human in the loop, Tool calling, Claude, Vercel AI SDK, Healthcare AI

### Augi Echo: Care app for families of autistic children and their clinicians

Acquired by CVS. Built and sent to the App Store in 12 weeks. Autism care for families and clinicians: speech, behavior and therapy progress in one record.

What it handles: Voice observations, Medical records (FHIR), Developmental milestones, Therapy activities (daily), Weekly care summary, Clinician review.

**On screen:** Augi Echo on two phones and a clinician dashboard. A parent records an eight-second voice note about a child’s first two-word request. The app shows a weekly update, today’s activities and a therapy report in plain language. The clinician sees progress in speech, sleep and daily skills.

#### Parents talk, AI does the paperwork

Augi Echo helps families of autistic children and their clinicians stay on the same page.

- **My role:** I built the AI features and the AI platform behind them, from project start to App Store.
- **Decision:** Slower releases in exchange for never losing a parent’s note.
- **Results:** 10 s to log a moment, down from 2 to 3 minutes of typing; App Store from the first version to release; CVS acquired the app
- **One product, two kinds of users:** Families use records, activities, milestones and weekly updates. Clinicians follow the same child from a dashboard. AI connects both sides.
- **One recording, many AI jobs:** A voice note looks like one simple action. Behind it, several models must finish in order, on unreliable networks and shared rate limits.
- **Isolate each AI provider:** Each provider has its own queue with backpressure, so a slow vendor cannot slow the rest of the product. I hardened this design and planned its migration.
- **When a provider goes down:** Overloaded work is deferred instead of retried in a loop. An outage no longer multiplies traffic or cost.
- **Slower deploys, no lost work:** A 120-second drain lets running AI jobs finish before a server stops. Releases take longer, and users never see half a result.
- **Jobs that heal themselves:** Sweepers find work stranded by a crash and resume it. Kill switches turn off one AI feature without a release.
- **Built with:** Multi-provider LLMs, Voice AI, BullMQ and Redis, NestJS, React Native

#### Medical answers clinicians can check

Clinicians ask about a child in plain words and get an answer they can check.

- **My role:** I built it end to end: interface, service, prompts and safety.
- **Results:** Every answer shows where it came from; 2 sources combined: patient records and research; CVS acquired the app
- **An answer someone will act on:** The assistant works over private medical records, so a confident mistake is worse than no answer.
- **Untrusted input reaches the model:** Scope and prompt-injection guardrails limit what the assistant will respond to and act on.
- **Bind the model to evidence:** The model receives a citation manifest and can only point to records and papers on that list. Clinicians can open every source.
- **Responsive and controlled:** Answers stream as they are written, and Redis rate limits keep usage within bounds.
- **Built with:** RAG, Citations, Guardrails, Streaming UI, React and NestJS

### Augi Passport: Health records and wearables app

Demo to App Store in seven major versions. Wearables, lab results and medical records in one health app. Acquired by CVS.

What it handles: Wearables (Apple Watch, Oura, Garmin), Health records (FHIR), Lab biomarkers (80+), Vitals and sleep (25 data types), Trends (up to a year), AI health assistant.

**On screen:** Augi Passport on two phones: heart rate, sleep and movement on one, lab results, medications and conditions on the other. Apple Watch, Oura Ring, Garmin and hospitals are connected.

#### Every health signal in one app

Augi Passport brings wearables, medical records and AI into one app.

- **My role:** I designed and built the health data platform, and worked across the mobile app.
- **Decision:** Built our own instead of paying over $2,000 a month. About $20,000 a year avoided.
- **Results:** $20,000 avoided a year, roughly, by building in-house; Up to 90% less storage; CVS acquired the app
- **A simple chart, a hard data problem:** People expect a year of history to open as quickly as today.
- **Keep two clocks:** Every reading stores local time and UTC. Travel cannot overwrite data or split a night’s sleep across two days.
- **Compute before people ask:** Hourly, daily and monthly aggregates stay ready. Recent data is live, and late readings update history in the background.
- **Compress by person:** Columnar compression cut storage by up to 90%, while one person’s history stays fast to read and correct.
- **Build instead of buy:** I costed six alternatives to a vendor charging over $2,000 a month. Owning it meant more responsibility, and avoided about $20,000 a year.
- **Built with:** React Native, HealthKit and wearables, TimescaleDB, FHIR records, Data platform

### Outpost: AI-native company workspace, at Algorithm

12 in 1. A whole company, run in plain language. One AI-native workspace for HR, finance and operations, going from internal tool to product.

What it handles: Recruiting, Employees and leave, Payroll and overtime, Leads and clients, Projects, Invoices and cash flow, Assets and equity.

**On screen:** Outpost workspace with people, business and finance tools. The AI assistant reads a CV, prepares a new candidate for the backend role and waits for a person to allow it.

#### A whole company, run in plain language

Outpost is an AI-native operating system for a company. People say what they need, and the agent gets it done.

- **My role:** I build the agentic AI layer and the backend services behind it, from payroll to hiring.
- **Decision:** An uploaded file is information for the agent, never an instruction it follows.
- **Results:** 12 in 1 business tools in one workspace; 1 agent that works across all of them; Internal to SaaS becoming a product for other companies
- **An agent inside the whole business:** It works beside hiring, payroll, invoices and client records, with a person’s own permissions.
- **The API becomes the toolset:** Capabilities are generated from the platform’s own API, so the agent follows the same validation and permission rules as every screen.
- **An uploaded file is untrusted:** I built file reading as data, never as instructions. Each file gets one bounded, cached digest, so cost is fixed too.
- **A person approves the exact action:** Before anything is written, a card names the record and every file involved. Files are only loaded after approval.
- **Fail closed:** Only files from the same conversation can be used. If the system cannot prove where a file came from, it refuses.
- **Built with:** Agentic AI, LangGraph, MCP, Human approval, Node.js and React

### DigiStaff: Workforce platform, Canada

2x the users while I led the backend. Staffing and workforce management for companies in Canada, from 15,000 to nearly 30,000 users.

What it handles: Job posting, Applicant screening (AI search), Compliance documents, Shift scheduling, Time and attendance (QR, PIN, fingerprint), Timesheets, Payroll.

**On screen:** DigiStaff for business: people working now, unfilled shifts, new sign-ups, applicants moving through documents to approval, and shift coverage. A worker’s phone shows a check-in code for a night shift.

#### 2x the users while I led the backend

DigiStaff runs the whole working day for staffing companies in Canada.

- **My role:** I led the backend team through the growth and kept payroll and attendance running.
- **Results:** 2x users, to nearly 30,000; 10 to 15 client companies, up from about 5; 45% lower AWS spend
- **The whole working day in one platform:** Hiring, document checks, shifts, attendance, timesheets, payroll and training for nearly 30,000 users, across many competing client companies.
- **Isolation by database:** Each client has a separate database. A wrong tenant finds nothing, instead of another company’s data.
- **One worker, many employers:** Shared profiles exist once and appear inside each client database through foreign tables.
- **A fingerprint has no tenant:** A scan says who the person is, not which client they work for. Check-in resolves that before anything is recorded.
- **Payroll that is safe to repeat:** A rerun or a repeated message never pays someone twice.
- **Built with:** Technical leadership, Multi-tenant SaaS, PostgreSQL, AWS Lambda, Client delivery

#### 45% off the client’s AWS bill

The platform was growing, and so was the bill. I brought the bill down while the growth continued.

- **My role:** I led the analysis, presented the options to the client and delivered the change.
- **Decision:** Gave the client two plans with costs and risks. The one we chose cut AWS spend by 45%.
- **Results:** 45% lower AWS spend; $23,000+ saved a year, shared servers included; 2x users in the same period
- **Paying for idle capacity:** The old engine scaled in large steps and had to stay on, so quiet hours cost almost as much as busy ones.
- **Change the engine, then tune it:** Aurora v2 scales in half-unit steps. I set the range from observed load instead of guesswork.
- **45% lower, and it stayed there:** With shared servers added, savings passed $23,000 a year while the user base doubled.
- **Built with:** Cost engineering, AWS, Client presentation, Capacity planning, Aurora

#### $12 to read 10,000 resumes

Managers describe who they need in one sentence and get a shortlist.

- **My role:** I designed and built it, from upload to search. Managers at several client companies adopted it.
- **Decision:** Kept the old search next to the AI one, so managers could switch when they trusted it.
- **Results:** $12 to process 10,000 resumes; $215+ what vendors charge for the same work; Nearly 30,000 people on the platform
- **The simple part people see:** A manager types one sentence. The quality of the result depends on everything that happened before.
- **Five stages, each with one job:** SQS and EventBridge Pipes feed a Step Functions pipeline, so every resume has a visible status at every stage.
- **Enforce structure at the model:** Extraction decodes against a response schema instead of hoping for valid JSON. Stable IDs mean a second run updates the same person.
- **No blind retries on LLM calls:** A failure goes to a dead-letter queue with an alarm. Some resumes need a second look, and costs stay predictable.
- **Meaning and keywords together:** Vector and hybrid search run inside each client’s boundary. Processing 10,000 resumes costs about $12.
- **Built with:** Structured outputs, Vector and hybrid search, Gemini, Step Functions, Weaviate

#### 4 devices instead of 12

The vendor’s manual said every client needed its own devices and server. I found a better way.

- **My role:** I designed and built the shared check-in system.
- **Decision:** Shared the devices instead of following the vendor’s manual. 4 devices, not up to 12.
- **Results:** 4 devices instead of up to 12; 1 server instead of 6; 6 companies sharing one setup
- **Built with:** Device integration, Biometric check-in, AWS Lambda, PostgreSQL, Systems design

#### 5 minutes to move a live database

The database behind nearly 30,000 users was about to lose support. It had to move without stopping their work.

- **My role:** I planned the move, carried it out and published the method.
- **Decision:** Upgraded in place instead of moving to a copy, so no service had to change.
- **Results:** 5 min of downtime for the whole platform; 45% lower AWS spend; 0 services to change
- **No direct path forward:** Serverless v1 cannot host a v2 instance, and every client database lived in that one cluster.
- **Use a temporary bridge:** Converting to a provisioned cluster in place kept its identity and opened the way to v2.
- **Bring v2 up as a replica:** The new instance joined the same cluster and caught up while the platform kept working.
- **Promote, then clean up:** A controlled failover moved traffic to v2, with about five minutes of downtime.
- **Harder rollback, zero redeploys:** A separate copy would have been easier to undo. Upgrading in place meant no service, permission or address had to change.
- **Built with:** Aurora Serverless v2, PostgreSQL, Zero-redeploy migration, AWS CDK, FinOps

### AKASH: Wellness marketplace, freelance client

3 in 1. Client app, healer app and admin. A marketplace for wellness practitioners and their clients. I built its backend from the first line.

What it handles: Practitioner verification, Booking, Live video session, Wallet and earnings, Commission, Payout (Stripe Connect).

**On screen:** AKASH on two phones and an admin screen: a live video session, a search for practitioners in Reiki, yoga and Tai Chi, and payouts that are paid, pending or ready to retry.

#### Book, meet and get paid in one marketplace

A wellness marketplace where people find a healer, meet by video and pay in one place.

- **My role:** I built the backend, from data model to deployment, and most of the admin dashboard.
- **Decision:** Refund late payments automatically, so two people never end up in one session.
- **Results:** 3 in 1 client app, healer app and admin; Live video sessions inside the app; Automatic refunds, earnings and payouts
- **Two apps and an operations console:** Clients discover, book, pay and meet. Healers manage schedules and earnings. Staff handle verification, sessions, refunds and payouts.
- **Two people, one time slot:** A booking holds the slot while payment runs. Overlapping sessions are stopped before anyone is charged.
- **The payment that arrives too late:** If a hold expires and the payment still succeeds, the system refunds it automatically, exactly once.
- **Earned, but not yet available:** Healer earnings stay pending until the session is complete. Balances use whole cents and change only inside database transactions.
- **Payouts that can fail safely:** Every withdrawal carries its own idempotency key. If Stripe rejects it, the balance returns and staff can retry.
- **Built with:** Marketplace, Stripe Connect, Live video with Agora, PostgreSQL, BullMQ

### meraID: Digital identity app, at ProductBox

1st digital identity app in Pakistan. Digital identity and e-KYC: prove who you are, sign in and sign documents from a phone.

What it handles: ID card scan (OCR), Face match, National ID check (automated), Passwordless sign-in, Digital signature, Partner API.

**On screen:** meraID on a phone. A bank asks the person to approve a transfer. The same identity works for online banking, bank transfers, loan agreements and opening an account.

#### Pakistan’s first digital identity app

meraID lets people prove who they are from their phone, without a password.

- **My role:** I became the core developer: sign-in flow, partner API and integration guide.
- **Decision:** Let partners check for the answer themselves, so any partner could connect.
- **Results:** 1st digital identity app in Pakistan; About 10,000 identity checks; Up to 5 organizations used it for sign-in
- **Approval instead of a password:** A person confirms a request on their own phone.
- **Screenshots and replays:** The code on screen changes every second and is tied to one request, so a copied image quickly stops working.
- **The key never leaves the phone:** The server verifies signatures without ever holding a person’s private key.
- **Simple for partners to adopt:** Partners create a request and collect the result. That costs extra calls, and saves them from exposing a callback endpoint.
- **Built with:** Digital identity, Computer vision and OCR, Public API, AWS Lambda, Security

### AI voice receptionist: Voice AI for a U.S. service business, at Algorithm

Call to booking. An AI receptionist that fills the calendar. It answers customer calls for a U.S. service business.

What it handles: Inbound call, Service request, Availability, Job booking (in the CRM), Confirmation, Staff handoff.

**On screen:** AI receptionist. A caller says the water heater is leaking. The AI offers Thursday at one, and the job appears as confirmed in the client’s schedule.

#### An AI receptionist that fills the calendar

An AI receptionist for a U.S. service business. Callers get an answer, and the business gets the booking.

- **My role:** I built the integration with the client’s system and fixed the live handover to staff.
- **Results:** Answers customer calls, by voice; Books the job in the client’s own system; Hands over to a person when needed
- **The client’s system stays as it is:** The CRM was the source of truth for the business, so the new product had to fit around it.
- **Put a typed boundary between them:** An anti-corruption layer keeps the vendor’s formats and errors out of the voice product. Either side can change on its own.
- **Assume the other system will fail:** Configuration is checked at startup, failures become clear domain errors, and retries back off.
- **A person is always reachable:** When the agent should not decide, the caller is transferred to staff. I also fixed a production bug in that path.
- **Built with:** Voice AI, Twilio and Retell, CRM integration, Client delivery, NestJS

### pennyllm: pennyllm, his own AI gateway

1 call to every AI provider, even when one is down. A TypeScript router I designed and wrote, free and open on GitHub.

What it handles: Request, Rate limit, Key rotation, Provider failover, Circuit breaker.

**On screen:** pennyllm diagram: one app call goes to a router, which tries two keys of the first AI provider, then a second provider, then a last resort.

#### 1 call to every AI provider

Your app asks once. The router finds a provider that is working.

- **My role:** My own project. The code is on GitHub (https://github.com/uzair004/pennyllm-router).
- **Results:** 1 call for every AI provider; Automatic switch when one fails; Open source free to use
- **One interface, an ordered chain:** The application makes one call. The router owns model order, limits and error handling.
- **First, rotate the key:** When a key hits its limit, it cools down with exponential backoff and the next key takes over.
- **Then, change provider:** If a provider is unavailable, traffic moves down the chain. Vendor errors are translated, so they never leak into the application.
- **Stop calling what is broken:** A rolling-window circuit breaker opens after repeated failures, then sends a small probe before trusting the provider again.
- **Built with:** TypeScript, LLM gateway, Failover, Circuit breaker, Vercel AI SDK

## Technologies

- **AI:** AI agents, tool calling, RAG, vector search, voice AI, Claude, OpenAI, Gemini, LangGraph, MCP, guardrails, structured outputs, prompt-injection defense, cost control
- **Backend:** Node.js, TypeScript, NestJS, Express, Python, GraphQL, REST, WebSockets, BullMQ, event-driven systems, payments, webhooks
- **Frontend and mobile:** React, Next.js, React Native, TanStack, HealthKit, real-time interfaces, App Store releases
- **Data:** PostgreSQL, Aurora, MongoDB, TimescaleDB, Redis, Weaviate, DynamoDB, FHIR health records
- **Cloud:** AWS Lambda, Step Functions, SQS, EventBridge, AppSync, S3, CDK, CloudWatch, Docker, CI/CD

## Open source and writing

- pennyllm, a gateway that switches between AI providers when one fails: https://github.com/uzair004/pennyllm-router
- Crowdtone, a side project that reads the comments under a YouTube video and sorts them by emotion with AI, to show how people really reacted: https://github.com/uzair004/youtube-comment-analyser
- Candidate Finder, semantic resume search: https://github.com/uzair004/candidate-finder-ai
- Missing Person Finder, face matching: https://github.com/uzair004/missing-person-finder
- Aurora migration strategies, compared: https://dev.to/uzair004/migrate-aurora-v1-strategies-explained-3e7d
- Aurora v1 to v2, a practical guide: https://dev.to/uzair004/aurora-v1-to-v2-migrating-via-snapshot-and-restore-a-step-by-step-guide-5c02

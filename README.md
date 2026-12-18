<div align="center">

<img src="assets/banner.svg" alt="Emergency Car Services – Project Management Plan" width="100%"/>

<br/>

![Type](https://img.shields.io/badge/Type-Project_Management_Plan-b91c1c?style=for-the-badge)
![Duration](https://img.shields.io/badge/Duration-24_weeks-f97316?style=for-the-badge)
![Budget](https://img.shields.io/badge/Budget-BDT_32%2C02%2C268.75-15803d?style=for-the-badge)
![Team](https://img.shields.io/badge/Planned_team-17_people-2563eb?style=for-the-badge)

**A full project-management plan for _Emergency Car Services (ECS)_: one platform for emergency roadside help, pre-booked car maintenance and an auto-parts marketplace.**

### 📄 [Read the full plan (PDF)](docs/ECS-Project-Management-Plan.pdf) · [Word version](docs/ECS-Project-Management-Plan.docx)

</div>

---

## 📖 About

When a car breaks down in a city like Dhaka, there is no single trustworthy place to turn. Drivers fall back on personal contacts and face long waits and unpredictable prices. **ECS** brings the whole journey into a **native Android app** for customers and service providers, plus a **web dashboard** for admins, garage owners and shopkeepers.

> This repository holds the **planning documentation** produced for the **Software Development Project Management** course at **AIUB** (Summer 2025-26): estimation, budgeting, scheduling, risk and quality planning for a real-world-style client brief.

## 🧩 System modules

| # | Module | What it delivers |
|:--:|---|---|
| 1 | 🚨 **Emergency Assistance** | Request a tow truck or mechanic, live GPS tracking, instant status updates |
| 2 | 📅 **Pre-Booking & Scheduling** | Book maintenance, washing and detailing with partner garages; time slots, prices and reminders |
| 3 | 🛒 **E-Commerce Marketplace** | Spare parts and accessories, cart, checkout with **bKash / Nagad / bank**, order tracking |
| 4 | 👤 **User Accounts & Profiles** | Role-based access for **6 roles**: customer, mechanic, tow-truck driver, garage owner, shopkeeper and admin |
| 5 | 🛠️ **Admin Dashboard** | Manage users, listings, orders, inventory and reports |

<img src="diagrams/use-case-diagram.png" alt="Use case diagram" width="720"/>

## 📊 Plan highlights

### 1. Effort estimation: two methods compared

| Method | Result |
|---|---|
| **Basic COCOMO** (semi-detached, 350 KLOC) | E = 3.0 × 350^1.12 ≈ **2,120 person-months** |
| **Expert judgment** (Agile velocity, AI-assisted) | ≈ **93 person-months** with a **17-person** team |

Both numbers lead to the same decision: build the **five core modules** in AI-assisted Agile sprints inside a 24-week contract, and handle the remaining COCOMO effort through the maintenance agreement.

### 2. Budget

| Item | Amount (BDT) |
|---|---:|
| Total base cost (8 phase heads) | 25,61,815 |
| Profit margin (25%) | 6,40,453.75 |
| **Final quoted budget** | **32,02,268.75** |
| Contingency reserve (= total risk exposure) | 5,45,000 |

<img src="diagrams/wbs-cost-distribution.png" alt="WBS cost distribution" width="720"/>

### 3. Process model and sprints

A **hybrid model**: phase-gated at the top level (requirements → design → development → testing → deployment → training), with **5 two-week Agile sprints** inside the development phase.

<img src="diagrams/sprint-plan.png" alt="Sprint plan" width="720"/>

### 4. Schedule: Activity Network Diagram and critical path

14 activities (A–N), with a forward and backward pass. **Critical path: A → B → C → E → F/H → G/I → J → K → L → M → N = 24 weeks.** Only activity D has float, and only one week of it.

<img src="diagrams/activity-network-diagram.png" alt="Activity network diagram" width="720"/>

### 5. Risk management

- **Risk register** with probability and impact scoring for 9 risks (business, technical, schedule, security, …)
- **Risk Exposure (RE)** calculated for the top 5 risks: total **BDT 5,45,000**, held as the contingency fund
- **RMMM plan**: Agile sprints, daily stand-ups, modular REST design, AI-generated tests and cross-training

## 🗂️ What the plan covers

`Introduction` · `Objectives & Scope` · `Justification` · `System Overview` · `Stakeholder Analysis` · `Effort Estimation (COCOMO + Expert Judgment)` · `WBS` · `Budget` · `Feasibility Study` · `System Components & Tech Stack` · `Process Model` · `Schedule & Milestones` · `Activity Network Diagram` · `Risk Analysis` · `Quality Control & Warranty`

## 🙋 My role

This was a **group project**. My role in the plan was **project management, planning and stakeholder communication**.

## 📁 Repository contents

```
emergency-car-services-pmp/
├── README.md
├── docs/
│   ├── ECS-Project-Management-Plan.pdf    # full 31-page plan
│   └── ECS-Project-Management-Plan.docx   # editable version
├── diagrams/    # use case, WBS cost chart, sprint plan, activity network
└── assets/banner.svg
```

---

<div align="center">

**[Sadab Shadman](https://github.com/shadman-Browncheez)** · American International University-Bangladesh (AIUB)

⭐ Star the repo if you found it useful!

</div>

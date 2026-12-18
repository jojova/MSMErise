# MSMErise

MSMErise is a full-stack web application for micro, small, and medium enterprises (MSMEs) to manage crowdfunding campaigns, track investments, and list or browse industrial assets. It pairs a React + Vite dashboard frontend with a NestJS REST API backend backed by in-memory stores.

Built alongside [@AjnasNB](https://github.com/AjnasNB) and [@NaveenCJoy](https://github.com/NaveenCJoy), MSMErise won 2nd place at the Summer Startup Festival Archathon at GEC Thrissur (INR 15,000 cash prize).

## Screenshots

![MSMErise Dashboard](docs/screenshots/dashboard.jpg)

## Tech Stack

- **Frontend:** React 18, Vite 3, Tailwind CSS, Material Tailwind, React Router, ApexCharts (`react-apexcharts`)
- **Backend:** NestJS 10, TypeScript, Express, Passport, `jsonwebtoken`, `bcrypt`

## Core Features

- **Dashboard & Portfolio:** View summary metrics, charts, and tables for invested and started projects.
- **Crowdfunding:** Browse active projects and submit new crowdfunding campaigns.
- **Asset Management & Marketplace:** Manage industrial equipment cards and switch between buyer and seller marketplace views.
- **Help Guide & Auth:** Searchable accordion guide for MSME topics, plus user sign-up and sign-in backed by `/users` and `/projects` endpoints.

## Project Structure

```text
MSMErise/
├── backend/
│   ├── src/
│   │   ├── models/      # User and Project TypeScript interfaces
│   │   ├── projects/    # Projects controller, service, and module
│   │   └── users/       # Users controller, service, and module
│   └── test/            # End-to-end test configuration
└── frontend/
    ├── public/          # Static assets and compiled CSS
    └── src/
        ├── data/        # Seed data for dashboard, assets, and guides
        ├── layouts/     # Auth and dashboard shell layouts
        ├── pages/       # Route views (home, portfolio, crowdfunding, marketplace, etc.)
        ├── services/    # API client helpers for users and projects
        └── widgets/     # Reusable cards, charts, and layout components
```

## Quick Start

Start the backend API:

```bash
cd backend
npm install
npm run start:dev
```

Start the frontend development server in a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

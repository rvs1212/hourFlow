# HourFlow

HourFlow is a web-based time tracking and work-hours management application built with Laravel and Vue.js.

HourFlow is a personal work-hours tracker for individuals. Users record their daily shifts and breaks, compare the hours they worked against their own expected schedule, and review weekly and monthly summaries. It is not a team timesheet, payroll or leave-management system.

> **Status:** in development. The application currently contains starter authentication and settings scaffolding. The features below are planned for the MVP and are not yet implemented.

## Tech Stack

- **Backend:** Laravel 12 (PHP)
- **Frontend:** Vue 3 with TypeScript, Inertia.js, Tailwind CSS
- **Database:** MySQL / MariaDB

## Features (Planned MVP)

- **Daily time tracking:** record each shift's start and end time (including shifts that end the next day), multiple paid or unpaid breaks, and optional notes.
- **Flexible work schedules:** choose your working days and expected hours per day. Schedule changes apply from an effective date without rewriting past records.
- **Break management:** reusable named break templates (paid or unpaid) for faster entry.
- **Weekly and monthly summaries:** worked hours, expected hours and the difference between them, plus additional hours, hours below schedule, and paid and unpaid break totals.
- **Time Off and Not Worked days:** mark a full day as Time Off (no hours expected) or Not Worked (expected hours still count).
- **Work calendar and history:** weekly and monthly calendar views, a filterable daily history, and in-app reminders for missing entries.
- **Accounts:** email/password or Google sign-in, guided onboarding, and light/dark appearance.
- **Subscription:** a 14-day free trial with no card required, then a monthly or yearly plan with the same features.

## Requirements

- PHP 8.2 or higher
- Composer
- Node.js and npm
- MySQL or MariaDB

## Local Installation

**1. Clone the repository**

`git clone https://github.com/rvs1212/hourFlow.git`

`cd hourFlow`

**2. Install dependencies**

`composer install`

`npm install`

**3. Configure the environment**

`cp .env.example .env`

`php artisan key:generate`

Update the database configuration in `.env` with your local database credentials.

**4. Run database migrations**

`php artisan migrate`

**5. Start the application**

For Laravel Herd users, ensure the site is linked in Herd, then run:

`npm run dev`

Alternatively, use:

`composer run dev`

## Development

- `npm run dev` — Start the Vite development server
- `npm run build` — Generate production frontend assets
- `php artisan test` — Run Laravel tests



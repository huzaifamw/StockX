# StockX

A web-based inventory and business operations application for managing products, customers, purchase orders, and sales workflows.

**Live application:** https://stock-x-pied.vercel.app

## Overview

StockX brings day-to-day inventory and customer operations into one web interface. The repository includes dedicated areas for inventory, customers, purchase orders, sales, and user profiles.

## Features

- **Inventory management** — maintain product records, SKU codes, pricing, and stock levels.
- **Customer management** — store customer contact and account information.
- **Purchase orders** — organize supplier orders, expected delivery dates, and order items.
- **Sales workflow** — access the sales area from the application dashboard.
- **Authentication** — Supabase-backed user authentication.
- **Persistent data** — PostgreSQL database hosted through Supabase.

## Technology

- Next.js (App Router)
- React
- TypeScript
- Supabase
- Tailwind CSS
- Radix UI and Lucide icons

## Getting started

### Requirements

- Node.js
- npm
- A Supabase project

### 1. Clone the repository

```bash
git clone https://github.com/huzaifamw/StockX.git
cd StockX
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Use the project URL and public anon key from your Supabase project settings. Never commit private service-role keys or other secrets.

### 4. Set up the database

Review the database instructions before running the SQL:

- [Database setup](./DATABASE_SETUP.md)
- [Supabase integration guide](./SUPABASE_SETUP.md)
- [Database migration](./migrations/001_create_tables.sql)

Run the migration in the Supabase SQL Editor for a fresh database. Review the SQL and access policies for your own deployment before applying it.

### 5. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Create a production build |
| `npm run start` | Run the production server |
| `npm run lint` | Run ESLint |

## Project structure

```text
app/
  customers/       Customer management
  inventory/       Product and stock management
  purchase-orders/ Supplier purchase orders
  sales/           Sales area
  login/           Sign-in page
  signup/          Registration page
  profile/         User profile
components/        Reusable interface components
lib/               Shared utilities and Supabase client
migrations/        Database migration scripts
types/             TypeScript types
```

## Configuration and security notes

- Keep environment files out of version control.
- Use Supabase Row Level Security policies that match the roles and permissions of your deployment.
- The SQL setup files are starting points; review and adapt policies before using real customer or business data.

## Contributing

1. Create a feature branch.
2. Make a focused change.
3. Run the lint command and check the affected workflow.
4. Open a pull request with a clear description and testing notes.

## License

No license is currently specified in this repository. Contact the repository owner before reusing or distributing the code.

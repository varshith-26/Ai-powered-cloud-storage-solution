# AI-Powered Cloud Storage Solution

A full-stack cloud storage web application built with Next.js, React, TypeScript, and Appwrite. The application provides user authentication, file upload and management, search, sorting, sharing, storage usage tracking, and file categorization.

## Tech Stack

- Next.js
- React
- TypeScript
- Appwrite
- Tailwind CSS
- Recharts
- React Hook Form
- Zod

## Features

- Email OTP-based authentication
- File upload and cloud storage using Appwrite
- File categorization by type
- Search and sorting of files
- File rename and delete operations
- File sharing with other users
- Storage usage dashboard and charts
- Responsive user interface
- Vault-related file handling and partition records

## Project Structure

- `app/` — Next.js application routes and pages
- `components/` — reusable UI and application components
- `lib/actions/` — server-side user and file actions
- `lib/appwrite/` — Appwrite configuration and client setup
- `public/` — static assets

## Environment Variables

Create a `.env.local` file in the project root and copy the variables from `.env.example`.

Fill in the values for your own Appwrite project. **Never commit `.env.local` or any Appwrite secret key to GitHub.**

## Getting Started

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

## Deployment

The application can be deployed to a Next.js-compatible hosting platform after configuring the required Appwrite environment variables.

## Academic Project

This project was developed as a final-year academic project in Computer Science & Engineering.

# Clubin – Club Management Platform

Clubin is a platform designed around clubs and their operational ecosystem. It aims to bring club-related activities and management workflows together through a unified digital platform.

This repository contains the **Clubin Admin Dashboard**, a web application built to manage KYC verification workflows, review user submissions, and control verification statuses.

## Live Demo

[Clubin Admin Dashboard](https://clubin-eight.vercel.app/)
Use these credentials :-
Username : Hassan_Admin,
Password  : Hassan@example



## Repositories

- **Frontend:** [CLUBIN](https://github.com/Mushirul-Hassan/CLUBIN)
- **Backend:** [Club-Verification-Backend](https://github.com/Mushirul-Hassan/Club-Verification-Backend)

## Features

### KYC Verification Management
- View submitted identity documents and selfies.
- Review user verification applications.
- Track applications across Pending, Approved, Rejected, and Banned statuses.
- Approve or reject verification requests.
- Record rejection reasons.
- Ban users and revoke their generated QR tokens.

### Verification Workflow
- Identity document and selfie submission.
- Age-based approval restrictions.
- Verification status tracking.
- QR token and ticket number generation upon approval.

### Authentication & Security
- JWT-based admin authentication.
- Short-lived access tokens.
- HttpOnly refresh cookies.
- Automatic access-token renewal.
- Role-based route access for administrators.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js, React.js, TypeScript |
| UI | Tailwind CSS, shadcn/ui, Radix UI |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, HttpOnly Cookies |
| File Storage | Cloudinary |
| Deployment | Vercel, Render |

## Architecture

The application follows a client-server architecture:

1. The Next.js dashboard provides the administrative interface.
2. The Express.js backend exposes REST APIs for authentication and verification management.
3. MongoDB stores user submissions, verification statuses, and administrative records.
4. Cloudinary handles identity document and selfie uploads.
5. JWT authentication protects administrative endpoints.

## Multi-Tenancy

Clubin is intended to support a multi-club ecosystem. The current implementation includes an initial `clubId` reference in the submission model, but complete tenant isolation and club-specific access controls are not yet implemented.

## Me

Developed the Clubin web application, including the frontend dashboard, backend APIs, authentication workflows, and KYC verification management.

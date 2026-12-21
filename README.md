# Reactive Resume | Open-Source Reference

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Version](https://img.shields.io/badge/Version-4.4.4-blue)

## Overview

Reactive Resume is an open-source, full-stack web application designed to simplify the creation, customization, management, and sharing of professional resumes.

The platform provides an interactive resume editor, customizable templates, PDF generation, authentication, and self-hosting capabilities.

This repository is maintained as an open-source learning and technical reference to understand modern full-stack application development, software architecture, database integration, authentication, and deployment practices.

## Project Links

- **Reference Repository:** [GitHub](https://github.com/shaikfayaz999/ReactiveResume-Open_Source_Reference)
- **Original Repository:** [Reactive Resume](https://github.com/AmruthPillai/Reactive-Resume)
- **Official Live Application:** [rxresu.me](https://rxresu.me/)
- **Official Documentation:** [Documentation](https://docs.rxresu.me/)

## Key Features

- Create and manage multiple professional resumes.
- Real-time resume editing and preview.
- Multiple customizable resume templates.
- Drag-and-drop section arrangement.
- Custom typography, colors, and page layouts.
- PDF generation and export.
- Public resume sharing through personalized links.
- Email-based authentication.
- Google and GitHub OAuth support.
- Two-factor authentication support.
- Multilingual interface.
- Light and dark themes.
- Optional AI-assisted resume writing using an OpenAI API key.
- Self-hosting support using Docker.

## Technology Stack

| Component                 | Technology                      |
| ------------------------- | ------------------------------- |
| Frontend                  | React, TypeScript, Vite         |
| UI Styling                | Tailwind CSS, Radix UI          |
| Backend                   | NestJS, Node.js                 |
| Database                  | PostgreSQL                      |
| Object Relational Mapping | Prisma                          |
| State Management          | Zustand                         |
| Data Fetching             | TanStack Query                  |
| Authentication            | JWT, Passport.js, OAuth         |
| File Storage              | MinIO                           |
| PDF Generation            | Puppeteer, Browserless Chromium |
| Internationalization      | LinguiJS, Crowdin               |
| Testing                   | Vitest, Jest                    |
| Build System              | Nx Monorepo                     |
| Containerization          | Docker, Docker Compose          |

## System Architecture

```mermaid
flowchart TD
    A[User] --> B[React Frontend]
    B --> C[NestJS Backend]
    C --> D[Prisma ORM]
    D --> E[PostgreSQL Database]
    C --> F[MinIO Object Storage]
    C --> G[Browserless Chromium]
    G --> H[PDF Generation]
    C --> I[Authentication Services]
```

The application follows a modular full-stack architecture where the frontend communicates with backend services responsible for authentication, persistence, file management, and resume generation.

## Project Structure

```text
ReactiveResume-Open_Source_Reference/
│
├── apps/                 # Frontend and backend applications
├── libs/                 # Shared libraries and utilities
├── tools/                # Development and database tools
├── .github/              # GitHub configurations
├── .env.example          # Environment variable template
├── compose.yml           # Docker deployment configuration
├── compose.dev.yml       # Development infrastructure
├── Dockerfile            # Container build configuration
├── package.json          # Dependencies and scripts
├── pnpm-lock.yaml        # Dependency lock file
├── nx.json               # Monorepo configuration
├── LICENSE.md            # Original MIT License
└── README.md             # Project documentation
```

## Application Workflow

1. Create an account or sign in.
2. Create a new resume.
3. Enter personal, educational, and professional information.
4. Select a suitable resume template.
5. Customize the design and layout.
6. Preview changes in real time.
7. Export the resume as a PDF or share its public URL.

## Local Installation

### Prerequisites

Make sure the following tools are installed:

- Git
- Node.js 22.13.1 or above
- pnpm
- Docker
- Docker Compose

### Step 1: Clone the Repository

```bash
git clone https://github.com/shaikfayaz999/ReactiveResume-Open_Source_Reference.git
```

```bash
cd ReactiveResume-Open_Source_Reference
```

### Step 2: Install Dependencies

```bash
pnpm install
```

### Step 3: Configure Environment Variables

Create a `.env` file using the provided `.env.example` file.

Linux or macOS:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure the required database, authentication, storage, and browser service settings.

### Step 4: Start Development Services

```bash
docker compose -f compose.dev.yml --env-file .env up -d
```

### Step 5: Initialize the Database

```bash
pnpm prisma:generate
pnpm prisma:migrate:dev
```

### Step 6: Start the Application

```bash
pnpm dev
```

Default development endpoints:

- Frontend: http://localhost:5173
- Backend: http://localhost:3000
- Health Check: http://localhost:3000/api/health

## Docker Deployment

The included Docker Compose configuration can also be used to run the upstream published application image.

```bash
docker compose up -d
```

Access the application at:

```text
http://localhost:3000
```

Review all environment variables and replace default credentials before exposing the application publicly.

## Available Commands

| Command                | Description                       |
| ---------------------- | --------------------------------- |
| `pnpm dev`             | Start the development environment |
| `pnpm build`           | Build the application             |
| `pnpm test`            | Execute tests                     |
| `pnpm lint`            | Run code linting                  |
| `pnpm format`          | Check code formatting             |
| `pnpm prisma:generate` | Generate the Prisma client        |
| `pnpm prisma:migrate`  | Apply database migrations         |

## Learning Objectives

This repository serves as a technical reference for understanding:

- Full-stack application architecture.
- React and TypeScript development.
- REST API design using NestJS.
- Relational database integration.
- Authentication and session management.
- Object storage and document generation.
- Monorepo project organization.
- Containerized application deployment.
- Open-source software development practices.

## Security and Privacy

The upstream application includes authentication, optional two-factor authentication, and self-hosting capabilities.

For secure deployment:

- Protect environment variables and API keys.
- Use strong authentication secrets.
- Replace default database and storage credentials.
- Configure HTTPS before public deployment.
- Keep dependencies and container images updated.

## Repository Maintainer

**Shaik Fayaz**

Computer Science and Engineering (IDP)  
Jawaharlal Nehru Technological University Hyderabad (JNTUH)

- GitHub: [@shaikfayaz999](https://github.com/shaikfayaz999)

## Acknowledgements

Reactive Resume was originally created by **Amruth Pillai** and developed with contributions from the open-source community.

- Original Author: [Amruth Pillai](https://github.com/AmruthPillai)
- Original Project: [Reactive Resume](https://github.com/AmruthPillai/Reactive-Resume)

This repository is maintained for educational and technical reference purposes. Full credit belongs to the original author and contributors.

## License

This project retains the original [MIT License](LICENSE.md).

Copyright © 2023 Amruth Pillai.

---

If you find the original project useful, consider supporting its open-source community.

# IEEE Al-Azhar Student Branch Platform

The IEEE Al-Azhar platform brings together the student branch's public website, administration dashboard, API, and content management studio. This repository connects the three projects as Git submodules.

## Projects

| Project | Directory | Purpose | Technologies |
| --- | --- | --- | --- |
| [Website](frontend/README.md) | `frontend/` | Public website and admin dashboard | React, Vite, TypeScript, Tailwind CSS, TanStack Query |
| [API](backend/README.md) | `backend/` | Authentication, business logic, and data access | Node.js, Express, TypeScript, MongoDB, Redis, Better Auth |
| [Content Studio](sanity-studio/README.md) | `sanity-studio/` | Manage events, committees, and home page content | Sanity Studio, TypeScript |

The frontend communicates with the backend API. The API stores board members, feedback, forms, and submissions in MongoDB, and retrieves editorial content from Sanity. Cloudinary handles image uploads, while Upstash Redis supports caching and rate limiting.

### Features

- Public pages for the branch, board members, events, committees, and contact information.
- An admin dashboard for managing board members, feedback, and registration forms.
- Dynamic forms with submission tracking and CSV export.
- A content studio for managing events, committees, and home page images.
- Authentication, image uploads, caching, and interactive API documentation.

## Getting started

### Prerequisites

- Node.js 20 or later and npm. Use a Node version compatible with the dependencies in all three projects.
- Git, including submodule support.
- MongoDB, Upstash Redis, and Cloudinary accounts or instances for the API.
- Access to the Sanity project and dataset, and mail credentials if using email features.

### Clone the repository

```bash
git clone --recurse-submodules <platform-repository-url>
cd IEEE-AlAzhar-platform
```

If you already cloned without submodules, initialize them from the repository root:

```bash
git submodule update --init --recursive
```

Each submodule is a separate repository with its own dependencies and Git history. Run the commands below in separate terminals, starting from the platform root.

### 1. Set up the API

```bash
cd backend
npm install
```

Create `backend/.env` with your own credentials:

```env
PORT=3000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
MONGO_URI=mongodb://localhost:27017/ieee-board
# MONGO_DB_NAME=ieee-board
BETTER_AUTH_SECRET=replace-with-a-secret-at-least-32-characters-long
BETTER_AUTH_URL=http://localhost:3000
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
UPSTASH_REDIS_REST_URL=your_redis_rest_url
UPSTASH_REDIS_REST_TOKEN=your_redis_rest_token
SANITY_PROJECT_ID=lwizkpum
SANITY_DATASET=production
SANITY_WEBHOOK_SECRET=your_webhook_secret
# MAIL_USER=your_email
# MAIL_APP_PASSWORD=your_app_password
```

The commented variables are optional in the API configuration; mail credentials are needed for email functionality. See [`backend/src/config/env.ts`](backend/src/config/env.ts) for the complete configuration. Never commit credentials or `.env` files.

Start the API:

```bash
npm run dev
```

The API listens on port `3000` with the configuration above. Its interactive documentation is available at `http://localhost:3000/api/docs`.

### 2. Set up the website

```bash
cd frontend
npm install
```

Create `frontend/.env`:

```env
VITE_BACKEND_URL=http://localhost:3000
VITE_FRONTEND_URL=http://localhost:5173
VITE_CLOUDINARY_CLOUD_NAME=your_cloud_name
```

`VITE_BACKEND_URL` is the development proxy target; match its port to the API. `VITE_FRONTEND_URL` must match the browser origin for authentication. Start the website with:

```bash
npm run dev
```

Open the URL printed by Vite, normally `http://localhost:5173`.

### 3. Set up Sanity Studio

```bash
cd sanity-studio
npm install
npm run dev
```

Open `http://localhost:3333` and sign in with an account that has access to the Sanity project.

> **Production data warning:** The Studio is configured for project `lwizkpum` and the `production` dataset. There is no separate development dataset, so local edits affect live content. Do not create, change, or delete documents unless intended.

## Development commands

Run these commands from the relevant project directory:

| Project | Command | Description |
| --- | --- | --- |
| Frontend | `npm run dev` | Start the Vite development server. |
| Frontend | `npm run typecheck` | Check TypeScript types. |
| Frontend | `npm run build` / `npm run preview` | Build the website / preview the build. |
| Backend | `npm run dev` | Start the API with hot reload. |
| Backend | `npm run typecheck` | Check TypeScript types. |
| Backend | `npm run build` / `npm start` | Build the API / start the compiled application. |
| Sanity Studio | `npm run dev` | Start the local Studio. |
| Sanity Studio | `npm run build` / `npm run start` | Build / serve the Studio. |
| Sanity Studio | `npx tsc --noEmit` / `npx eslint .` | Check types / lint the Studio. |
| Sanity Studio | `npm run deploy` / `npm run deploy-graphql` | Deploy the Studio / deploy its GraphQL API. |

Sanity schema field names are consumed by other applications; changing or removing them can break integrations. Register new document types in `sanity-studio/schemaTypes/index.ts`.

## Working with submodules

Make and commit changes inside the relevant submodule repository. Then, in this platform repository, stage and commit the updated submodule pointer so others can check out the same revision. After pulling platform changes, run `git submodule update --init --recursive` to synchronize the submodules.

## Links

- [Live website](https://ieee-website-phi.vercel.app)
- [Live API documentation](https://ieee-alazhar-api.vercel.app/api/docs)
- [Frontend repository](https://github.com/IEEE-AlAzhar-SB/IEEE-Website)
- [Backend repository](https://github.com/IEEE-AlAzhar-SB/ieee-alazhar-api)
- [Sanity Studio repository](https://github.com/Marwan-Mamdouh/ieee-sanity-studio)

For project-specific architecture, configuration, and conventions, see each project's README linked above.

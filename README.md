# Next.js Shop

A small learning project that explores a product dashboard, account registration and login, and a Next.js integration with a Strapi backend.

## Project overview

The application uses the Next.js App Router. Authentication is implemented with Auth.js credentials and delegates credential verification to the Strapi Users & Permissions local-auth endpoint. The app also contains product-related API routes and a small example product catalogue.

This repository is an educational project, not a production-ready commerce platform. Review the authentication flow, token handling, data access, and deployment configuration before using it with real users or customer information.

## Technology

- Next.js 16 App Router
- React 19
- Auth.js / NextAuth credentials provider (v5 beta)
- Strapi 5 as the intended backend
- TypeScript and Tailwind CSS 4

## Requirements

- Node.js compatible with the installed Next.js version
- npm
- A reachable Strapi 5 instance for authentication and API-backed features

## Configuration

Create a local `.env.local` file and configure the Strapi base URL expected by the application:

```dotenv
STRAPI_URL=http://localhost:1337
```

Use the URL of your own Strapi instance. Do not commit `.env.local`, API tokens, passwords, or other secrets.

## Install and run

```bash
git clone https://github.com/Ava-91/nextjsshop.git
cd nextjsshop
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

If you are working from a checkout without a committed npm lockfile, use `npm install` instead of `npm ci`.

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |

## Main areas

- `/` — project landing page
- `/login` — login form
- `/register` — registration form
- `/dashboard` — dashboard area
- `/api/auth/[...nextauth]` — Auth.js route handlers
- `/api/auth/products` — product API route
- `/api/auth/register` — registration API route

The exact available behavior depends on a correctly configured Strapi instance and its content types and permissions.

## Development notes

The project currently uses the Auth.js v5 beta line. Treat upgrades to Auth.js, Next.js, Strapi, and React as coordinated compatibility changes: check peer dependencies, update the lockfile with the chosen package manager, and run a clean install plus a production build before merging.

Do not expose Strapi access tokens to client-side code or log credentials and session tokens. Keep privileged API calls on the server and validate authorization for every protected operation.

## License

No license file is currently present in this repository. Unless a license is added, do not assume that the source is available for reuse or redistribution.

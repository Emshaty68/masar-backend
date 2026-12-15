# Masar Backend

REST API for the Masar teacher recruitment platform, serving Admin, Teacher, and School users with role-based access, teacher intro-video upload, and range-request video streaming.

**Frontend:** [masar](https://github.com/Emshaty68/masar)

## My role

I built this API end to end: data model, authentication and authorization, recruitment workflows, and video handling.

## Stack

- Node.js with Express 5 and TypeScript
- PostgreSQL with Prisma ORM
- JWT access and refresh tokens, bcrypt password hashing, and cookie-based sessions
- Zod request validation
- Multer for video uploads, with HTTP range streaming for playback
- Helmet, CORS, and Morgan for security headers, cross-origin access, and request logging

## Key features

- Authentication with access/refresh token flow and role-based access control (Admin, Teacher, School)
- Teacher and school registration and profile management
- Admin user management, including listing users and changing roles
- Teacher intro-video upload with streaming playback
- School-facing teacher discovery and selection workflows
- Centralized error handling and a health-check endpoint

## Technical highlights

- Refresh-token rotation with hashed token storage and reuse detection, so a replayed token invalidates the session.
- Role checks enforced in middleware, keeping Admin/Teacher/School permissions out of individual route handlers.
- Video streaming with HTTP range requests so intro videos seek and play progressively instead of downloading in full.
- Zod schemas validating request bodies at the API boundary, with Prisma keeping database access type-safe.

## API overview

- `POST /api/auth/register` — register a teacher or school
- `POST /api/auth/login` — log in and receive tokens
- `POST /api/auth/refresh` — rotate the refresh token
- `POST /api/auth/logout` — end the session
- `GET /api/teachers` — list teachers (School/Admin)
- `POST /api/teachers/me/video` — upload an intro video (Teacher)
- `GET /api/videos/:id` — stream a video with range support
- `GET /api/health` — health check

## Local setup

```bash
git clone https://github.com/Emshaty68/masar-backend.git
cd masar-backend
npm install
```

Create a local `.env` file (placeholders only — never commit real values):

```bash
DATABASE_URL=postgresql://user:password@localhost:5432/masar
JWT_ACCESS_SECRET=your-access-secret
JWT_REFRESH_SECRET=your-refresh-secret
PORT=4000
```

Apply the database schema and start the development server:

```bash
npx prisma migrate dev
npm run dev
```

Other scripts from `package.json`:

```bash
npm run build  # compile TypeScript to dist/
npm run start  # run the compiled server
```

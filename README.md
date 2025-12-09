# ShopRamenShift

ShopRamenShift is a full-stack staff management system designed for small restaurants (starting from a real ramen shop use case).

The goal is to solve real-world workflow problems such as:
- Managing weekly staff rosters
- Tracking clock-in / clock-out times
- Handling shift change requests
- Providing an admin dashboard for managers
- (Later) Using simple AI logic to auto-generate schedules

---

## Tech Stack

**Frontend**
- React (Vite)
- TypeScript
- Tailwind CSS
- React Router

**Backend**
- Node.js
- Express.js
- JWT-based authentication
- (Optional) Zod for validation

**Database**
- PostgreSQL
- Prisma (ORM)

**Deployment**
- Frontend: Vercel
- Backend: Render or Railway
- Database: Hosted PostgreSQL (Render / Railway / Neon)

---

## Project Structure

- `client/` – frontend app (React)
- `server/` – backend API (Express)

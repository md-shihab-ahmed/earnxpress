# EarnXpress

A task marketplace project built with TypeScript, Next.js, NestJS, Prisma and PostgreSQL, with role-based access. It runs locally, and payments, escrow and identity checks are simulated.

## Status

This is a learning project, not a live marketplace. There are no real payments or payouts, and identity checks are mocked. Do not use it to earn or send real money.

## Stack

- Frontend: Next.js 14, TypeScript
- Backend: NestJS 10, TypeScript, Prisma
- Database: PostgreSQL
- Password hashing: Argon2id
- Sessions: JWT, with role-based access

## Running locally

You need Node.js 18 or newer and PostgreSQL.

Backend:

```bash
cd backend
npm install
cp .env.example .env
npx prisma migrate dev
npm run start:dev
```

Frontend:

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

Set your own local values in the `.env` files. Never commit real secrets.

## Author

Md. Shihab Ahmed — [LinkedIn](https://www.linkedin.com/in/md-shihab-ahmed-cyse/)

## License

MIT. See [LICENSE](LICENSE).

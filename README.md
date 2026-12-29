# Link United

A full-stack maritime / shipping company website with a cinematic, animated hero experience — built with React, TypeScript, Node.js, Express and PostgreSQL.

The frontend replaces a conventional landing page with a layered cargo-ship scene (Canvas star field, SVG ocean waves, horizon glow, animated ship with wake and navigation lights), while the backend provides a structured REST API with authentication, validation and file-upload support.

## Highlights

- **Cinematic hero scene** — Canvas star field, SVG world-map watermark, animated ocean surface, cargo ship with drift/rock animations, wake and nav lights
- **Maritime design system** — Cinzel + Outfit typography, gold-on-deep-sea palette, wave dividers and marquee sections
- **Responsive by design** — hero scales cleanly to mobile; verified with TypeScript checks (`tsc --noEmit`, zero errors)
- **Structured backend** — controllers, services, routes, middleware, validators and database layers kept separate
- **Security basics built in** — Helmet headers, CORS, JWT authentication, bcrypt password hashing, Zod request validation

## Tech Stack

**Frontend**
- React + TypeScript + Vite
- Canvas / SVG animation (no heavy 3D runtime for the hero)
- Google Fonts (Cinzel, Outfit, Cormorant Garamond)

**Backend**
- Node.js + Express 5
- PostgreSQL (`pg`)
- JWT (`jsonwebtoken`) + bcrypt
- Helmet, CORS, Morgan logging
- Zod validation, Multer uploads, Nodemailer

## Project Structure

```
Link-United/
├── frontend/   # React + TypeScript + Vite app
│   └── src/
│       └── components/scene/   # StarField, OceanSurface, CargoShip, HorizonGlow, …
├── backend/    # Express API
│   ├── config/        ├── controllers/   ├── database/
│   ├── middleware/    ├── routes/        ├── services/
│   ├── utils/         ├── validators/
│   ├── app.js
│   └── server.js
└── walkthrough.md     # Hero redesign notes
```

## Getting Started

### Backend

```bash
cd backend
npm install
cp .env.example .env   # set database + JWT values
npm run dev            # nodemon server.js
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## Author

**Renjith Reghu** — Senior Software Developer & Team Lead
[renjith.dev](https://renjith.dev) · [LinkedIn](https://www.linkedin.com/in/renjith-reghu) · [GitHub](https://github.com/sdrenjith)

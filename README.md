<div align="center">

# 🩺 SevaSetu
### Connecting people with essential healthcare services

A full-stack healthcare platform for doctor appointments, pharmacy workflows, health tracking and emergency-support interfaces.

[![React](https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&logo=react)](Frontend/)
[![Express](https://img.shields.io/badge/Express-5-222222?style=for-the-badge&logo=express)](backend/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb)](backend/)
[![MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[Features](#features) · [Technology](#technology) · [Setup](#getting-started) · [Developer](#about-the-developer)

</div>

## Overview

SevaSetu brings healthcare-related interactions together through a React frontend and Express REST API backed by MongoDB. It is a development project, not a verified clinical or emergency-response service.

## Healthcare video preview

<div align="center">

<a href="https://github.com/krushnakaale/SevaSetu/blob/main/Frontend/public/videos/health.mp4"><img src="Frontend/public/images/health.png" alt="Watch healthcare video" width="650"></a>

[▶ Watch healthcare video (MP4)](https://github.com/krushnakaale/SevaSetu/blob/main/Frontend/public/videos/health.mp4)

</div>

## Features

| Module | Scope |
| --- | --- |
| Authentication | Registration, login, JWT authentication and protected routes |
| Consultations | Doctor listings and appointment management |
| Pharmacy | Medicine and pharmacy interfaces, order data models |
| Health tracking | Vitals, charts and health-record models |
| Emergency | Emergency-support, contacts and location-sharing interfaces |
| User dashboard | Profile, appointments and orders |
| Administration | User, doctor, pharmacy and order management interfaces |

Some workflows may be incomplete or use demonstration data.

## Technology

| Layer | Stack |
| --- | --- |
| Frontend | React 19, Vite 7, Tailwind CSS, React Router |
| Visualization | Chart.js, Lucide React |
| API client | Axios |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| Utilities | Nodemailer, Multer, dotenv, CORS |

## Getting started

Install Node.js (22.12+ recommended), npm, and configure a MongoDB database.

```bash
git clone https://github.com/krushnakaale/SevaSetu.git
cd SevaSetu/backend
npm install
```

Configure your own `backend/.env`:

```dotenv
NODE_ENV=development
PORT=8080
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRE=7d
FRONTEND_URL=http://localhost:5173
EMAIL_USER=your_email_account
EMAIL_PASSWORD=your_email_app_password
```

Start the backend:

```bash
npm start
```

In a second terminal, from the repository root:

```bash
cd Frontend
npm install
```

Configure `Frontend/.env`:

```dotenv
VITE_API_URL=http://localhost:8080/api
```

```bash
npm run dev
```

Open the URL printed by Vite (normally http://localhost:5173). The backend health check is http://localhost:8080/health.

Frontend commands: `npm run build`, `npm run preview`, `npm run lint`. The backend test script is currently a placeholder.

## Project structure

```text
SevaSetu/
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   └── pages/
│   └── package.json
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── app.js
│   ├── server.js
│   └── package.json
├── directory.txt
├── LICENSE
└── README.md
```

## API overview

| Prefix | Purpose |
| --- | --- |
| /api/auth | Authentication |
| /api/user | User operations |
| /api/admin | Administration |
| /api/doctor | Doctor operations |
| /api/pharmacy | Pharmacy operations |
| /api/appointments | Appointments |
| /api/emergency | Emergency-related operations |
| /health | Server health check |

See [backend/routes](backend/routes) for endpoint definitions and access requirements.

## Security and deployment

- Never commit real database, JWT, SMTP or administrator credentials. Rotate any previously exposed secrets.
- Remove sensitive connection-string logging before deployment.
- Configure frontend API URLs and backend CORS origins for the deployment environment.
- Review authorization, privacy, data retention and integration reliability before processing real patient information.
- Demo interfaces are not a substitute for professional medical care or emergency services.

## Contributing

Fork the repository, create a feature branch and submit a pull request with a description and testing notes.

## About the Developer

<div align="center">

### Krushna Kale

**Computer Science & Engineering | Full-Stack Development | Python | Automation**

</div>

I'm **Krushna Kale**, a Computer Science and Engineering student with an interest in building practical, user-focused applications. My technical interests include full-stack web development, Python programming, automation, database systems, and application security.

SevaSetu reflects my interest in applying technology to real-world challenges by bringing healthcare-related services into a unified digital platform. Through this project, I explore frontend design, backend architecture, API integration, authentication, and database management.

### Connect with me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-krushnakaale-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/krushnakaale)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-krushnakaale-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/krushnakaale/)
[![Instagram](https://img.shields.io/badge/Instagram-krushnakaale-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/krushnakaale/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit_Website-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://krushnakaale.vercel.app/)

</div>

Open to learning, collaboration, and meaningful open-source contributions.

## License

Licensed under the [MIT License](LICENSE).

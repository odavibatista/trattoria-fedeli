# 🍝 Trattoria Fedeli

<div align="center">

<img src="https://i.imgur.com/tfNJn2F.png" alt="Trattoria Fedeli" />

### Restaurant Management and Ordering Platform

A full-stack web application designed for restaurant operations, enabling menu management, order processing, customer purchases, and administrative control through a dedicated dashboard.

</div>

---

## 📖 Overview

Trattoria Fedeli is a full-stack restaurant platform composed of:

- 🌐 **Front-end Application**
- ⚙️ **REST API**
- 🗄️ **PostgreSQL Database**
- 🔐 **Authentication System**
- 📊 **Administration Panel**

The platform was developed to simulate a real-world restaurant environment where customers can browse products and place orders while administrators manage inventory, categories, and business operations.

---

## 🏗️ Architecture

```text
┌──────────────┐
│   Front-end  │
│   Next.js    │
└──────┬───────┘
       │ REST API
       ▼
┌──────────────┐
│   Back-end   │
│ Express + TS │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ PostgreSQL   │
│  Database    │
└──────────────┘
```

---

# 🌐 Front-end

The front-end application provides the customer-facing experience of the platform.

### Main Features

- Product catalog browsing
- Category filtering
- Shopping cart
- Responsive interface
- Error handling pages
- Integration with REST API

### Design

Figma Prototype:

https://www.figma.com/file/vZJZKZspo13MtoJf2AmpEJ/Trattoria--Fedeli

---

# ⚙️ Back-end

The back-end is responsible for business rules, authentication, order processing, and database management.

### Main Features

- JWT Authentication
- Product management
- Category management
- Administrative operations
- Database migrations and seeding
- REST API endpoints

---

# 🔐 Administration Panel

Administrators can access a dedicated dashboard for restaurant management.

### Available Resources

- Product registration
- Product editing
- Category creation
- Category management
- User authentication
- General administration controls

---

# 🚀 Running Locally

## Clone Repository

```bash
git clone <repository-url>
```

---

## Install Dependencies

### Front-end

```bash
cd frontend
npm install
```

### Back-end

```bash
cd backend
npm install
```

---

## Environment Variables

Create a `.env` file based on `.env.example`.

Configure:

```env
DATABASE_URL=
JWT_SECRET=
PORT=
```

---

## Database Setup

Run migrations and seeders:

```bash
npm run create
```

---

## Start Development Server

### Back-end

```bash
npm run dev
```

### Front-end

```bash
npm run dev
```

---

# 🧪 API Testing

The project includes a Postman collection (`api.json`) containing all available routes.

Authentication is JWT-based.

1. Perform login
2. Copy generated token
3. Set token in collection variables
4. Test protected routes

---

# 🐳 Docker Support

The application can be executed through Docker and Docker Compose.

```bash
docker-compose build
docker-compose up
```

---

# 🛠️ Technologies

## Front-end

- Next.js 13
- React
- TypeScript
- Axios
- SASS
- Docker

## Back-end

- Node.js
- Express
- TypeScript
- PostgreSQL
- Sequelize
- JWT
- BCrypt
- AdminJS
- Docker

---

# 📚 Key Concepts Demonstrated

This project demonstrates experience with:

- Full-stack development
- REST API design
- Authentication and authorization
- Database modeling
- ORM usage (Sequelize)
- Administrative dashboards
- Containerization with Docker
- Responsive user interfaces
- Environment configuration management

---

# 👨‍💻 Authors

**Davi Batista**

- GitHub: https://github.com/odavibatista
- LinkedIn: https://www.linkedin.com/in/odavibatista/

**Bruno Almeida**

- GitHub: https://github.com/thenrybruno
- LinkedIn: https://www.linkedin.com/in/bruno-bcode/
---

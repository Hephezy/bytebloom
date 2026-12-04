# 📝 Full-Stack Blog Website (Monorepo)

# 🌱 ByteBloom

### An Open-Source Full-Stack Blogging Platform

ByteBloom is an open-source, full-stack blogging platform built with modern web technologies. It provides a foundation for creating, publishing, and managing content while exploring practical approaches to building modern, scalable web applications.

Built with Next.js, TypeScript, Express.js, GraphQL, Apollo Server, and Prisma, ByteBloom brings together a modern frontend and backend architecture in a single monorepo.

The project is currently maintained independently and is evolving toward a collaborative open-source platform where developers can learn, contribute, experiment, and build upon its foundation.

**Our vision:** Make ByteBloom a useful, extensible, and community-driven platform for developers and content creators.

🌐 **Live Demo:** https://bytebloom-theta.vercel.app

📖 **Documentation:** [README](./README.md)

🤝 **Contributing:** [Contribution Guidelines](./CONTRIBUTING.md)

🗺️ **Roadmap:** [Project Roadmap](./ROADMAP.md)

![Node.js](https://img.shields.io/badge/Node.js-18.x-green?logo=node.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?logo=typescript)
![Next.js](https://img.shields.io/badge/Next.js-13-black?logo=next.js)
![Express](https://img.shields.io/badge/Express.js-Backend-lightgrey?logo=express)
![GraphQL](https://img.shields.io/badge/GraphQL-API-e10098?logo=graphql)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.x-38b2ac?logo=tailwind-css)

A modern full-stack blog application built with a **monorepo architecture**.
The project demonstrates how to build a scalable blog system using **Next.js (TypeScript + TailwindCSS)** for the frontend and **Express.js (TypeScript + GraphQL)** for the backend.

---

## 📌 Features

- **GraphQL API** powered by Apollo Server (queries + mutations)
- **Express.js + TypeScript** backend with JWT authentication
- **Next.js + TypeScript** frontend for fast SSR/SSG rendering
- **TailwindCSS** with dark/light theme toggle
- **Monorepo structure** with `client/` and `server/`
- End-to-end blog features:
  - Create, read, update, and delete posts
  - User authentication (signup, login, JWT)
  - Commenting system
  - Responsive UI with theme switcher

---

## 🛠️ Tech Stack

### **Frontend (client/)**

- [Next.js](https://nextjs.org/) – React framework with SSR & API routes
- [TypeScript](https://www.typescriptlang.org/) – Type safety
- [Apollo Client](https://www.apollographql.com/docs/react/) – GraphQL client
- [TailwindCSS](https://tailwindcss.com/) – Utility-first styling
- Theme support (light/dark)

### **Backend (server/)**

- [Express.js](https://expressjs.com/) – Web framework
- [TypeScript](https://www.typescriptlang.org/) – Static typing
- [Apollo Server](https://www.apollographql.com/docs/apollo-server/) – GraphQL API
- [Prisma](https://www.prisma.io/) – Database ORM/ODM
- [JWT](https://jwt.io/) – Authentication

---

## 📂 Project Structure

```bash
├── client/ # Next.js frontend
│ ├── app/
│ ├── components/
│ └── ...
│
├── server/ # Express backend
│ ├── src/
│ │ ├── prisma
│ │ ├── resolvers/
│ │ ├── models/
│ │ └── index.ts
│ └── ...
│
├── docker-compose.yml
├── package.json
└── README.md
```

---

## 🔮 Why GraphQL?

Traditional REST APIs often lead to **over-fetching** or **under-fetching** data.
This project uses **GraphQL** to:

- Define a strict schema (`Post`, `User`, `Comment`) so frontend and backend share the same contract.
- Fetch **only what’s needed** using queries like `getPosts`, `getPostById`, `getUserProfile`.
- Mutate state predictably with operations like `createPost`, `addComment`, `registerUser`.
- Handle **nested data** easily (e.g., fetch a post _with its comments and author_ in one request).

With TypeScript + Apollo Client, the entire flow becomes **type-safe, predictable, and efficient**.

---

## 📜 Example GraphQL Operations

### Query all posts

```graphql
query {
  getPosts {
    id
    title
    content
    author {
      username
    }
  }
}
```

### Create a new post

```graphql
mutation {
  createPost(input: { title: "Hello GraphQL", content: "My first blog post" }) {
    id
    title
  }
}
```

---

## 🚀 Getting Started

### 1️⃣ Clone Repo

```bash
git clone https://github.com/Hephezy/bytebloom.git
cd bytebloom
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Run Both Frontend & Backend Together

Thanks to concurrently, you can spin up both services in one command:

```bash
npm run dev
```

Or run separately if needed:

```bash
# Backend
cd server && npm run dev

# Frontend
cd client && npm run dev

```

### 4️⃣ Open in Browser

```bash
Frontend: http://localhost:3000
Backend Playground: http://localhost:4000/graphql
```

## 🌍 Deployment

- **Frontend** → [Vercel](https://vercel.com/) or [Netlify](https://www.netlify.com/)
- **Backend** → [Render](https://render.com/), [Railway](https://railway.app/), or [Heroku](https://www.heroku.com/)
- **Database** → [PostgreSQL on Supabase](https://supabase.com/) or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)

## Contributing

Contributions are welcome! Whether you're fixing bugs,
improving documentation, or proposing new features,
your help is appreciated.

Please read our [Contributing Guide](./CONTRIBUTING.md)
before submitting a pull request.

## Roadmap

Check out our [Project Roadmap](./ROADMAP.md)
to see what's planned for ByteBloom and where the
project is heading.

## 📢 Author

Built with ❤️ by Oluwapelumi Martins
Follow me on LinkedIn → [LinkedIn](https://www.linkedin.com/in/pelumi-martins3) for progress updates.

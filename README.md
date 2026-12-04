

# ByteBloom 🌱

ByteBloom is a full-stack blogging platform built to provide a simple, modern, and responsive environment for creating, sharing, and engaging with written content.

The project demonstrates how modern web technologies can work together to build a scalable content platform, with GraphQL powering communication between the frontend and backend.

**Live Demo:** [https://bytebloom-theta.vercel.app](https://bytebloom-theta.vercel.app)

## ✨ Features

- **User Authentication:** Secure user registration and login using JSON Web Tokens (JWT).
- **Create and Manage Posts:** Create, read, update, and delete blog posts.
- **Comments:** Allow users to engage with posts through comments.
- **GraphQL API:** Efficient data querying and mutations using GraphQL and Apollo Server.
- **Responsive Design:** Interface designed to work across desktop and mobile devices.
- **Theme Support:** Light and dark theme experience.
- **User Profiles:** Retrieve and display user profile information.

## 🛠️ Tech Stack

### Frontend
- [Next.js](https://nextjs.org/)
- [React](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS](https://tailwindcss.com/)

### Backend
- [Node.js](https://nodejs.org/)
- [Express.js](https://expressjs.com/)
- [GraphQL](https://graphql.org/)
- [Apollo Server](https://www.apollographql.com/docs/apollo-server/)

### Database and ORM
- [PostgreSQL](https://www.postgresql.org/)
- [Prisma](https://www.prisma.io/) — Type-safe database ORM.

### Authentication
- JSON Web Tokens (JWT)

## 📁 Project Structure

```text
bytebloom/
├── client/              # Next.js frontend application
├── server/              # Express and GraphQL backend
├── docker-compose.yml   # Docker configuration
├── package.json         # Project scripts and dependencies
└── README.md
```

## 🚀 Why GraphQL?

ByteBloom uses GraphQL to provide a flexible and efficient way for the frontend to communicate with the backend.

Instead of requiring multiple REST endpoints, clients can request exactly the data they need through a single GraphQL API.

This approach helps make data fetching more predictable and provides a foundation for expanding the platform as new features are introduced.

## 📌 Example GraphQL Operations

The API supports operations such as:

### Queries
- `getPosts` — Retrieve available blog posts.
- `getPostById` — Retrieve a specific post.
- `getUserProfile` — Retrieve user profile information.

### Mutations
- `createPost` — Create a new blog post.
- `addComment` — Add a comment to a post.
- `registerUser` — Register a new user.

For the exact query fields, arguments, and response structures, refer to the GraphQL schema in the server application.

## ⚙️ Getting Started

Follow these steps to run ByteBloom locally.

### Prerequisites

Make sure you have the following installed:

- [Node.js 18.x or later](https://nodejs.org/)
- npm
- [PostgreSQL](https://www.postgresql.org/)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Hephezy/bytebloom.git
cd bytebloom
```

### 2. Install Dependencies

```bash
npm install
```

If the frontend and backend are managed separately, install their dependencies in their respective directories:

```bash
cd client
npm install

cd ../server
npm install
```

### 3. Configure Environment Variables

Create the appropriate environment file in the backend directory, using the variable names expected by the application.

At minimum, configure your PostgreSQL connection string:

```env
DATABASE_URL="postgresql://username:password@localhost:5432/bytebloom"
```

Replace the username, password, host, port, and database name with your actual PostgreSQL credentials.

Configure any additional environment variables required by the application, such as the JWT secret.

**Important:** Never commit real credentials, database passwords, or secret keys to the repository. Add environment files containing secrets to `.gitignore`.

### 4. Set Up the Database

Make sure your PostgreSQL server is running and the database exists.

Run the Prisma commands configured for the project to generate the Prisma Client and apply the database schema.

For example, if the project uses Prisma migrations:

```bash
npx prisma generate
npx prisma migrate dev
```

Run these commands from the directory containing the Prisma schema and the relevant Prisma dependencies.

### 5. Start the Application

Start the backend and frontend using the development scripts configured in their respective `package.json` files.

For example:

```bash
# Start the backend
cd server
npm run dev
```

In a separate terminal:

```bash
# Start the frontend
cd client
npm run dev
```

The application should be available at:

- **Frontend:** http://localhost:3000
- **GraphQL Playground/API:** http://localhost:4000/graphql

The actual ports may differ depending on your environment configuration.

## ☁️ Deployment

ByteBloom can be deployed using services that support its frontend, backend, and PostgreSQL database requirements.

Possible hosting options include:

- **Frontend:** [Vercel](https://vercel.com/)
- **Backend:** [Render](https://render.com/) or [Railway](https://railway.app/)
- **Database:** PostgreSQL hosted through [Supabase](https://supabase.com/) or [Railway](https://railway.app/)

Ensure that the production environment variables are configured correctly and that the backend can securely connect to the production PostgreSQL database.

## 🤝 Contributing

Contributions, suggestions, bug reports, and feature requests are welcome.

ByteBloom is currently maintained primarily by its creator, and the long-term goal is to grow it into a community-driven open-source project.

If you would like to contribute:

1. Read the [Contributing Guide](./CONTRIBUTING.md).
2. Check the [Project Roadmap](./ROADMAP.md) for planned improvements.
3. Fork the repository.
4. Create a feature branch.
5. Make your changes and test them.
6. Submit a pull request with a clear description of your contribution.

Please open an issue before starting significant changes so that proposed work can be discussed.

## 🗺️ Roadmap

ByteBloom is an evolving project. Planned improvements include:

- Improving application stability and security.
- Expanding automated testing and code quality checks.
- Improving developer documentation and onboarding.
- Enhancing the blogging and user experience.
- Encouraging external contributions and community collaboration.
- Exploring additional features and integrations.

See [ROADMAP.md](./ROADMAP.md) for more details.

## 👨‍💻 Author

**Hephezy**

- GitHub: [@Hephezy](https://github.com/Hephezy)
- Project Repository: [ByteBloom](https://github.com/Hephezy/bytebloom)

---

If you find ByteBloom interesting, consider giving the repository a ⭐ on GitHub. Contributions and feedback are always appreciated.


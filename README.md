# DevPilot 🚀
### AI-Powered Developer Assistant

DevPilot is a full-stack AI-powered developer assistant designed to provide an interactive chat experience using modern web technologies and large language models. It combines a responsive Next.js frontend with a Spring Boot backend and PostgreSQL-based vector storage to support AI integration and conversational workflows.

## ✨ Features

- **AI Chat Interface** — Interactive chat experience with streaming response support.
- **Modern Frontend** — Built using Next.js, React, TypeScript, and Tailwind CSS.
- **Backend API** — Spring Boot application structured for handling application logic and API requests.
- **AI Integration** — Uses Spring AI with OpenAI model integration.
- **Vector Database** — PostgreSQL with pgvector support for vector storage.
- **Database Persistence** — PostgreSQL integration through Spring Data JPA.
- **Authentication & Security** — Spring Security and OAuth2 client dependencies.
- **Containerized Database** — Docker Compose setup for running PostgreSQL locally.

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | Tailwind CSS, shadcn |
| Backend | Java 21, Spring Boot |
| AI Integration | Spring AI, OpenAI |
| Database | PostgreSQL, pgvector |
| ORM | Spring Data JPA, Hibernate |
| Security | Spring Security, OAuth2 Client |
| Infrastructure | Docker, Docker Compose |
| Build Tools | npm, Maven |

## 🏗️ Architecture

```text
┌──────────────────────────┐
│       User / Browser     │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│     Next.js Frontend     │
│   React + TypeScript     │
└────────────┬─────────────┘
             │ HTTP / API
             ▼
┌──────────────────────────┐
│    Spring Boot Backend   │
│                          │
│ Controllers & Services   │
│ Security & Business Logic│
└───────┬──────────┬───────┘
        │          │
        ▼          ▼
┌─────────────┐  ┌─────────────────┐
│ PostgreSQL  │  │   OpenAI via    │
│ + pgvector  │  │   Spring AI     │
└─────────────┘  └─────────────────┘
```

*Illustrative architecture based on the project's dependencies; verify the actual request flow against the implementation.*

## 📂 Project Structure

```text
DevPilot/
├── backend/                 # Spring Boot backend
│   ├── src/
│   │   └── main/
│   │       ├── java/        # Java source code
│   │       └── resources/   # Application configuration
│   ├── pom.xml              # Maven dependencies
│   ├── mvnw
│   └── mvnw.cmd
├── client/                  # Next.js frontend
│   ├── app/                 # Application routes and pages
│   ├── components/          # Reusable UI components
│   ├── hooks/               # React hooks
│   ├── lib/                 # Utilities and libraries
│   └── package.json
├── docker/
│   └── postgres/            # PostgreSQL initialization
├── docker-compose.yml
└── .gitignore
```

## ⚙️ Prerequisites

Install the following before running the application:

- [Node.js](https://nodejs.org/) and npm
- [Java JDK 21](https://adoptium.net/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- An OpenAI API key
- Git

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Sai-stack-bot/DevPilot_.git
cd DevPilot_
```

### 2. Start PostgreSQL

Start Docker Desktop, then run this from the project root:

```bash
docker compose up -d postgres
```

The supplied Docker Compose configuration uses PostgreSQL with pgvector and exposes the database on port `5433` on your machine.

### 3. Configure the backend

Review the backend configuration in:

```text
backend/src/main/resources/application.properties
```

Configure the required database connection, OpenAI API key, OAuth credentials if required, and any other environment-specific properties.

**Security:** Keep API keys, client secrets, and database credentials outside version control. Use environment variables or a local, ignored configuration file.

### 4. Start the backend

Open a terminal in the project root:

```bash
cd backend
```

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

On macOS or Linux:

```bash
./mvnw spring-boot:run
```

Use the application's configured server port and ensure that the database is running before starting the backend.

### 5. Start the frontend

Open another terminal:

```bash
cd client
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

> **Note:** Successful startup depends on the application's configuration, available credentials, and the ports specified in the project. Check the backend and frontend configuration if either service fails to start.

## 🔐 Environment Configuration

Do not commit real API keys, OAuth secrets, database passwords, or other credentials.

Configure the variables expected by the application, for example:

```env
OPENAI_API_KEY=your_openai_api_key
```

This is an illustrative placeholder, not a verified variable name from the source code. Confirm the exact names used in the backend configuration before running the application.

## 🔮 Potential Enhancements

- Add automated backend and frontend tests.
- Improve error handling and retry behavior for AI requests.
- Add deployment workflows and continuous integration.
- Improve observability with structured logging and health checks.
- Document API endpoints and environment variables.
- Add screenshots and a live demo once available.

## 📚 Learning Outcomes

This project provides an opportunity to explore:

- Full-stack application development
- REST API integration
- AI application development using Spring AI
- Streaming chat interfaces
- Relational and vector database integration
- Authentication and application security
- Docker-based local development

## 📄 License & Attribution

Check the original project's license and attribution requirements before redistributing or modifying this codebase. Preserve any required third-party notices and document your own contributions clearly.

---

**DevPilot** — Exploring the intersection of AI and full-stack development.

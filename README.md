# RPG Learning System

A learning platform that presents courses as a role-playing game: topics form a quest map, each quest is a quiz, and
progress is rewarded with experience, currency and equipment. Built as a bachelor's diploma project.

The interface and the course content are in Ukrainian.

## What a player can do

- Sign in with a Google account.
- Open a course and see its quest map. A quest opens when all quests it depends on are completed.
- Play a quest as a quiz with three hearts. Boss quests can also have a time limit.
- Earn experience, gold and levels. Rewards are multiplied by flawless-run streaks, campfire level, active boosts and
  remaining energy. Energy is reset every day.
- Earn crystals for wrong answers and spend them on consumable items.
- Buy avatars, armour and weapons in the shop and equip them.
- Compare results on a global leaderboard (by experience or gold) and on course leaderboards, or hide from them.
- Switch between a light and a dark theme.

The server checks each answer, and correct answers are not sent together with the questions.

## Course content

The computer networks course has real content: 29 quests (6 of them bosses) with 209 multiple-choice questions.
Three other courses contain generated placeholder quests that only demonstrate the map.

## Technologies

| Part | Used |
|---|---|
| Backend | Java 21, Spring Boot 3.2, Spring Security (OAuth2 login with a session), Spring Data JPA, Flyway, springdoc-openapi |
| Database | PostgreSQL 15 |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Zustand, React Flow, Axios |
| Local setup | Docker Compose for the database, Maven wrapper |

## Run it locally

### You need

- JDK 21 or newer
- Node.js 20.19+ or 22.12+
- Docker
- Your own Google OAuth client (below)
- Free ports 5433, 8080 and 5173

### 1. Create a Google OAuth client

In the [Google Cloud Console](https://console.cloud.google.com/apis/credentials) create an **OAuth client ID** of type
**Web application** with this authorized redirect URI:

```
http://localhost:8080/login/oauth2/code/google
```

If the consent screen is in testing mode, add your account as a test user. Keep the client secret out of the
repository.

### 2. Start the database

From the project root:

```
docker compose up -d
```

### 3. Start the backend

Windows (PowerShell):

```powershell
cd rpg-learning-backend
$env:GOOGLE_CLIENT_ID = "your-client-id"
$env:GOOGLE_CLIENT_SECRET = "your-client-secret"
.\mvnw.cmd spring-boot:run
```

macOS or Linux:

```bash
cd rpg-learning-backend
export GOOGLE_CLIENT_ID="your-client-id"
export GOOGLE_CLIENT_SECRET="your-client-secret"
./mvnw spring-boot:run
```

Flyway creates the schema, and the first start adds the courses, the shop items and demo players for the leaderboard.
The API is described at <http://localhost:8080/swagger-ui.html>.

### 4. Start the frontend

In a second terminal, from the project root:

```
cd Frontend/client
npm ci
npm run dev
```

Open <http://localhost:5173>.

## Project layout

```
rpg-learning-backend/   Spring Boot application
  src/main/java/        controllers, services, repositories, entities, DTOs
  src/main/resources/   configuration, Flyway migrations, course data
Frontend/client/        React application
docker-compose.yml      local PostgreSQL
```

## Known limitations

- The browser reports whether a quest was won, and the server trusts that report.
- There are no automated tests.
- There are no teacher or administrator features; courses come from seed data.

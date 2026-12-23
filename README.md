<picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg"><img src=".github/assets/banner-light.svg" width="100%" alt="Apptivity: find something to do nearby, and people to do it with"></picture>

Apptivity is an app for finding events around you and meeting people who like the same things. If you cannot decide, roll the dice: it picks an event for you from your interests and the places where you spend time. This was our senior project.

<p><a href="#run-it"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/run-dark.svg"><img src=".github/assets/run-light.svg" height="44" alt="Run it"></picture></a><a href="#structure"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/structure-dark.svg"><img src=".github/assets/structure-light.svg" height="44" alt="Structure"></picture></a><a href="docs/team-notes.md"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/notes-dark.svg"><img src=".github/assets/notes-light.svg" height="44" alt="Team notes"></picture></a></p>

## What it does

- **Events.** Look for them in a list, on a map or in a calendar. Create your own, or apply to join one.
- **The dice.** It looks for an event that matches your interests near the places you visit most. If there is none, it widens the search, up to popular events coming soon.
- **Chat.** Each event has its own live chat.
- **Reputation.** People review each other after an event. A vote from someone with a good reputation counts for more.
- **Web panels.** Organizations manage their events and applications. Admins approve events and handle reports.

The mobile app is in Turkish, and the website is in Turkish and English.

## Structure

| Folder | What is in it |
|---|---|
| `apps/mobile` | The app for individuals: Expo, React Native |
| `apps/web` | The website, with the organization and admin panels: React, Vite, Ant Design |
| `services/backend` | The API for both: ASP.NET Core (.NET 10), PostgreSQL, Redis, SignalR. More in [its README](services/backend/README.md) |
| `.github/workflows` | Checks for each part, and the Docker images |

## Run it

With Docker, this starts the database, the API and the website:

```sh
cp .env.example .env    # then set your own passwords and keys in it
docker compose up --build
```

The website opens at `http://localhost:3000`, and the API at `http://localhost:8080`. The Groq key is only for choosing tags with a language model. Without it, the dice uses your own interests.

For the mobile app:

```sh
cd apps/mobile
cp .env.example .env    # then set EXPO_PUBLIC_API_URL to http://<your computer's local IP>:8080
npm ci
npm start
```

## Develop

**Backend**, with only the database and Redis in Docker:

```sh
docker compose up -d postgres redis
dotnet run --project services/backend/src/Apptivity.Api/Apptivity.Api.csproj
dotnet test services/backend/Apptivity.Backend.sln
```

This way the API runs at `http://localhost:5277`, with Swagger at `/swagger`. If Windows says that a file is in use when you build, an old copy of the API is still running. Stop it in PowerShell:

```powershell
Get-Process Apptivity.Api -ErrorAction SilentlyContinue | Stop-Process -Force
```

**Web.** It expects the API on port 8080. For another port, set `VITE_API_PROXY_TARGET`.

```sh
cd apps/web
npm ci
npm run dev
npm run lint
npm run build
```

**Mobile checks**

```sh
cd apps/mobile
npm run lint
npx tsc --noEmit
```

## Team

[Alperen Taşdemir](https://github.com/Alperen-Tasdemir), [Muhammed Emin Doğan](https://github.com/Muhammededgn) and [OmerTahaOzel](https://github.com/OmerTahaOzel)

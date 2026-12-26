<p align="center"><img src=".github/assets/logo.svg" width="96" alt="FitMind logo"></p>
<h1 align="center">FitMind</h1>
<p align="center">A fitness coach that remembers your bad knee.</p>

Tell most chatbots about an old injury and you will be telling them again next week. FitMind keeps notes. When you mention a sore shoulder, a goal or a food you can't stand, it saves the fact and uses it the next time you ask for a plan. You can read everything it has saved about you and delete any of it.

It runs entirely on Cloudflare Workers and was built for the Cloudflare AI Agent Challenge.

## <img src=".github/assets/people.svg" width="22" align="center" alt=""> Two agents, one conversation

**The coach** is who you talk to. It streams its replies word by word, keeps up to 30 facts about you, works out calories and BMI, and looks things up in a small library of fitness articles before it answers.

**The planner** is a specialist that the coach calls when you want a workout. It searches an exercise database, checks the weather if you train outside, and hands back a finished plan.

When something sounds risky, such as an extreme diet or a warning sign in what you describe, the coach can flag it for a person. Those cases wait in an admin page where a trainer approves, rejects or rewrites the advice.

## <img src=".github/assets/how.svg" width="22" align="center" alt=""> How it fits together

```mermaid
flowchart LR
    U[React app] <-->|WebSocket| C[Coach agent]
    C --> P[Planner agent]
    C --> G[Gemini 2.5 Flash]
    P --> G
    G -. if it fails .-> L[Llama 3.3 on Workers AI]
    C --> V[(Vectorize: articles)]
    C --> D[(D1: history and reviews)]
    P --> X[Exercise and weather APIs]
```

Each agent is a Durable Object: a small server with its own memory. Every user gets their own coach, which is why it can remember them.

A few details that took some care:

- **When Gemini is busy, Llama steps in.** A server error is retried first. A rate limit isn't, and it also sends the next 90 seconds of messages straight to the backup.
- **Replies start quickly.** Gemini's thinking mode is off for chat, so you aren't left looking at an empty bubble.
- **Fast typing doesn't break it.** Messages are answered one at a time, in order, so two replies can't overwrite each other's memory.
- **Keys stay on the server.** The browser never sees the Gemini, weather or exercise keys.

## <img src=".github/assets/start.svg" width="22" align="center" alt=""> Run it

You need Node 18 or newer, a free Cloudflare account and a free Gemini key.

```bash
git clone https://github.com/maazxo1/FitMind-Agent.git
cd FitMind-Agent
npm install
npm install --prefix client
cp .dev.vars.example .dev.vars    # add your keys

npm run dev                       # the Worker, on :8787
npm run dev:client                # the app, on :5173 (second terminal)
```

You also need to create a database and a search index in your Cloudflare account once. [SETUP.md](SETUP.md) goes through that, the keys and the deploy, one step at a time.

| Key | Needed? | Used for |
|---|---|---|
| `GEMINI_API_KEY` | yes | The main model |
| `ADMIN_SECRET` | yes | Signing in to the review page |
| `OPENWEATHER_API_KEY` | for outdoor plans | Weather |
| `RAPIDAPI_KEY` | for exercise search | ExerciseDB |
| `CF_ACCOUNT_ID`, `AI_GATEWAY_NAME` | no | Logging model calls through AI Gateway |

## <img src=".github/assets/api.svg" width="22" align="center" alt=""> The API

| Route | What it does |
|---|---|
| `WS /agents/fitness-coach-agent/:userId` | The conversation itself |
| `GET /users?email=`, `POST /users`, `GET /users/:id` | Find, create and read a profile |
| `POST /sessions`, `GET /users/:id/sessions` | Chat sessions |
| `GET /weather?city=` | Weather, without exposing the key |
| `POST /admin/seed`, `POST /admin/ingest` | Fill the article library |
| `GET /admin/reviews`, `POST /admin/reviews/:id` | Flagged advice waiting for a person |

The admin routes need the `ADMIN_SECRET` as a bearer token.

## <img src=".github/assets/data.svg" width="22" align="center" alt=""> What is stored

D1 holds profiles, sessions, the full message history, flagged advice, the articles and an activity log. The coach itself keeps your saved facts and the last 20 turns close by, so it doesn't have to load the whole history to answer.

## <img src=".github/assets/limits.svg" width="22" align="center" alt=""> Before you put it online

- **There is no sign-in for users.** Profiles are looked up by email, which is fine for a demo and not for the public. Add authentication first.
- It is a coach, not a doctor. The review page helps, but it only sees what the model decides to flag.

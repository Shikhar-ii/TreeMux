TreeMux

TreeMux turns one project idea into several independent AI-built prototypes. It runs each worker in an isolated cloud sandbox, deploys the results, and brings live progress and evaluations into one dashboard.

**Idea -> parallel AI workers -> GitHub branches -> live deployments -> evaluation and rankings**

## Project Parts

| Folder | What it does |
| --- | --- |
| `api/` | Accepts tasks, starts workers, manages progress events, and connects the services. |
| `worker/` | Runs Claude Code in isolated Modal sandboxes and reports implementation progress. |
| `eval/` | Plans and runs AI evaluations, including browser checks of deployed projects. |
| `web/` | Displays the build pipeline, live activity, and evaluation results. |

## How It Works

1. Submit a project description and choose worker profiles.
2. The API creates a separate GitHub branch and deployment for each worker.
3. Modal starts isolated workers. Each one builds a different version and sends progress updates to the API.
4. The web app shows the builds as they happen.
5. When builds finish, the evaluation service scores the results and returns rankings to the dashboard.

## Run Locally

You need Bun. To run the complete cloud workflow, you also need a Modal account and credentials for the providers you use, such as GitHub, Vercel, and Anthropic. Browser-based evaluation also needs Browserbase credentials.

Create local environment files from the checked-in templates:

```sh
cp api/.env.example api/.env
cp web/.env.example web/.env.local
```

Fill in the values needed for your setup. Run the API on port `3001` so it does not conflict with the web app's default port `3000`. Set `CALLBACK_BASE_URL` to an address reachable by Modal (a tunnel is needed for local development), and set `NEXT_PUBLIC_API_URL=http://localhost:3001` in `web/.env.local`.

Start each service in its own terminal:

```sh
cd api
bun install
PORT=3001 bun run start
```

```sh
cd web
bun install
bun run dev
```

The evaluation server is optional during frontend/API development:

```sh
cd eval
bun install
bun run server
```

Deploy the implementation worker when you are ready to run cloud builds:

```sh
cd worker
modal deploy implementation_worker.py
```

Open `http://localhost:3000` for the app. The `/live` page shows the live-build view.

## Configuration and Security

- Start with `api/.env.example` and `web/.env.example` for the environment variable names.
- Keep real API keys, tokens, and local `.env` files private. Do not commit them.
- A local API address is not reachable from Modal; use a public development tunnel for `CALLBACK_BASE_URL` when running workers locally.

TreeMux brings ideation, implementation, deployment, and evaluation into one repeatable workflow.


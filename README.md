# class-starter

[Read this in Chinese → README.zh.md](README.zh.md)

Run the project, check the congratulations page, then tell your coding agent what you want to build.

## Run the project

Open a terminal in this project folder and run:

```bash
npm run dev
```

Keep the terminal open while using the app. Open **http://localhost:3000**, or the URL shown in your terminal if it is different.

To stop, press `Ctrl + C`. To restart, run `npm run dev` again in the same project folder.

## Success: start building

The congratulations page means the starter is running.

![What it looks like when it runs](docs/success.png)

Tell your coding agent what you want to build. Before writing code, it reads `AGENTS.md` and asks you its 4 questions about your project, one at a time, skipping any you already answered. It writes your answers into `AGENTS.md`.

## Tech stack

Follow the existing project patterns and stack notes in `AGENTS.md`: **Next.js 16 (App Router) + TypeScript**, **Tailwind + shadcn/ui**, **layouts for phone and computer**, and **recharts** for charts.

## Deploy

Follow `AGENTS.md` and use the **Vercel CLI only**, for example `vercel deploy --prod`.

Vercel's free Hobby plan is only for demos and personal, non-commercial projects: Vercel may disable it at any time, and may use Hobby content for AI Model Training. Use Hobby for the classroom demo, and upgrade to Pro if you are building a real business.

## Troubleshooting

| Problem | Fix |
|---|---|
| Page won't open | Check the terminal's URL and that `npm run dev` is still running. |
| Want to stop or restart | Press `Ctrl + C`; restart with `npm run dev` in this same project folder. |
| An error appears or you're still stuck | Show the error to your coding agent or the person helping you. |

## Continue this project

Use the same project folder and chat for later lessons or changes. Read the existing `AGENTS.md` for the project's notes and ground rules.

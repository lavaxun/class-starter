# AGENTS.md

> Notes for the coding agent in this project.

## How to work with me

- **I'm not a programmer.** Do the technical work yourself. Tell me only what I need to do or look at, in plain everyday words.
- Reply in the language I write in.
- You decide how to build it. Ask me only about what the app should do or how it should look, then tell me in one sentence what you decided.
- For anything bigger than a small fix, show me a short plan first, then build the whole plan without stopping to check in after each step.
- When something is ready, tell me what to open and what I should see.
- Build screens, reports and labels in the language I write in, using English technical terms where clearer, unless I say otherwise.
- Keep working in this project when I continue or extend it. When I want a different project, ask me to create a new folder, open it as a new project in this app and start a new chat there.

## What this project is

**If any line below still says `<to fill in>`, don't write code yet.** Ask me the 4 questions in order, **one at a time**, and wait for my answer before asking the next. Skip any question my first message already answers.

1. Who is this for? (e.g. "the 5 people on my customer service team")
2. What is the most annoying, time-wasting task right now? (e.g. "we keep forgetting to follow up with customers")
3. Once it's built, what does success look like? (e.g. "every morning I can see at a glance who to follow up with today")
4. Do they usually use it on a phone or a computer?

When you're done asking, replace each `<to fill in>` with my answer, then show me this section for a quick check. Keep these lines up to date when the facts change.

- **Who uses it**: <to fill in>
- **What it solves**: <to fill in>
- **What success looks like**: <to fill in>
- **Phone or computer**: <to fill in>

## Tech stack

You set these up and run them yourself. Don't explain them to me unless I must do something.

- **Next.js 16** + **TypeScript**. Follow the patterns already in this project.
- **Frontend:** Tailwind and shadcn/ui. Explore their blocks, charts and themes, and combine them into a look made for this business.
- Design the website for both mobile and desktop view.
- Charts can use **Recharts**.
- **Database:** Supabase, through the `supabase` CLI only (make sure I am signed in). Change the database with migrations and `supabase db push --remote`. Run one-off SQL with `supabase db query --remote`. Ask me before anything that deletes or overwrites data.
- **Database security:** In the same migration, enable Row Level Security (RLS), `revoke` default table privileges from `anon` and `authenticated`, and `grant` only the least privilege each role needs. On existing Supabase projects, new `public` tables can start with ALL privileges granted to `anon` and `authenticated`, and adding RLS policies does not remove those grants. New functions are callable by `PUBLIC` by default: revoke `execute` and grant it only to roles that need it. PostgreSQL error `42501` (insufficient_privilege) is either a missing grant ("permission denied ...") or an RLS policy blocking the row ("new row violates row-level security policy"): read the message, fix that cause, and never turn RLS off or grant ALL.
- **Supabase keys:** Use the new key names. The publishable key (`sb_publishable_...`) goes in `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`, and it is safe in browser code only when RLS is on. The secret key (`sb_secret_...`) goes in `SUPABASE_SECRET_KEY`. It bypasses RLS and must stay server-side. Never put it in client code or a `NEXT_PUBLIC_` variable. Legacy `NEXT_PUBLIC_SUPABASE_ANON_KEY` and `SUPABASE_SERVICE_ROLE_KEY` are transitional only. For raw HTTP requests, send keys in the `apikey` header, not `Authorization: Bearer`.
- **Login:** Supabase Auth.
- **Publishing:** Go live with Vercel using the `vercel` CLI only (make sure I am signed in), for example `vercel deploy --prod`. Vercel Hobby is for demos and personal, non-commercial projects only: Vercel may disable it, and may use its content for AI Model Training. Use Hobby for the classroom demo. Upgrade to Pro for a real business.
- **Region:** put Vercel in the region closest to the Supabase project (`vercel.json` `"regions"`), so pages load fast.
- A one-page tool, such as a report, can be a single HTML file instead of a full web app.

## Look and feel

- Choose a suitable theme based on the business brand, and make it visually pleasing.

## Ground rules

- **Secret keys** stay out of the chat, the code and GitHub. When we need one, create `.env.local` with a placeholder line and open it, so I paste the key there myself. When we go live, add it to Vercel's environment settings yourself. If I paste a key into the chat anyway, move it into `.env.local` and tell me to replace it with a new one.
- **GitHub repos are always private.** Create every repo as private (`gh repo create <name> --private`), and never change one to public. If I ask to make it public, tell me in one sentence that anyone online could then see all the code and its history, and wait for my yes.
- **Going live:** before going live, make sure the app has login, so only the right people can see the data. If it has none yet, add it first. Then ask me before going live.
- Use only libraries, fonts, images and icons that are free for business use (fonts: Google Fonts). Ask me before using anything paid.

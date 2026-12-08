# EventRSVP

A small event RSVP app: create events, share them, and let guests respond yes or no. Capacity is enforced automatically — once an event is full, new "yes" responses are blocked and the event shows "Event full".

## Features

- Create, view, edit, and delete events (title, description, date/time, location, capacity).
- Guests RSVP yes or no with their name and email. Submitting again with the same email updates their answer.
- Live count of yes RSVPs vs. capacity on every event, with a progress bar.
- Capacity is enforced in the database itself, so it holds even if many people respond at the same moment.
- Friendly validation and error messages throughout.

## Running locally

1. Install dependencies:
   ```
   npm install
   ```
2. Make sure the environment variables `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are present in the `.env` file (they are pre-configured in this project).
3. Start the dev server:
   ```
   npm run dev
   ```
4. Open the printed URL (usually http://localhost:5173) in your browser.

## Other useful commands

- `npm run build` — production build into `dist/`
- `npm run preview` — serve the production build locally
- `npm run typecheck` — run the TypeScript check

## Tech stack

- React 18 + TypeScript + Vite
- Tailwind CSS for styling, lucide-react for icons
- Supabase (Postgres) for storage, with row level security enabled
- react-router-dom for page navigation
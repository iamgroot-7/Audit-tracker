# Audit Tracker

A simple dark-mode tracker for Bala, Gowtham and Sanjeevan. It shows a combined total at the top, individual counts, a +1 quick counter, and a dropdown patient list. Patient entries use a name and exactly three numeric OP digits.

## Run locally
Open `index.html` in a browser. Data is stored in that browser's local storage.

## Publish on GitHub Pages
1. Create a new GitHub repository (e.g. `audit-tracker`).
2. Upload `index.html` and this README to the repository root.
3. Open the repository's **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, and Save.
6. Wait for Pages to deploy. The published URL will be shown in Settings → Pages.

## Shared sync (optional)
The app is local-first. To synchronize between devices, create a Supabase project and a table.

1. Create a free Supabase project.
2. In the SQL Editor, run:

```sql
create table if not exists public.tracker_state (
  id integer primary key,
  data jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.tracker_state enable row level security;

create policy "tracker read" on public.tracker_state
  for select to anon using (true);

create policy "tracker insert" on public.tracker_state
  for insert to anon with check (true);

create policy "tracker update" on public.tracker_state
  for update to anon using (true) with check (true);
```

3. In Supabase **Project Settings → API**, copy the Project URL and the `anon`/public key (never the service-role key).
4. Open your deployed app, press **Sync / Settings**, paste the Project URL and anon/public key, then choose **Save & connect**.
5. Repeat on other devices with the same credentials. The app polls the shared record about every 8 seconds.

**Privacy note:** This simple shared-sync setup allows anyone with the app URL and anon key to read/write the tracker if the public policies above are enabled. It is intended for a small trusted team and contains only the limited patient identifiers you chose. Do not add more identifiable patient information. For stronger privacy, use authenticated access and restrictive policies before storing clinical data.

## Notes
- `+1` creates a counted entry with details pending. Use the form to add a named patient with OP digits.
- Named patient form entries require a name and exactly three OP digits.
- Deleting an entry decreases the person's count and combined total.
- Counts are calculated from the entries, so the combined total updates automatically.

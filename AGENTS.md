# AmaraVisa platform: project rules

## Testing flow (required before calling work done)

Always test locally, against the **local database** with the **project running locally**. Never test against staging or production.

1. **Local stack:** local MongoDB (`127.0.0.1:27017`); backend `visaconsultantcrm-backend` on `http://localhost:8000` (`.venv/bin/python -m uvicorn server:app --port 8000`); CRM `visaconsultantcrm-frontend/crm` on `http://localhost:3001` (`npm start`).
2. **Backend tests:** run the affected `pytest` files against the local DB (`.venv/bin/python -m pytest tests/<file>.py -n 0 -q`), and add tests for new behaviour.
3. **Frontend build:** `npm run build` in `visaconsultantcrm-frontend/crm` must compile.
4. **Browser check (browser MCP):** with the local stack running, click through every changed screen and flow in the browser, including the warning and error paths. Check the role-specific behaviour (admin vs. non-admin) and look at the console for errors. Restart the backend after backend changes, because it does not auto-reload.
5. Fix anything found and re-check. Report what was verified in the browser and what was not.

## Daily client changes log (required)

After any work that changes behaviour in AmaraVisa (backend `visaconsultantcrm-backend`, CRM / customer frontend `visaconsultantcrm-frontend`), update the day's changes log. The client receives it.

- **Location and name:** `platform-docs/releases/YYYY-MM-DD.md`. Use the date only, with no topic in the file name. Keep **one file per day**: if it already exists, add to it.
- **Audience:** the client, not developers. Include only functional changes they can see or use.
- **Format:** start with `# Changes: D Mon YYYY`, then a line `**Total: N changes** (Added a · Improved b · Fixed c)`. Then sections `## Added`, `## Improved`, `## Fixed`, leaving out any empty section.
- **Each change:** one bullet, `**Screen – Feature:** what the user can now do`. Use one or two short sentences in plain language.
- **Never include:** API paths, endpoints, field / DB / collection names, code, file names, status codes, or frontend/backend splits. Leave out "Why" or "Surfaces" sections and long explanations.
- Log every change of the day, including follow-up fixes, and recompute the totals.
- Add the file to the Releases row in `README.md`.
- Technical details (endpoints, payloads) belong in the API catalogs (`05-api-catalog-crm.md` etc., regenerated with `scripts/generate_catalogs.py`), not in the changes log.

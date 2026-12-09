# Production deployment

This app is configured for Streamlit Community Cloud with Supabase PostgreSQL and Google OIDC sign-in.

## 1. Create the cloud resources

- Create a Supabase project and copy its PostgreSQL **Session pooler** connection URI. Use the SSL-enabled URI.
- Create a Google OAuth web client. Add the deployed app callback URL (`https://YOUR-APP-NAME.streamlit.app/oauth2callback`) as an authorized redirect URI.
- Keep the GitHub repository private and grant Streamlit Community Cloud access to it.

## 2. Configure Streamlit Community Cloud secrets

Create the app from this repository's `main` branch and `app.py`, then paste the configuration from `.streamlit/secrets.toml.example` into the app's **Secrets** settings. Replace every placeholder:

- Set `APP_ENV` to `production` and set `SUPABASE_DB_URL` to the Supabase session-pooler URI.
- Set the Google OAuth client ID and secret, the exact deployed redirect URI, and a long random `cookie_secret`.
- Replace the example entries in `[allowed_users]` with approved staff email addresses and their role (`Admin` or `HR Manager`).

Do not commit `secrets.toml`, share its contents in chat, or use the example email addresses. The repository ignores `.streamlit/secrets.toml`.

The app creates the required PostgreSQL tables when an authorized user first opens it. Production mode fails closed if the Supabase connection is missing; it will not silently fall back to local SQLite.

## 3. First-run notes

No local `hospital_hr.db` file was present when deployment preparation began, so there is no local database to migrate. The new Supabase database will start empty and seed the standard departments. Add staff records after verifying the authorized accounts and database connection.

Only `Admin` and `HR Manager` are currently allowed; the old shared/default passwords and Viewer account have been removed. Treat the app as sensitive HR data: limit the Google allowlist, use a private repository, and configure backups/retention in Supabase before entering real employee information.

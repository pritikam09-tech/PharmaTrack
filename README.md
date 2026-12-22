# PharmaTrack – features 9 and 12

Original six pages retained. Feature 9 adds a numeric Days Remaining column to Expiry Monitoring using the same SQLite date calculation already present on the Dashboard. Negative means expired, zero means expires today, positive means days left. Existing UTC date convention retained.

Feature 12 adds a login gate before all inventory pages, password masking, salted PBKDF2-SHA256 password verification, session handling and logout. Accounts are configured outside the database and code. All configured users have equal access. This is basic prototype authentication, not production hospital security; session-level retry delay is not a global rate limiter.

## Local setup (Windows terminal, in extracted project folder)

1. `python -m pip install -r requirements.txt`
2. `python auth.py` — enter one or more usernames and passwords (minimum 12 characters); blank username finishes. Password input is hidden. This creates `.streamlit/secrets.toml`. No preset accounts exist.
3. `python -m streamlit run app.py`

If a secrets file already exists, the setup script refuses to overwrite it. Do not upload secrets to GitHub. Keep your database backup private.

## Shared deployment

Create a separate GitHub branch and review changes with the group. Commit app.py, auth.py and the .gitignore additions (README optional). Do not replace the shared database with your downloaded copy. Before merging/deploying, the Streamlit app administrator should copy the `[pharmatrack_users]` configuration from the local secrets file into the app's private Secrets settings, not the repository. Coordinate rollout so that the app does not become inaccessible. Streamlit deployment and persistent cloud database storage were not changed.

## Manual acceptance tests

- Before login: inventory navigation and records are inaccessible.
- Incorrect password: error and no inventory access.
- Correct credentials: six original pages appear.
- Logout: returns to login, inventory no longer visible.
- Expiry Monitoring: compare the Days Remaining column against today for past, current and future dates; check existing status filter still works.
- Check all original pages, stock transactions and CSV downloads after login using test records.

Do not change real medicine expiry dates merely to test the feature. Test on a local copy.

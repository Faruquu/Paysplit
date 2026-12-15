# PaySplit tool choices

| Tool | Why it fit PaySplit |
| --- | --- |
| JavaScript, JSX, CSS, and React | React components let the employee and admin screens share forms and controls. CSS handles the desktop and mobile layouts. |
| Vite, Node.js, and npm | Vite gives the frontend a local dev server and builds static files for Vercel. npm installs dependencies from the lockfile. |
| Python 3.12 and FastAPI | Python keeps the split and ledger logic readable. FastAPI validates requests and provides interactive API docs for local testing. |
| SQLAlchemy, psycopg, and Alembic | SQLAlchemy and psycopg handle PostgreSQL queries and transactions. Alembic keeps the schema versioned and can generate SQL for a fresh database. |
| Supabase PostgreSQL, Auth, and Gmail SMTP | PostgreSQL gives the ledger transactions and constraints. Supabase Auth handles accounts and email codes, which are delivered through Gmail SMTP. |
| Flutterwave Test Mode | It lets us exercise NGN bank-transfer checkout and confirm salary collections with test payments. Beneficiary payouts are simulated in PaySplit’s ledger. |
| Dojah sandbox | Its EasyOnboard widget and webhook let us exercise Nigerian identity verification and liveness checks with sandbox fixtures. |
| Git and GitHub | Git keeps changes reviewable. GitHub gives Render and Vercel a shared source repository for deployment. |
| Render and Vercel | Render runs the Python API and exposes its webhook endpoints. Vercel serves the static frontend and supports direct links to app screens. |
| Figma and Chromium | Figma supplied the design reference. Chromium was used to compare desktop and mobile layouts and check interaction flows. |
| pytest and Node’s test runner | pytest covers API and ledger behavior against disposable PostgreSQL and provider fixtures. Node’s built-in runner covers frontend logic with no separate test framework. |

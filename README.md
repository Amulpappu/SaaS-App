<p align="center"><img src=".github/readme/banner.webp" width="100%" alt="SaaS Platform: Sign-in, billing, teams and admin, ready to build on"></p>

A complete, production-ready SaaS boilerplate featuring Authentication, Stripe Billing, role-based Team Collaboration, Analytics, and an Admin dashboard.

<p align="center"><picture><source media="(max-width: 600px)" srcset=".github/readme/short-phone.webp"><img src=".github/readme/short.webp" width="100%" alt="Every new web product needs the same login, billing and team pages first. Sign-up and login with hashed passwords. Stripe billing with plan upgrades and downgrades. Teams with Owner, Admin and Member roles."></picture></p>

<h3><picture><source media="(max-width: 600px)" srcset=".github/readme/title-1-phone.webp"><img src=".github/readme/title-1.webp" width="100%" alt="Tech Stack"></picture></h3>

- **Frontend**: React, Vite, TailwindCSS, Router, Recharts, Axios
- **Backend**: Python, FastAPI, SQLAlchemy, PostgreSQL, PassLib (bcrypt), Stripe
- **Infrastructure**: Docker, Docker Compose

<h3><picture><source media="(max-width: 600px)" srcset=".github/readme/title-2-phone.webp"><img src=".github/readme/title-2.webp" width="100%" alt="Features Included"></picture></h3>

1. **JWT Auth System**: Registration, secure hashed passwords, login, protected routes.
2. **Dashboard**: Metrics overview and charting using custom UI cards.
3. **Stripe Billing**: Check-out flows, webhook processing for upgrades/downgrades, auto-syncing DB state.
4. **Team System**: RBAC controls (Owner, Admin, Member), team invitations, list rendering.
5. **Admin Console**: Elevate privileges to see all users across the platform, suspend/reactivate accounts.
6. **Analytics**: Broad graphical aggregations on system revenue & usage.

<h3><picture><source media="(max-width: 600px)" srcset=".github/readme/title-3-phone.webp"><img src=".github/readme/title-3.webp" width="100%" alt="For developers"></picture></h3>

<details>
<summary><b>Setup Instructions</b></summary>

Ensure you have Docker and Docker Compose installed.

### 1. Environment Config
The pre-provided `docker-compose.yml` automatically passes standard DB secrets via environment to the FastAPI app.

To use Stripe, update the following keys in `docker/docker-compose.yml` under `backend`:
- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET`

*Note: By default Stripe functionality will gracefully error if keys are not provided.*

### 2. Run the platform
Execute the entire stack via Docker:

```shell
cd docker
docker compose up --build
```

**Services Booted:**
- **PostgreSQL Database**: Port `5432`
- **FastAPI Backend**: `http://localhost:8000` (auto-migrations running)
- **React Frontend**: `http://localhost:5173`

### 3. Usage
- Navigate to `http://localhost:5173` in your browser.
- Register a test account.
- The registration automatically creates a `User` entry and logs you in.
- To access the **Admin Console** natively, connect to postgres and set your user's `is_admin` to `true`:
  ```sql
  UPDATE users SET is_admin = true WHERE email = 'YOUR_EMAIL';
  ```

</details>

<details>
<summary><b>Deployment</b></summary>

Step-by-step guides (Docker, Railway, VPS, Windows) are in [`docs/deployment/`](docs/deployment). Start with [`QUICK_START.md`](docs/deployment/QUICK_START.md) or [`DEPLOYMENT_GUIDE.md`](docs/deployment/DEPLOYMENT_GUIDE.md).

> 🔐 Before deploying, set your own `SECRET_KEY` and Stripe keys as environment variables. Never use the defaults in production.

</details>

---

<p align="center">
  <a href="https://github.com/Amulpappu"><img src=".github/readme/more.webp" width="290" alt="More projects by Lohith"></a>
  <a href="https://lohith-portfolio-ten.vercel.app"><img src=".github/readme/portfolio.webp" width="290" alt="See my portfolio"></a>
</p>

<p align="center">Built by <b>Lohith K</b>, B.E. CSE (Cyber Security) student at Rathinam Technical Campus. <a href="https://www.linkedin.com/in/lohith-k-b1331a3a8">LinkedIn</a></p>

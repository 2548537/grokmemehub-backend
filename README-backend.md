# GrokMemeHub Backend

Node.js + Express backend for GrokMemeHub.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Configure Environment:
   Copy `.env.example` to `.env` and update credentials.
   ```bash
   cp .env.example .env
   ```
3. Database:
   Ensure MySQL is running and the database `grokmemehub` exists. The backend assumes tables (`users`, `memes`, `reactions`, etc.) are already created.

## Run

- Development (with nodemon):
  ```bash
  npm run dev
  ```
- Production:
  ```bash
  npm start
  ```

## API Endpoints

- **Auth**: `/api/auth/register`, `/api/auth/login`
- **Memes**: `/api/memes` (GET, POST), `/api/memes/:id` (PUT, DELETE), `/api/memes/trending`, `/api/memes/search`
- **Users**: `/api/users/location` (PUT)
- **Reactions**: `/api/reactions` (GET, POST)
- **Programs**: `/api/programs` (GET), `/api/programs/user/plans` (GET, POST)

# Portfolio Contact Form Backend

A small Node.js + Express server that uses Nodemailer to send emails from your
portfolio's contact form to your Gmail inbox.

## 1. Install dependencies

```bash
cd backend
npm install
```

## 2. Set up environment variables

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Fill in the values in `.env`:
   - `EMAIL_USER` — the Gmail account that will SEND the emails
   - `EMAIL_PASS` — a Gmail **App Password** (not your normal password)
   - `RECEIVER_EMAIL` — where messages should arrive (e.g. nainkiani21@gmail.com)
   - `ALLOWED_ORIGINS` — your portfolio's URL(s) for CORS

### How to get a Gmail App Password
1. Enable 2-Step Verification on the Google account: https://myaccount.google.com/security
2. Go to https://myaccount.google.com/apppasswords
3. Create a new app password (choose "Mail" / "Other")
4. Copy the 16-character password into `EMAIL_PASS` in `.env`

**Never use your real Gmail password. Never commit `.env` to GitHub.**

## 3. Run locally

```bash
npm start
```

Server runs at `http://localhost:5000`. Test it's alive by visiting that URL —
you should see "Portfolio contact backend is running."

## 4. Connect the frontend

In `index.html`, find this line in the contact form script:

```javascript
const API_URL = 'http://localhost:5000/api/contact';
```

- While testing locally, leave it as is (and run your portfolio from a local
  server, e.g. VS Code "Live Server" extension, not by double-clicking the file).
- After deploying the backend (step 5), replace it with your live backend URL, e.g.:
  ```javascript
  const API_URL = 'https://your-backend.onrender.com/api/contact';
  ```

## 5. Deploy the backend (free options)

**Render.com** (recommended, free tier):
1. Push this `backend` folder to a GitHub repo
2. Create a new "Web Service" on Render, connect the repo
3. Build command: `npm install`
4. Start command: `npm start`
5. Add the same environment variables from `.env` in Render's dashboard
6. Deploy — Render gives you a URL like `https://yourapp.onrender.com`

**Railway.app** works similarly.

## 6. Deploy the frontend

Deploy `index.html` via Netlify, Vercel, or GitHub Pages as usual. Just make
sure `API_URL` points to your deployed backend, and that backend's
`ALLOWED_ORIGINS` includes your frontend's domain.

## API Reference

**POST** `/api/contact`

Request body (JSON):
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "message": "Hello!"
}
```

Response (success):
```json
{ "success": true, "message": "Message sent successfully!" }
```

Response (error):
```json
{ "success": false, "message": "Error description" }
```

## Notes
- Rate limited to 5 submissions per IP every 15 minutes to prevent spam.
- All fields are validated on the server, regardless of frontend checks.

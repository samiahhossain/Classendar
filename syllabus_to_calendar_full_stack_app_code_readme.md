# Syllabus-to-Calendar — Full-stack app

> Upload syllabus PDFs, automatically extract important dates, and add them to Google Calendar (with user approval).

---

## What this repo contains

- **Backend (Node + Express)**
  - `server.js` — main Express server (file upload, parse, OAuth endpoints, event creation)
  - `googleAuth.js` — Google OAuth helper (using `googleapis`)
  - `parser.js` — PDF text extraction + date extraction (pdf-parse + chrono-node)
  - `package.json`

- **Frontend (React)**
  - `src/App.js` — single-file React app for upload, auth, preview
  - `public/index.html`

- **Dev & Deployment**
  - `Dockerfile`
  - `.env.sample`
  - `README.md` (this doc)

---

## Architecture & flow

1. User visits frontend and clicks **Sign in with Google**. This calls the backend `/auth/url` which returns an OAuth consent URL.
2. The user is redirected to Google's consent screen and then back to `/auth/redirect` on our backend.
3. Backend exchanges code for tokens and stores the refresh token (securely — see notes).
4. User uploads syllabus PDF via frontend `POST /upload` (multipart/form-data). Backend uses `pdf-parse` to extract text, then `chrono-node` to find dates and context.
5. Backend builds candidate events (title, start/end, description, source page) and returns them to frontend for user review.
6. User reviews and confirms which events to push to their Google Calendar. Frontend calls `POST /events` with chosen events. Backend uses the stored OAuth tokens to call Google Calendar API to insert events.

---

## Key implementation files (paste-ready)

> Note: filenames are given as headings. Save each file accordingly.

### `.env.sample`

```
PORT=4000
CLIENT_ID=your-google-client-id.apps.googleusercontent.com
CLIENT_SECRET=your-google-client-secret
REDIRECT_URI=http://localhost:4000/auth/redirect
FRONTEND_ORIGIN=http://localhost:3000
SESSION_SECRET=a-very-secure-secret
TOKEN_STORE=./tokens.json
```

---

### `package.json` (backend)

```json
{
  "name": "syllabus-to-calendar",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "multer": "^1.4.5",
    "pdf-parse": "^1.1.1",
    "chrono-node": "^2.8.4",
    "googleapis": "^118.0.0",
    "cookie-session": "^2.0.0"
  }
}
```

---

### `server.js`

```js
// server.js
require('dotenv').config();
const express = require('express');
const multer = require('multer');
const { google } = require('googleapis');
const path = require('path');
const fs = require('fs');
const cookieSession = require('cookie-session');
const { extractDatesFromPdf } = require('./parser');
const { getAuthUrl, getOAuthClient, saveTokens, getTokens } = require('./googleAuth');

const upload = multer({ dest: 'uploads/' });
const app = express();
app.use(express.json());
app.use(cookieSession({ name: 'session', keys: [process.env.SESSION_SECRET || 'dev'] }));

const FRONTEND = process.env.FRONTEND_ORIGIN || 'http://localhost:3000';
app.use((req, res, next) => {
  res.header('Access-Control-Allow-Origin', FRONTEND);
  res.header('Access-Control-Allow-Headers', 'Content-Type');
  res.header('Access-Control-Allow-Credentials', 'true');
  next();
});

// 1) Return OAuth consent URL
app.get('/auth/url', (req, res) => {
  const url = getAuthUrl();
  res.json({ url });
});

// 2) Redirect URI endpoint
app.get('/auth/redirect', async (req, res) => {
  const code = req.query.code;
  if (!code) return res.status(400).send('Missing code');
  try {
    const oAuth2Client = getOAuthClient();
    const { tokens } = await oAuth2Client.getToken(code);
    // persist refresh token for user session (demo: simple file store)
    saveTokens(tokens);
    // set a cookie/session flag so frontend knows user is connected
    req.session.authorized = true;
    res.redirect(FRONTEND + '/?connected=1');
  } catch (err) {
    console.error(err);
    res.status(500).send('Auth exchange failed');
  }
});

// 3) Upload PDF, extract candidate events
app.post('/upload', upload.single('file'), async (req, res) => {
  try {
    const filePath = req.file.path;
    const results = await extractDatesFromPdf(filePath);
    // clean up upload
    fs.unlinkSync(filePath);
    res.json({ events: results });
  } catch (err) {
    console.error(err);
    res.status(500).json({ error: 'Failed to parse PDF' });
  }
});

// 4) Create events (expects array of {summary, start, end, description})
app.post('/events', async (req, res) => {
  const chosen = req.body.events;
  if (!Array.isArray(chosen)) return res.status(400).send('Bad payload');

  try {
    const tokens = getTokens();
    if (!tokens) return res.status(401).send('No tokens stored; please authenticate');
    const oAuth2Client = getOAuthClient();
    oAuth2Client.setCredentials(tokens);
    const calendar = google.calendar({ version: 'v3', auth: oAuth2Client });

    const results = [];
    for (const e of chosen) {
      const event = {
        summary: e.summary || 'Syllabus: Important Date',
        description: e.description || '',
        start: { dateTime: e.start },
        end: { dateTime: e.end || e.start },
      };
      const created = await calendar.events.insert({ calendarId: 'primary', requestBody: event });
      results.push({ id: created.data.id, htmlLink: created.data.htmlLink });
    }
    res.json({ created: results });
  } catch (err) {
    console.error(err);
    res.status(500).json({ error: 'Failed to create events' });
  }
});

const PORT = process.env.PORT || 4000;
app.listen(PORT, () => console.log('Server running on', PORT));
```

---

### `googleAuth.js`

```js
// googleAuth.js
require('dotenv').config();
const { google } = require('googleapis');
const fs = require('fs');

const SCOPES = [
  'https://www.googleapis.com/auth/calendar.events',
  'openid',
  'profile',
  'email'
];

function getOAuthClient() {
  return new google.auth.OAuth2(
    process.env.CLIENT_ID,
    process.env.CLIENT_SECRET,
    process.env.REDIRECT_URI
  );
}

function getAuthUrl() {
  const oAuth2Client = getOAuthClient();
  return oAuth2Client.generateAuthUrl({
    access_type: 'offline',
    prompt: 'consent',
    scope: SCOPES,
  });
}

function saveTokens(tokens) {
  // WARNING: demo storage. Replace with secure DB & encryption in production.
  fs.writeFileSync(process.env.TOKEN_STORE || './tokens.json', JSON.stringify(tokens, null, 2));
}

function getTokens() {
  try {
    const raw = fs.readFileSync(process.env.TOKEN_STORE || './tokens.json');
    return JSON.parse(raw);
  } catch (e) {
    return null;
  }
}

module.exports = { getAuthUrl, getOAuthClient, saveTokens, getTokens };
```

---

### `parser.js`

```js
// parser.js
const fs = require('fs');
const pdf = require('pdf-parse');
const chrono = require('chrono-node');

async function extractDatesFromPdf(filePath) {
  const dataBuffer = fs.readFileSync(filePath);
  const data = await pdf(dataBuffer);
  const text = data.text || '';

  // naive split into lines to keep context
  const lines = text.split(/\r?\n/).map(l => l.trim()).filter(Boolean);

  const candidates = [];
  for (let i = 0; i < lines.length; i++) {
    const line = lines[i];
    const results = chrono.parse(line);
    if (results.length) {
      for (const r of results) {
        const start = r.start ? r.start.date() : null;
        const end = r.end ? r.end.date() : null;
        // build a simple summary using neighboring text
        const context = [lines[Math.max(0, i-1)], line, lines[i+1]].filter(Boolean).join(' ');
        candidates.push({
          summary: context.substring(0, 80),
          start: start ? start.toISOString() : null,
          end: end ? end.toISOString() : (start ? new Date(start.getTime() + 60*60*1000).toISOString() : null),
          description: `Extracted from syllabus: "${context}"`
        });
      }
    }
  }

  // optional: dedupe by start+summary
  const seen = new Map();
  const unique = [];
  for (const c of candidates) {
    const k = `${c.start}|${c.summary}`;
    if (!seen.has(k)) { seen.set(k, true); unique.push(c); }
  }
  return unique;
}

module.exports = { extractDatesFromPdf };
```

---

### Frontend `src/App.js` (React)

```jsx
import React, { useEffect, useState } from 'react';

function App(){
  const [authUrl, setAuthUrl] = useState('');
  const [file, setFile] = useState(null);
  const [candidates, setCandidates] = useState([]);
  const [selected, setSelected] = useState(new Set());

  useEffect(()=>{
    fetch('/auth/url').then(r=>r.json()).then(j=>setAuthUrl(j.url)).catch(()=>{});
  },[]);

  async function upload(e){
    e.preventDefault();
    if(!file) return alert('pick a file');
    const fd = new FormData();
    fd.append('file', file);
    const res = await fetch('/upload', { method: 'POST', body: fd, credentials: 'include' });
    const j = await res.json();
    setCandidates(j.events || []);
  }

  function toggle(i){
    const s = new Set(selected);
    if(s.has(i)) s.delete(i); else s.add(i);
    setSelected(s);
  }

  async function push(){
    const events = Array.from(selected).map(i => candidates[i]);
    const res = await fetch('/events', { method: 'POST', headers: {'Content-Type':'application/json'}, body: JSON.stringify({events}), credentials: 'include' });
    const j = await res.json();
    alert('Created ' + (j.created||[]).length + ' events');
  }

  return (
    <div style={{maxWidth:800, margin:'0 auto', padding:20}}>
      <h1>Syllabus → Google Calendar</h1>
      <p>
        <a href={authUrl}>Sign in with Google</a>
      </p>
      <form onSubmit={upload}>
        <input type="file" accept="application/pdf" onChange={e=>setFile(e.target.files[0])} />
        <button type="submit">Upload & Extract</button>
      </form>

      <h2>Detected candidate events</h2>
      <ul>
        {candidates.map((c, i) => (
          <li key={i}>
            <label>
              <input type="checkbox" onChange={()=>toggle(i)} />
              <strong>{c.summary}</strong> — {new Date(c.start).toLocaleString()}
              <div style={{fontSize:12}}>{c.description}</div>
            </label>
          </li>
        ))}
      </ul>
      {candidates.length>0 && <button onClick={push}>Add selected to Google Calendar</button>}
    </div>
  );
}

export default App;
```

---

### `Dockerfile` (optional)

```
FROM node:18
WORKDIR /app
COPY . /app
RUN npm install --production
EXPOSE 4000
CMD ["node","server.js"]
```

---

## Setup steps (short)

1. Create a Google Cloud project, enable Calendar API, and create OAuth 2.0 credentials (Web application). Add `http://localhost:4000/auth/redirect` as redirect URI and set your frontend origin in allowed JavaScript origins. Download client id/secret and put in `.env`.
2. `npm install` in the backend folder.
3. Run backend: `node server.js` (or `npm run dev`). Run frontend (`create-react-app` or other): `npm start` on port 3000. Update `FRONTEND_ORIGIN` if different.
4. Click **Sign in with Google** in frontend, complete consent. Upload a PDF and follow flow.

---

## Limitations & next steps

- **Extraction accuracy**: this is a heuristic approach. Syllabi vary wildly. Consider fine-tuning an NLP model, using layout-aware PDF parsing (pdf-lib, PDF.js) or a supervised ML model for higher accuracy.
- **Time zones**: Extracted ISO strings use system timezone handling; you may want to detect timezone or allow user choice.
- **Security**: Do **not** store OAuth refresh tokens in plaintext for production. Use encrypted DB, rotate secrets, and follow Google OAuth verification if publishing to users.
- **Rate limits & quotas**: watch Google API quotas and handle failures/retries.

---

## License & credits

Open-source demo. Uses `pdf-parse` for PDF text extraction and `chrono-node` for natural-language date parsing.

---



# Syllabus-to-Calendar — Full-stack app

> Upload syllabus PDFs, automatically extract important dates, and add them to Google Calendar (with user approval).

---

## What this repo contains

- **Backend (Node + Express)**
  - `server.js` — main Express server (file upload, parse, OAuth endpoints, event creation)
  - `googleAuth.js` — Google OAuth helper (using `googleapis`)
  - `parser.js` — PDF text extraction + date extraction (pdf-parse + chrono-node)
  - `package.json`

- **Frontend (React + Tailwind + shadcn/ui)**
  - `src/App.js` — main app with styled components
  - `public/index.html`

- **Dev & Deployment**
  - `Dockerfile`
  - `.env.sample`
  - `README.md` (this doc)

---

## Architecture & flow

1. User visits frontend and clicks **Sign in with Google** (pretty button). This calls the backend `/auth/url`.
2. After consent, user is redirected back with tokens.
3. Upload syllabus PDF → backend parses with `pdf-parse` + `chrono-node`.
4. Candidate events are displayed in a styled list with checkboxes and preview cards.
5. User confirms → chosen events added to Google Calendar.

---

## Key implementation files

### Frontend `src/App.js` (React + Tailwind + shadcn/ui)

```jsx
import React, { useEffect, useState } from "react";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Checkbox } from "@/components/ui/checkbox";
import { Upload, Calendar, LogIn } from "lucide-react";

function App() {
  const [authUrl, setAuthUrl] = useState("");
  const [file, setFile] = useState(null);
  const [candidates, setCandidates] = useState([]);
  const [selected, setSelected] = useState(new Set());

  useEffect(() => {
    fetch("/auth/url")
      .then((r) => r.json())
      .then((j) => setAuthUrl(j.url))
      .catch(() => {});
  }, []);

  async function upload(e) {
    e.preventDefault();
    if (!file) return alert("Pick a file first");
    const fd = new FormData();
    fd.append("file", file);
    const res = await fetch("/upload", {
      method: "POST",
      body: fd,
      credentials: "include",
    });
    const j = await res.json();
    setCandidates(j.events || []);
  }

  function toggle(i) {
    const s = new Set(selected);
    if (s.has(i)) s.delete(i);
    else s.add(i);
    setSelected(s);
  }

  async function push() {
    const events = Array.from(selected).map((i) => candidates[i]);
    const res = await fetch("/events", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ events }),
      credentials: "include",
    });
    const j = await res.json();
    alert("Created " + (j.created || []).length + " events");
  }

  return (
    <div className="min-h-screen bg-gray-50 flex flex-col items-center p-6">
      <header className="text-center mb-8">
        <h1 className="text-4xl font-bold mb-2 flex items-center justify-center gap-2">
          <Calendar className="w-8 h-8 text-blue-600" /> Syllabus → Calendar
        </h1>
        <p className="text-gray-600 max-w-lg">
          Upload your course syllabus, and we’ll extract important dates for you to
          review and add to Google Calendar.
        </p>
      </header>

      <div className="space-y-6 w-full max-w-2xl">
        <Card>
          <CardHeader>
            <CardTitle>1. Connect Google Calendar</CardTitle>
          </CardHeader>
          <CardContent>
            <a href={authUrl}>
              <Button className="w-full flex items-center gap-2">
                <LogIn className="w-4 h-4" /> Sign in with Google
              </Button>
            </a>
          </CardContent>
        </Card>

        <Card>
          <CardHeader>
            <CardTitle>2. Upload Syllabus PDF</CardTitle>
          </CardHeader>
          <CardContent>
            <form
              onSubmit={upload}
              className="flex flex-col items-center gap-4"
            >
              <input
                type="file"
                accept="application/pdf"
                onChange={(e) => setFile(e.target.files[0])}
                className="block w-full text-sm text-gray-600 file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-sm file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100"
              />
              <Button type="submit" className="flex items-center gap-2">
                <Upload className="w-4 h-4" /> Upload & Extract
              </Button>
            </form>
          </CardContent>
        </Card>

        {candidates.length > 0 && (
          <Card>
            <CardHeader>
              <CardTitle>3. Review & Select Events</CardTitle>
            </CardHeader>
            <CardContent className="space-y-4">
              {candidates.map((c, i) => (
                <div
                  key={i}
                  className="flex items-start gap-3 p-3 border rounded-lg bg-white shadow-sm hover:bg-gray-50"
                >
                  <Checkbox
                    id={`event-${i}`}
                    onCheckedChange={() => toggle(i)}
                  />
                  <label
                    htmlFor={`event-${i}`}
                    className="flex-1 cursor-pointer"
                  >
                    <p className="font-medium">{c.summary}</p>
                    <p className="text-sm text-gray-500">
                      {new Date(c.start).toLocaleString()}
                    </p>
                    <p className="text-xs text-gray-400">{c.description}</p>
                  </label>
                </div>
              ))}
              <Button
                onClick={push}
                className="w-full flex items-center gap-2"
              >
                <Calendar className="w-4 h-4" /> Add Selected to Google Calendar
              </Button>
            </CardContent>
          </Card>
        )}
      </div>
    </div>
  );
}

export default App;
```

---

## Improvements
- Clean Tailwind styling (cards, spacing, typography)
- Buttons with icons (`lucide-react`)
- Candidate events shown in modern checkable cards
- Step-by-step flow: **Connect → Upload → Review → Confirm**

---

The backend stays the same — only frontend is restyled for a modern, clean look.

---

## Next steps

Would you like me to also add **animations** (e.g., fade-in cards using Framer Motion) to make it even smoother?


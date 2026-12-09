# Interactive Video Quiz

Interactive Video Quiz is a React web application for creating and watching timestamped quizzes over YouTube videos. Teachers can create classes, manage student enrollment, build interactive lessons, and assign videos. Students can watch assigned lessons and answer questions that pause playback at configured timestamps.

## Features

- Teacher and student registration and login.
- Role-based routes for teacher and student dashboards.
- Teacher class creation and student enrollment by email.
- YouTube lesson creation and editing.
- Timestamped interactions with three types: multiple choice, open ended, and note.
- Student playback that pauses at interactions and displays an answer overlay.
- Multiple-choice feedback and response submission.
- Class assignments for interactive videos.
- Google Sheets storage through a Google Apps Script web app.

## Technology stack

- React 19 with Vite.
- React Router DOM for client-side routing and protected routes.
- Tailwind CSS for styling.
- `react-youtube` for embedded YouTube playback.
- Axios for frontend-to-backend requests.
- Google Apps Script as the backend web app.
- Google Sheets as the data store.

The application source is in [`interactive-video-quiz/`](interactive-video-quiz/). The repository root does not contain a frontend package manifest.

## Running locally

### Prerequisites

- Node.js. The existing project README specifies Node.js 18 or later.
- A Google account if you need to deploy the backend.

### Configure and deploy the backend

1. Create or open a Google Sheet.
2. Open **Extensions > Apps Script**.
3. Copy the complete contents of [`interactive-video-quiz/backend/Code.js`](interactive-video-quiz/backend/Code.js) into the Apps Script project.
4. Deploy the script as a web app with **Execute as: Me** and **Who has access: Anyone**.
5. Deploy a new version whenever the Apps Script code changes.
6. Copy the resulting web app URL.

The Apps Script creates these sheets on first access when they do not exist: `Users`, `Classes`, `Enrollments`, `Assignments`, `Videos`, `Interactions`, and `Responses`.

### Install and start the frontend

From the repository root:

```bash
cd interactive-video-quiz
npm install
```

Set the `API_URL` constant in [`src/services/api.js`](interactive-video-quiz/src/services/api.js) to the deployed Google Apps Script web app URL, then start the Vite development server:

```bash
npm run dev
```

Other scripts defined by the project are:

```bash
npm run build
npm run lint
npm run preview
```

## Current limitations

- The backend is a Google Apps Script project rather than a separately runnable server.
- Video interactions are appended to the `Interactions` sheet; the current backend does not provide update or delete operations for saved interactions.
- The teacher UI includes lesson and class management, but the repository does not implement teacher response analytics or reporting views.
- Student response submission currently sends the literal `student_1` identifier from the lesson page.
- Open-ended answers and notes are treated as automatically correct in the frontend. Multiple-choice correctness is handled in the browser.
- The backend accepts the submitted score and does not independently grade or validate responses.
- The frontend uses a hard-coded API URL in `src/services/api.js` rather than an environment-based configuration.
- The repository contains design and requirements documents describing features that are not all present in the current implementation.

## Security notes

Do not use the current backend with real user passwords or sensitive student data without a security review. `backend/Code.js` stores and compares passwords in plain text in Google Sheets, and its web-app deployment instructions allow anonymous access. Backend actions do not establish a session or enforce the logged-in user's ownership of classes, videos, or responses. The frontend also stores the returned user object in browser `localStorage`.

The committed `src/services/api.js` contains a deployed Google Apps Script URL. Treat that endpoint as public, rotate or replace it if it is not intended for repository users, and move deployment-specific configuration out of source control before publishing a production deployment.

The project ignores `node_modules`, `dist`, local files, logs, and common editor artifacts. No `node_modules`, log files, build output, archive, environment file, or key file was present in the audited working tree.

# Project Report

## Portfolio at a glance

| Repository | Main purpose | Main technologies |
|---|---|---|
| [ADVANCE-RENDERING-SYSTEM-ARS](https://github.com/sayan08880/ADVANCE-RENDERING-SYSTEM-ARS) | Lightweight front-end framework for hash-routed multi-page sites | HTML, CSS, JavaScript |
| [WHEATHER-APP](https://github.com/sayan08880/WHEATHER-APP) | Weather dashboard for a current location, searched places, and a world-city list | HTML, CSS, browser JavaScript, OpenWeather API, ARS page loader |
| [NETSPEED](https://github.com/sayan08880/NETSPEED) | Browser-based connection speed and latency measurements | Flask, Python, JavaScript, Cloudflare speed-test endpoints, ipinfo |
| [VIRTUAL-LINE-SYS](https://github.com/sayan08880/VIRTUAL-LINE-SYS) | Appointment booking, queue management, and email reminders | Node.js, Express, Firestore, Nodemailer/SMTP |
| [CANCER-PREDICTION](https://github.com/sayan08880/CANCER-PREDICTION) | Educational web demonstration of a trained classification model | Flask, pandas, scikit-learn, joblib |
| [PRIVATE-CHAT](https://github.com/sayan08880/PRIVATE-CHAT) | Token-based real-time chat backed by Firebase | Node.js, Express, Firebase Realtime Database, browser Web Crypto |
| [OLLAMA-UI](https://github.com/sayan08880/OLLAMA-UI) | Local-model chat with optional web search, file reading, and Gmail assistance | Flask, Ollama, Python, Tavily, Google Gmail API; optional Qt/C++ desktop client |
| [LIVE-LOCATION-TRACK](https://github.com/sayan08880/LIVE-LOCATION-TRACK) | Consent-based live location display and history for authorized devices | Node.js, Express, Socket.IO, browser geolocation, local JSON, Cloudflare Tunnel |
| [FACE-DETECTOR](https://github.com/sayan08880/FACE-DETECTOR) | AI-powered face detection, confidence analysis, and SQLite-backed detection history | Flask, YOLOv8n, PyTorch, OpenCV, SQLite |
| [TYPEME](https://github.com/sayan08880/TYPEME) | Typing-practice application with live progress and custom text | Node.js, Express, browser JavaScript, Web Audio API |

---

## 1. ADVANCE-RENDERING-SYSTEM-ARS

### Purpose and user flow

ARS is a small, static front-end framework for building multi-page browser applications from one HTML shell and reusable page fragments. A route is selected through a URL hash (such as `#info`); the router loads the matching fragment into the shell without a full-page navigation. The framework includes a loading overlay, background page preloading, an in-memory cache, and lightweight rendering/hover statistics.

### How routing and rendering work

1. `index.html` loads the engine modules first, followed by `JS/router.js` and `JS/app.js`; the order matters because the app expects the engine APIs to exist.
2. `JS/app.js` loads route definitions from `pages.json`, creates navigation links, registers each route, and starts the router.
3. The router reads the current hash. Over HTTP/HTTPS it fetches the configured HTML fragment, inserts it into `#app`, and re-executes fragment scripts. If a route cannot be fetched, built-in embedded fallbacks can be used.
4. Loaded fragments are cached. After the first route appears, other pages are preloaded in the background.
5. The Engine modules provide FPS/frame-time statistics, an LRU cache with a 2 MB soft limit, hover tracking, and a progress/loading overlay.

The public browser API is grouped under `window.ARS`: `ARS.Router`, `ARS.Renderer`, `ARS.Cache`, `ARS.Hover`, and `ARS.Preloader`. The Status page can read these APIs to show route count, cache size, frame performance, hover statistics, and load timing.

### Adding pages and running locally

Create a fragment under `page/` containing only the page section/content, then add its name, title, and path to `pages.json`. ARS builds the navigation entry and makes the route available at `#<name>`. Open `index.html` directly for the embedded built-in pages, or, preferably, run a local static server (`python -m http.server 8000`, `npx serve .`, or an equivalent) so the configured page files and route JSON can be fetched. ARS has no application server or package-based build step.

### Project boundaries

ARS is a front-end framework rather than a complete website or backend. It does not provide server-side routing, user authentication, or data storage. Its renderer metrics and hover analysis are browser-side diagnostics; they should not be treated as production monitoring.

---

## 2. WHEATHER-APP

### Purpose and user flow

This is a browser weather dashboard with two hash-routed pages: **Location** and **World**. On the Location page, the user can allow browser location access or search for a place. The app requests current conditions and air-pollution data from OpenWeather, then displays temperature, feels-like temperature, humidity, wind, visibility, pressure, cloud cover, sunrise/sunset, and air-quality measurements. If location permission is denied, the app falls back to a default city. The Celsius/Fahrenheit control changes the displayed temperatures.

The World page presents weather and local time for a list of about 500 cities. It renders only the visible rows, fetches weather as cards come into view, and caches successful city responses in browser storage for 15 minutes. Requests are queued, limited to five in flight, and throttled to avoid exceeding the configured per-minute request rate. Selecting a city can take the user to its location view.

### How the application is assembled

- `index.html` is the shell; `pages.json` declares the Location and World fragments.
- `JS/app.js` initializes the ARS rendering helpers, builds navigation, registers routes, and starts hash routing.
- `JS/router.js` loads page fragments into the shell and preloads other routes after the first page.
- `JS/weather-core.js` contains the weather requests, formatting, location/search behavior, world-list rendering, and caching.
- `JS/cities.js` supplies the world-city data. `Engine/` contains rendering statistics, cache, hover, and preload helpers.

Run it from the repository root with a local HTTP server (for example, `python3 -m http.server 8000`) and open `http://localhost:8000`. Serving over HTTP is needed for fetching page fragments and route configuration.

### External services and operational notes

The browser calls OpenWeather directly for current weather and air pollution, so an API key is required and the browser needs network access. The current source places the key in client-side JavaScript; anything shipped to a browser is public. Rotate/restrict it and consider moving authenticated API calls behind a server-side proxy. Browser geolocation requires the user's permission and a secure context in deployed environments.

---

## 3. NETSPEED

### Purpose and measurement flow

NETSPEED separates the speed test from the web server so results describe the visitor's connection, not the hosting provider's connection:

1. The Flask server serves the page and exposes `/api/isp`.
2. The browser requests ISP/IP/location details from `/api/isp`; the server looks up an address using ipinfo. If a useful visitor address is unavailable locally, it asks ipinfo to identify the server's outbound address.
3. The browser measures ping and jitter using repeated small fetches to Cloudflare's speed-test service.
4. It measures download speed by retrieving a known-size response and upload speed by posting a generated data blob.
5. The page displays the measurements and supports repeating the test in live mode.

The speed measurements therefore use the browser and Cloudflare. Flask is primarily the UI host and ISP lookup proxy; it does not measure the server's own bandwidth.

### Files, endpoints, and running

- `app.py` defines `/`, `/api/health`, and `/api/isp`.
- `templates/index.html` provides the page structure.
- `static/app.js` controls the tests and updates the results; `static/style.css` provides the presentation.

For local development, create a Python virtual environment, install `requirements.txt`, run `python app.py`, and open `http://127.0.0.1:5000`. The README's Render deployment uses Gunicorn with one worker and four threads.

### Privacy and deployment notes

The ISP lookup handles public IP and approximate location information and sends the address to ipinfo. Explain this to users where appropriate. When deployed behind a proxy, forwarded-IP headers must be supplied by a trusted proxy; do not treat arbitrary client-supplied forwarding headers as verified identity.

---

## 4. VIRTUAL-LINE-SYS

### Purpose and appointment flow

This service accepts appointment details, stores them in Firestore, and sends a reminder to the customer's email address. A booking includes a name, email, appointment time, optional custom message, and a reminder lead time. The API validates the input, rejects invalid or past appointment times, normalizes email casing, and stores both the supplied appointment string and a normalized ISO timestamp.

A scheduled worker checks pending appointments every minute. When a reminder becomes due, it uses a Firestore transaction to claim that appointment so overlapping workers do not send duplicates. It sends an HTML email through a configured SMTP provider. If sending fails, it releases the claim so a later run can retry. An external scheduler can call the reminder endpoint when the hosting platform sleeps; a shared secret can protect that trigger.

### Architecture and API

- `server.js` loads environment settings, starts the Express app, checks SMTP configuration, and starts the optional in-process reminder job.
- `src/app.js` configures security headers, request parsing, rate limits, static files, API routes, and error handlers.
- `src/routes/`, `src/controllers/`, and `src/services/` split HTTP routing from appointment, email, and reminder logic.
- `src/config/` initializes Firebase Admin and the SMTP transport; `src/jobs/` contains the scheduler and worker.
- `public/` is the booking/queue interface; `tests/` contains API and appointment tests.

Main routes are `GET /health`, `POST /api/appointments`, `GET /api/appointments`, `GET /api/appointments/:id`, `DELETE /api/appointments/:id`, `DELETE /api/appointments`, and `POST` or `GET /api/run-reminders`. The appointment collection is named `appointments`; stored fields include contact details, appointment time, reminder status, and creation time.

### Setup and production requirements

Install Node.js 18+, run `npm install`, and configure Firebase service-account credentials plus SMTP host, port, authentication, and a verified sender address in environment variables. Start with `npm start` (or `npm run dev` for development). A valid Firestore project and working SMTP account are required for bookings and email delivery. For sleeping/free-tier hosts, disable the in-process scheduler and configure an external cron caller with the reminder secret.

### Important access-control note

The current API includes listing and destructive delete operations and does not show user/admin authentication protecting them. Add authorization before exposing the service publicly; rate limiting and security headers do not replace access control. Keep Firebase credentials, SMTP secrets, and the reminder secret out of source control.

---

## 5. CANCER-PREDICTION

### Purpose and prediction flow

This is an educational Flask demonstration, not a medical diagnostic tool. The web form accepts three measurements—mean radius, mean texture, and mean perimeter. Flask parses the values, constructs a one-row pandas data frame, and passes it to a pre-trained scikit-learn Logistic Regression classifier. The result page maps the model's binary output to the app's benign/malignant labels.

`train_model.py` reads `DATA/cancer_data.csv`, maps diagnosis labels to a binary target, trains the classifier using the three selected measurements, and saves it to `model/cancerprediction.joblib`. `app.py` loads that artifact once when the server starts and serves the input and result templates.

### Running and deployment

Install the requirements (`Flask`, `pandas`, `numpy`, `scikit-learn`, and `joblib`), optionally retrain with `python train_model.py`, then run `python app.py` and open `http://127.0.0.1:5000`. The repository also includes a Procfile/runtime configuration for a Gunicorn-style web deployment. `GET /` renders the form and `POST /predict` processes a submitted prediction.

### Limitations

The application uses only three measurements and presents a simple model output. It does not establish clinical validity, explain uncertainty, or replace professional evaluation. Do not use the result to make health decisions; consult a qualified medical professional.

---

## 6. PRIVATE-CHAT

### Purpose and message flow

This application offers token-based chat rooms without conventional user accounts. The browser connects directly to Firebase Realtime Database, joins a room identified by its token, and listens for room settings, online users, typing state, and messages. New messages are encrypted in the browser with the Web Crypto API using AES-GCM before being written to Firebase; participants with the matching room secret decrypt them in their browsers. Rooms can optionally require a password. The interface also includes presence/typing indicators and an administration view for room management.

The Node/Express server serves the static client, applies Helmet/CORS and rate limiting, provides `/api/health` and token validation, and returns the chat page for other app paths. It is not the message database: Firebase configuration and database rules determine whether the browser can read or write room data.

### Running

Use Node.js 18+, install packages with `npm install`, and start the service with `npm start` (or `npm run dev` while developing). The application needs a Firebase Realtime Database configuration and appropriate Firebase security rules. The default local server port is 3000.

### Security and privacy notes

Client-side encryption is useful only when the room secret is strong and kept private; it does not secure weak credentials or compensate for permissive Firebase rules. The README describes a fixed admin login, which should not be treated as production authentication. Replace demo credentials, enforce server-side/admin authorization where needed, review database rules, and verify retention/deletion behavior before storing sensitive conversations. The frontend and Firebase configuration are visible to users by design.

---

## 7. OLLAMA-UI

### Purpose and browser application flow

OLLAMA-UI is a local AI assistant interface. The Flask server serves the web page and exposes API routes. The browser can request the installed Ollama models, select one, and send chat messages; Flask forwards the conversation to the local Ollama API and streams the generated response back to the browser. The model runs on the machine hosting Ollama.

Optional capabilities add external services:

- **File reading:** `/api/upload` accepts supported text/code and PDF files, extracts text, and applies upload/response limits before returning it to the browser.
- **Web search:** Tavily searches for relevant pages; a limited set of results is added as context for the model. A Tavily key is needed for this feature.
- **Gmail:** Google OAuth enables reading a small number of recent messages, asking the local model to analyze them, and creating a Gmail draft. The draft flow saves a draft; it does not send the email.
- **Terminal client:** `hulk/cli.py` provides an additional command-line interface using shared Ollama helpers.

Main browser routes include `/`, `/api/models`, `/api/upload`, `/api/chat`, and `/api/gmail/status`, `/api/gmail/connect`, `/api/gmail/read`, `/api/gmail/analyze`, and `/api/gmail/draft`.

### Optional desktop client

`OLLAMA-DESKTOP/` is a separate Qt 6/C++17 desktop chat client. It talks to the local Ollama API, streams chat responses, lists models, and extracts text from supported attachments. It is built with CMake and requires Qt 6 development libraries and a running Ollama service. It is not the Flask web app and has a separate build process.

### Setup and data boundaries

Install Python dependencies from `requirements.txt`, run Ollama locally, and pull at least one model. Start the web interface with `python app.py` and open `http://127.0.0.1:5000`. Copy `.env.example` to `.env` and configure the Ollama URL/model; Tavily and Gmail credentials are only needed for their optional integrations. Gmail OAuth client/token files and `.env` must remain private.

Chat content is sent to the configured Ollama service. Web-search queries go to Tavily, and Gmail operations access the authorized Google account. Avoid uploading confidential files unless the deployment and its data handling meet the user's privacy requirements.

---

## 8. LIVE-LOCATION-TRACK

### Authorized tracking flow

This Node.js application has an administrator view, a browser page that requests device location, a live map, and a location-history endpoint. A browser obtains coordinates through the standard geolocation permission prompt and submits them to the server. Express updates the in-memory set of currently connected targets, emits Socket.IO events so the administrator's map can update in real time, and appends each location update with an identifier and timestamp to `History.json`. The map uses Leaflet/OpenStreetMap. The history is stored locally as JSON rather than in an external database.

The server starts a Cloudflare Tunnel to expose its local HTTP service and prints the local and tunnel addresses. Main paths include `/login`, `/weather` (the location-submission page and receiver), `/` (administrator panel), `/map?id=...`, and `/history`. The administrator pages are guarded by a cookie-token check in the router.

### Running and data handling

Install the required Node packages with `npm install` and run `npm start`. The default service port is configured in the project; `PORT` can override it. The tunnel requires network access. `History.json` is persistent, readable local data; plan access controls, retention, backups, and deletion before deployment.

### Privacy and security requirements

Use this only for your own devices or with explicit, informed consent. A weather-style page or a public tunnel does not make undisclosed tracking acceptable. The browser should clearly explain what location is collected and why before the user grants permission. The current repository stores login settings in source code, so replace those values and use environment-managed secrets before deployment. Protect the public tunnel and history endpoint, use HTTPS, add stronger authentication/authorization and request validation, and avoid collecting more location history than necessary.

---

## 9. TYPEME

### Practice flow and scoring

TYPEME serves a typing-practice interface with built-in stories, custom text entry, and optional `.txt` upload. The browser's `TypingEngine` lays text out into practice lines, accepts typed characters, highlights correct/incorrect/current positions, and tracks elapsed time and progress. It calculates net and gross words per minute, accuracy, typed-character counts, completed lines, and completion percentage, then sends progress/completion events for the UI and results modal. The interface also includes themes, configurable typography, keyboard sound styles, and responsive layouts.

The server is an Express application. It serves static files and exposes `GET /api/stories`, `GET /api/story/:index`, `GET /api/random-story`, and `POST /api/upload`. The upload route accepts `.txt` files up to 2 MB, removes NUL characters, enforces a 30,000-word limit, and returns text and counts; the browser can then use that text for practice. The server does not persist practice results.

### Running

Install Node.js 18+ dependencies with `npm install` and start with `npm start`; open `http://localhost:5000`. The service can use a different port through `PORT`. The practice content is kept in `public/stories/stories.json`; the main typing logic and interface live under `public/js/` and `public/css/`.

---

## 10. FACE-DETECTOR

### Purpose and detection flow

FACE-DETECTOR is a Flask web application that detects faces in uploaded JPG, JPEG, or PNG images using a locally stored YOLOv8n checkpoint. The interface provides numbered bounding boxes, individual confidence scores, image-level statistics, annotated image previews, and configurable detection thresholds.

The browser sends the image to the Flask API as multipart form data. The backend validates the file extension, image format, upload size, and pixel count. Pillow decodes the image and applies EXIF orientation correction, then OpenCV converts it to a model-compatible array. The locally loaded YOLOv8n model performs inference and returns face bounding boxes and confidence scores. OpenCV draws the numbered annotations, and the API returns the original and annotated image views without saving image bytes to disk.

Users can adjust a confidence threshold from 5% to 95%, compare multiple thresholds from one inference run, and download the annotated image. Detection confidence is a model score, not a calibrated probability or identity-match result.

### Dashboard, analytics, and history

The dashboard reports the number of images analysed, faces detected, average confidence, processing time, confidence distributions, recent trends, and model information. Detection metadata and face coordinates are stored in SQLite, while original and annotated image bytes remain in memory and are not persisted.

History supports pagination, individual result details, individual record deletion, and confirmed deletion of all records. The application uses Flask-SQLAlchemy and Flask-Migrate/Alembic for database operations.

### Architecture and running locally

The main application entry point is `app.py`; backend modules handle routes, detection, validation, image processing, storage, analytics, database setup, and SQLAlchemy models. Templates and static assets provide the HTML, Liquid Glass-style CSS, JavaScript interface, and Chart.js analytics.

Install the Python requirements, configure environment variables from `.env.example`, and run the Flask application or the Gunicorn-based production command. Optional HTTP Basic Authentication, upload limits, security headers, and non-cacheable API responses provide additional deployment protections.

### Model and limitations

The project uses a YOLOv8n `face` detection checkpoint from `models/best.pt`, trained on WIDER FACE with an input size of 640 pixels. Its reported checkpoint metrics are 84.0% precision, 58.8% recall, 67.4% mAP@50, and 35.8% mAP@50–95. These metrics do not guarantee results for every image, and recall can miss faces in difficult conditions.

Inference is model detection only; the application does not identify or verify a person's identity. Face data and detection history should be handled according to applicable privacy and consent requirements.

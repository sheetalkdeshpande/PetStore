# Pet Store: Milestone 1

A beginner-friendly learning project with two small applications:

- **Frontend:** a Next.js sample pet catalog, species filter, and detail pages with TypeScript.
- **Backend:** a Python FastAPI application with `GET /health`.

The catalog uses fictional data stored in the frontend. There is no database, authentication, payment processing, or AI yet. This is a local learning demo, not a production-ready store.

See [the roadmap](./ROADMAP.md) for future milestones.

## What was set up

- A local Git repository and ignore rules for dependencies, build outputs, and secrets. No commit has been created.
- A Next.js App Router application, scaffolded with `create-next-app`.
- A Python virtual environment inside `backend\.venv`.
- A typed health response and one backend test.
- A responsive catalog using local system fonts and a local placeholder illustration, with no external image or font downloads.
- Four fictional pets demonstrating available, reserved, and sold states.
- A labeled species filter, empty-state reset, detail navigation, and a missing-pet page.

Verified with Node.js 26.13.0, npm 11.20.0, and Python 3.15.2 on this machine. The frontend framework versions are recorded in its package manifest and npm lockfile; direct backend dependencies are pinned to the versions tested here.

## Run locally

The initial setup has already installed the dependencies. If the development servers are still running, just open the links below; do not start a second copy.

### Terminal 1: frontend

Open a VS Code PowerShell terminal at the project root:

```powershell
Set-Location "C:\Users\shdeshpande\OneDrive - Microsoft\Documents\Learning\PetStore"
Set-Location frontend
npm run dev
```

Open **http://127.0.0.1:3000**.

Only the frontend is needed for Milestone 1. Filtering and detail pages work without the backend running.

### Terminal 2: backend (optional for this milestone)

Open a second PowerShell terminal:

```powershell
Set-Location "C:\Users\shdeshpande\OneDrive - Microsoft\Documents\Learning\PetStore"
Set-Location backend
.\.venv\Scripts\python.exe -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

- Health response: **http://127.0.0.1:8000/health**
- Interactive API documentation: **http://127.0.0.1:8000/docs**
- Machine-readable API schema: **http://127.0.0.1:8000/openapi.json**

Expected health response:

```json
{"status":"ok","service":"pet-store-api"}
```

The servers listen on your computer's loopback address, not the local network. There is no database connection to check; this endpoint only confirms that the API can respond.

Use **Ctrl+C** in each terminal to stop a server you started there. If Copilot started the servers in the background, ask Copilot to stop those specific project servers.

If a port is already occupied, do not stop an unfamiliar process. If Next.js selects a different port, use the URL printed in its terminal. The backend URLs above assume port 8000.

### Restore dependencies on a fresh checkout

These commands are not needed again for the initial setup. Run them from the project root when restoring a fresh checkout:

```powershell
Set-Location frontend
npm ci
Set-Location ..\backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
```

Calling the virtual environment's Python directly avoids PowerShell activation-policy changes. It also makes clear which Python environment runs the backend.

## Lesson 0: understand a request and response

### The frontend

1. Your browser sends an HTTP request to Next.js on port 3000.
2. Next.js returns the catalog page as HTML, with the resources needed to display it.
3. Your browser displays the headings, text, and links.

The page is defined in [frontend/src/app/page.tsx](./frontend/src/app/page.tsx).
The shared HTML layout and page metadata are in [frontend/src/app/layout.tsx](./frontend/src/app/layout.tsx).

### The backend

1. Open the health URL listed above.
2. The browser makes a separate HTTP `GET` request to FastAPI on port 8000.
3. FastAPI runs the `health` function.
4. It returns a **200 OK** HTTP response containing **JSON**, a structured data format.

The endpoint is defined in [backend/main.py](./backend/main.py).
`@app.get("/health")` connects a URL and HTTP method to the Python function.
`HealthResponse` specifies the response shape; `status` must be `"ok"`.

The catalog does not fetch the backend yet. Later, the frontend will request catalog JSON and turn it into pet cards.

### Git and environment variables

**Git** records versions of source files. Initializing a repository does not save a commit or upload anything to GitHub. From the project root, try:

```powershell
git status
```

**Environment variables** are settings supplied outside application code, such as a database URL or API key. We do not need any application secrets in this milestone. Later, we will document required variables and keep actual secret values out of Git.

[.gitignore](./.gitignore) excludes local environments, dependencies, build outputs, and `.env` files. An ignore file is not a substitute for checking what you commit.

## Milestone 0 exercise (optional review)

1. In [the catalog page](./frontend/src/app/page.tsx), change the heading to `Welcome to my Pet Store`.
2. Save it and check the frontend. The development server should show the change without a manual restart.
3. In [the backend](./backend/main.py), change the returned `service` value to `my-pet-store-api`. Keep `status="ok"`.
4. Refresh the health endpoint. Uvicorn's reload mode should show the new JSON.
5. Update the expected service value in [the test](./backend/test_main.py) and run it.
6. Explain in your own words: why does one URL display a page while the other displays JSON?

The heading exercise changes visible UI. The service-name exercise changes API data. Neither adds real store functionality yet.

## Lesson 1: data becomes UI

### Explore the catalog

1. Open the frontend. You should see Milo, Luna, Coco, and Bruno.
2. Select **Dog** to see two profiles, then **Cat** to see one.
3. Select **Bird** to see the empty state. There are deliberately no bird profiles yet.
4. Choose **Show all species** to reset the filter.
5. Open **Meet Milo** to see an available sample profile.
6. Open Luna or Bruno to see why a reserved or sold pet is unavailable.
7. Open `http://127.0.0.1:3000/pets/missing-pet` to see the missing-profile page.

There are no purchase buttons. "Available" is only synthetic inventory data, not permission to make a real purchase. Filters currently reset when you return to or reload the catalog.

### Key concepts

- **Type:** [pets.ts](./frontend/src/lib/pets.ts) defines the shape of a `Pet`. TypeScript catches missing fields and unsupported species or availability values.
- **Data:** the `pets` array contains our fictional records. Each record has a unique ID, descriptive fields, an INR sample price, and availability.
- **Component:** [PetCatalog](./frontend/src/app/pet-catalog.tsx) is a reusable React function that describes part of the interface.
- **State:** `useState` remembers the currently selected species. Changing it causes React to update the visible UI.
- **Filtering:** `filter` selects matching records without changing the original array.
- **Rendering lists:** `map` turns each matching record into a card. `key={pet.id}` gives React a stable identity for each card.
- **Props:** values passed into a component, such as `href` on `Link` or `width` on `Image`, configure what it does.
- **Routing:** [pets/[id]/page.tsx](./frontend/src/app/pets/[id]/page.tsx) handles URLs like `/pets/pet-001`. It looks up the ID and displays that pet, or calls `notFound()` for an unknown ID.
- **Client/server boundary:** `"use client"` enables interactive state in the catalog. Detail pages look up local data on the Next.js server; FastAPI is not involved yet.
- **Styling:** [page.module.css](./frontend/src/app/page.module.css) scopes styles to these components, and CSS Grid adjusts the card layout to the available width.

Known profiles are prerendered using `generateStaticParams`. The detail route opts out of instant navigation with `instant = false` so unknown IDs can be resolved before rendering, without adding streaming/Suspense complexity to this lesson.

### Your Milestone 1 exercise

1. Add a fictional bird to the `pets` array in [pets.ts](./frontend/src/lib/pets.ts). Use a new unique ID such as `pet-005`, species `"Bird"`, and all the fields required by `Pet`.
2. Save and filter by **Bird**. Verify that the empty state becomes a card and that its detail link works.
3. Set that bird's availability to `"Reserved"` and check its card and detail message.
4. To add an entirely new species filter, extend `speciesOptions` in the same file and add a matching fictional pet. The dropdown is generated from that list, so no UI edit is needed.
5. Run lint and build using the commands below.

Explain in your own words: what is the difference between the original `pets` array, the filtered `visiblePets` array, and the cards displayed on screen?

This structured dataset is also the foundation of later AI features. First we learn reliable ordinary filtering; semantic search comes much later.

## Verification commands

From the project root, check the frontend:

```powershell
Set-Location frontend
npm run lint
npm run build
```

The build also checks TypeScript. Run the build when the frontend development server is stopped to avoid sharing generated output.

In another terminal, check the backend:

```powershell
Set-Location backend
.\.venv\Scripts\python.exe -m unittest -v
.\.venv\Scripts\python.exe -m pip check
```

With the backend running, make a request from PowerShell:

```powershell
Invoke-RestMethod http://127.0.0.1:8000/health
```

Milestone 0 verification passed: frontend lint and production build, backend test and dependency check, HTTP responses for both apps and API docs, and browser navigation to the health link.

Milestone 1 verification passed: frontend lint, TypeScript checking, and production build; browser checks for species filtering (including keyboard selection), no-match/reset behavior, all four detail pages, available/reserved/sold messages, and HTTP 404 for an unknown pet. Catalog and detail layouts were checked for horizontal overflow at 320, 390, and 1280 pixels. These browser checks were run interactively, not added as a new test-runner dependency.

The installed Starlette version emits a non-failing deprecation warning about the test client's use of `httpx`. The health test passes; this is not an application runtime error.

## Next step

Finish the Milestone 1 exercise first. Then we will build **Milestone 2: PostgreSQL storage and a real catalog API**, replacing the frontend's local sample-data access.

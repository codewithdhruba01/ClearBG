# ClearBG - AI Background Removal Tool

![ClearBG Cover](client/public/og/project.png)

**ClearBG** is a highly-focused web application that does one thing exceptionally well: instantly removing the background from any image with AI precision. You simply upload a photo, and the app detects the main subject, strips away the background, and delivers a clean, transparent cutout ready for use—100% locally in your browser.

**How ClearBG stands out from other platforms:**
While many background removal tools restrict basic functionality behind paywalls or clutter the UI with intrusive ads, **ClearBG** offers a premium, distraction-free experience with unique technical advantages:

- **Free & Open Source**: No hidden fees, no subscriptions, and no paywalls. ClearBG is entirely free and open-source, allowing anyone to use it or deploy their own instance.
- **No Login Required**: Jump straight into the action. There's no need to create an account, hand over your email, or jump through hoops just to remove a background.
- **Unrestricted High-Quality Downloads**: While most commercial tools charge a premium for HD or full-resolution exports, ClearBG lets you download your transparent PNGs in High Quality completely free.
- **Zero-Latency Quality Scaling**: Unlike standard tools that re-process the image on the server every time you change download settings, ClearBG leverages the client-side **HTML5 Canvas API**. You can dynamically switch export quality (`Low`, `Medium`, `High`) or apply a solid background color instantly without extra network requests.
- **100% Client-Side Processing**: Your images never leave your device. All AI processing happens locally in your browser using WebAssembly, ensuring absolute privacy.

## Key Features

- **On-Device AI Background Removal**: Automatically detect and precisely remove image backgrounds using `@imgly/background-removal` running completely in the browser via WebAssembly—with automatic fallback from `isnet_fp16` to `isnet_quint8` (CPU) if needed.
- **Interactive Comparison Slider**: A responsive before/after slider (`ComparisonSlider`) that lets users compare the original and processed images seamlessly via mouse or touch.
- **Custom Background Color Picker**: Preview and export your cutout with a `Transparent` checkerboard or solid background colors (`#000000`, `#ffffff`, `#3b82f6`, `#FFEB3B`).
- **Dynamic Download Quality**: Choose between `Low` (0.25×), `Medium` (0.5×), and `High` (1×) export resolutions. The app composites and scales the PNG on the client-side via HTML5 `<canvas>` before downloading.
- **Premium Glassmorphic UI**: Built with Tailwind CSS v4 and Framer Motion, featuring smooth transitions, micro-interactions, and a frosted-glass aesthetic.
- **Robust Error Handling & Validation**: Client and server-side validation for supported file types (`PNG`, `JPG`, `WEBP`) and file size (`< 10MB`).

## How the App Works

ClearBG runs its core AI pipeline entirely inside the user's browser:

1. **Navigation & Routing (`App.tsx`)**:
   - `/` (`Home`): Landing page with `Hero` and `HowItWorks` sections.
   - `/remove` (`RemoveBg`): Interactive background removal workspace.
2. **Upload & Validation (`UploadZone.tsx`)**:
   - Users drag-and-drop or select an image file.
   - The client validates that the file is `image/jpeg`, `image/png`, or `image/webp` and under `10MB`.
3. **Client-Side Pre-processing (`useBackgroundRemoval.ts`)**:
   - Creates a local `ObjectURL` to display the original image immediately.
   - Resizes images larger than `1080px` on an offscreen HTML5 `<canvas>` (preserving aspect ratio) to keep browser inference fast and memory-efficient.
4. **On-Device AI Inference (`@imgly/background-removal`)**:
   - Runs background segmentation locally via WebAssembly using the `isnet_fp16` model.
   - If the primary pass fails (e.g., due to hardware/WebGL constraints), it automatically falls back to the lighter `isnet_quint8` model on `cpu`.
   - Produces a transparent PNG `Blob` and exposes it as an `ObjectURL`.
5. **Preview, Customize & Export (`ComparisonSlider.tsx` & `ResultActions.tsx`)**:
   - Displays an interactive before/after comparison slider.
   - Users can pick a background color (`transparent` or solid hex) and select export quality (`low`, `medium`, `high`).
   - On download, an HTML5 `<canvas>` composites the chosen background color and scales the image (`0.25x`, `0.5x`, or `1x`) before exporting as `clearbg-<transparent|colored>-<quality>.png`.

## Architecture

ClearBG is organized as a monorepo with a **client-first WebAssembly architecture** and an **optional/legacy Express backend**.

```mermaid
flowchart TD
    User["User (Browser)"] --> Router["React Router (/, /remove)"]
    Router --> Upload["UploadZone (Validate PNG/JPG/WEBP < 10MB)"]
    Upload --> Resize["Offscreen Canvas Resize (max 1080px)"]
    Resize --> WASM["@imgly/background-removal (WASM)"]
    WASM -->|"Primary"| FP16["isnet_fp16 Model"]
    FP16 -->|"On Failure Fallback"| QUINT8["isnet_quint8 Model (CPU)"]
    FP16 --> Result["Transparent PNG Blob"]
    QUINT8 --> Result
    Result --> Slider["ComparisonSlider (Before / After)"]
    Result --> Actions["ResultActions (BG Color + Quality Scale via Canvas)"]
    Actions --> Download["Download PNG"]

    subgraph Optional_Legacy_Server ["Optional / Legacy Backend (server/)"]
        API["POST /api/remove-background"] --> Multer["Multer (temp/ upload & validation)"]
        Multer --> Controller["backgroundRemovalController"]
        Controller --> Service["BackgroundRemovalService (MockProvider)"]
    end
```

## Tech Stack

### Frontend

- **React 19** & **TypeScript**: Component-based UI with strict static typing.
- **Vite 8**: Fast development server and production bundler.
- **React Router v7 (`react-router-dom`)**: Client-side routing between `/` and `/remove`.
- **Tailwind CSS v4 (`@tailwindcss/vite`)**: Utility-first styling with dark/light mode support.
- **Framer Motion**: Smooth UI transitions and layout-shared animations.
- **`@imgly/background-removal`**: On-device AI background segmentation via WebAssembly.
- **HTML5 Canvas API**: Client-side pre-processing resize, background color compositing, and quality scaling.
- **Custom SVGs & Lucide React**: Bespoke SVG iconography paired with Lucide icons.

### Backend (Optional / Legacy)

- **Node.js & Express**: REST API server.
- **TypeScript & `tsx`**: Type-safe backend with hot-reload dev execution.
- **Multer**: `multipart/form-data` file upload handling with size and MIME validation.
- **CORS & dotenv**: Cross-origin configuration and environment variable management.
- **Axios & `@imgly/background-removal-node`**: Included for server-side extension/integration (the active `BackgroundRemovalService` currently uses a `MockProvider` placeholder since processing is handled client-side).

## Prerequisites

- Node.js (v18+ recommended; CI runs on v20.x)
- npm

## Installation & Setup

1. **Clone the repository** and navigate to the root directory.

2. **Setup the Backend Server** (optional if only running the client-side app):

   ```bash
   cd server
   npm install
   ```

3. **Configure Environment Variables**:
   In the `server` directory, create a `.env` file based on `.env.example`:

   ```bash
   cp .env.example .env
   ```

   ```env
   BACKGROUND_REMOVAL_API_KEY=
   PORT=5000
   ```

4. **Setup the Frontend**:

   ```bash
   cd ../client
   npm install
   ```

## Development

You can run the frontend standalone (since AI processing is client-side), or run both frontend and backend in two terminal windows.

**Terminal 1 (Backend - Optional)**:

```bash
cd server
npm run dev
```

_Runs the Express server with `tsx watch` on port `5000`._

**Terminal 2 (Frontend)**:

```bash
cd client
npm run dev
```

_Runs the Vite development server on `http://localhost:5173`._

## Available Scripts

### Client (`client/`)

- `npm run dev` — Start Vite development server
- `npm run build` — Type-check (`tsc -b`) and build for production
- `npm run lint` — Run ESLint
- `npm run format` — Format code with Prettier
- `npm run preview` — Preview production build locally

### Server (`server/`)

- `npm run dev` — Start Express server in watch mode (`tsx watch src/server.ts`)
- `npm run build` — Compile TypeScript to `dist/`
- `npm start` — Run compiled server (`node dist/server.js`)
- `npm run lint` — Run ESLint
- `npm run format` — Format code with Prettier

## Production Build & Deployment

### Frontend (Vercel Ready)

`client/vercel.json` is preconfigured with SPA rewrites so all routes resolve to `/index.html`.

```bash
cd client
npm run build
```

### Backend

```bash
cd server
npm run build
npm start
```

## CI/CD

GitHub Actions (`.github/workflows/ci.yml`) automatically runs on every push and pull request to `main` using Node.js `20.x`:

- Installs dependencies (`npm ci`), lints (`npm run lint`), and builds (`npm run build`) for both `server/` and `client/`.

## API Documentation

> **Note**: Core AI processing runs client-side in the browser. These backend routes are maintained for legacy support and server-side testing.

### `GET /health`

Returns server health status.

```json
{
  "status": "ok"
}
```

### `POST /api/remove-background`

Accepts a `multipart/form-data` request with an image file.

**Request**:

- `image`: The image file (`PNG`, `JPG`, `WEBP`). Max size: `10MB`.

**Success Response** (`200`):

```json
{
  "success": true,
  "image": "data:image/png;base64,..."
}
```

**Error Response** (`400` / `500`):

```json
{
  "success": false,
  "message": "Error message description"
}
```

## Security Considerations

- **CORS**: Configure CORS in `server/src/app.ts` to allow only specific origins in production.
- **Rate Limiting**: Can be added to the Express server using `express-rate-limit` if exposing the API publicly.
- **No API Keys Required**: Running AI models directly in the browser via WebAssembly eliminates the need to expose or manage third-party API keys on the client.
- **File Validation & Cleanup**: Files are validated for size (`< 10MB`) and MIME type (`image/jpeg`, `image/png`, `image/webp`) on both client and server. Temporary server uploads in `server/temp/` are deleted immediately after processing or on error.

## Reflections & Learnings

Building **ClearBG** was an exercise in balancing aesthetic design with high-performance utility. Some key takeaways from the development process include:

- **Client-Side Image Manipulation**: Implementing dynamic download quality and background color compositing required deep diving into the HTML5 Canvas API, eliminating the need for extra server round-trips.
- **State-Driven UI & Animations**: Integrating `framer-motion` for complex UI states (like the layout-shared active pill in the quality selector) elevated the user experience from a standard web app to a native-feeling application.
- **Iconography & Theming**: Moving away from generic icon libraries to custom SVG components highlighted the importance of accessible, theme-aware design—ensuring paths inherit `currentColor` properly across Dark and Light modes.
- **WebAssembly for AI**: Migrating from server-side API processing to local on-device AI using `@imgly/background-removal` removed server costs, API rate limits, and network latency, providing an instant and completely private user experience.

**Developed by** - [codewithdhruba](https://codewithdhruba.in/)

# Digital Portfolio - Salim Saay

A component-based digital portfolio built with React, TypeScript, Vite, and Redux Toolkit.

This project presents academic profile, publications, projects, media, and an interactive post feed with optional backend support.

## Live Site
- GitHub Pages: https://saaysalim.github.io/Salim-Saay/

## Project Goals
- Present a professional and academic profile in a modern web UI.
- Keep content modular using reusable React components.
- Support both static hosting and richer local mode with a Node.js API.
- Maintain a clean structure that can grow over time.

## Tech Stack
- Frontend: React 18, TypeScript, Vite 6
- State management: Redux Toolkit, React Redux
- UI primitives: Radix UI + utility UI components
- Styling: utility-first class approach with shared global styles
- Icons: Lucide React
- Optional backend: Node.js + Express (JSON-file persistence)

## Features
- Multi-section portfolio navigation (single-page app behavior)
- About, Education, Projects, Publications, Contact, Gallery, Video Gallery sections
- Post feed with likes, comments, image support, and local fallback
- Simple auth flow for posting when backend is running
- Responsive header navigation with mobile menu

## Component-Based Architecture
The app is built around isolated feature components composed by a single root container.

- App shell:
  - Header (navigation)
  - Main content (page-level feature component rendered by current route state)
  - Footer
- Feature components:
  - About, Projects, Contact, Education, Publications, Gallery, VideoGallery, Blog, PostFeed
- Shared UI layer:
  - Reusable primitives from src/components/ui (card, button, dialog, input, etc.)
- State layer:
  - Redux store with auth and posts slices

A detailed architecture document is available at:
- ARCHITECTURE.md

## Folder Structure

```text
.
|-- src/
|   |-- App.tsx
|   |-- main.tsx
|   |-- components/
|   |   |-- Header.tsx
|   |   |-- Footer.tsx
|   |   |-- About.tsx
|   |   |-- Projects.tsx
|   |   |-- Contact.tsx
|   |   |-- Education.tsx
|   |   |-- Publications.tsx
|   |   |-- Gallery.tsx
|   |   |-- VideoGallery.tsx
|   |   |-- Blog.tsx
|   |   |-- PostFeed.tsx
|   |   |-- ui/
|   |   `-- figma/
|   |-- store/
|   |   |-- store.ts
|   |   |-- postsSlice.ts
|   |   `-- authSlice.ts
|   |-- styles/
|   `-- assets/
|-- server/
|   |-- index.js
|   |-- posts.json
|   |-- users.json
|   `-- sessions.json
|-- build/
|-- vite.config.ts
`-- package.json
```

## Local Development

### 1) Install frontend dependencies

```powershell
npm install
```

### 2) Run frontend (Vite)

```powershell
npm run dev
```

By default, Vite is configured to run on port 3000.

### 3) Build frontend

```powershell
npm run build
```

Output is generated in build/.

## Optional Backend (Post Feed API)
The frontend can run without the backend, but PostFeed gets full functionality when server is running.

### Start backend

```powershell
cd server
npm install
npm start
```

Server runs on http://localhost:5000.

### API Endpoints
- GET /posts
- POST /posts
- DELETE /posts/:id
- POST /posts/:id/comments
- POST /posts/:id/likes
- POST /auth/register
- POST /auth/login

## Deployment to GitHub Pages

This project is configured for GitHub Pages with:
- Vite base path: /Salim-Saay/
- Build output folder: build/

### Quick Deploy

```powershell
npm run deploy
```

This command:
1. Builds the project (`npm run build`)
2. Pushes the `build/` folder to the `gh-pages` branch
3. GitHub Pages automatically serves the site

Your portfolio is live at: **https://saaysalim.github.io/Salim-Saay/**

### Complete GitHub Pages Setup Guide

#### Step 1: Initial Setup & Repository Configuration

1. Create/update your GitHub repository
2. Set repository to **Public** (required for free GitHub Pages)
3. Clone to your local machine:
   ```bash
   git clone https://github.com/username/repository-name.git
   cd repository-name
   ```

#### Step 2: Configure package.json for GitHub Pages

Ensure your `package.json` has these fields:

```json
{
  "name": "my-portfolio",
  "private": true,
  "version": "0.0.1",
  "type": "module",
  "homepage": "https://saaysalim.github.io/Salim-Saay",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "predeploy": "npm run build",
    "deploy": "node ./scripts/publish-ghpages.js",
    "preview": "vite preview"
  },
  "devDependencies": {
    "gh-pages": "^6.1.1"
  }
}
```

**Key Points:**
- **homepage**: Must match your GitHub Pages URL
  - Personal site: `"https://username.github.io"`
  - Project: `"https://username.github.io/repository-name"`
- **gh-pages**: Required for deployment (install with `npm install --save-dev gh-pages`)

#### Step 3: Vite Configuration

Your `vite.config.ts` must specify the correct base path:

```typescript
export default defineConfig({
  base: '/Salim-Saay/',  // Match your repository name
  // ... rest of config
})
```

#### Step 4: Create Deployment Script

Create `scripts/publish-ghpages.js`:

```javascript
import ghpages from 'gh-pages'

ghpages.publish('build', (err) => {
  if (err) {
    console.error('Deployment failed:', err)
    process.exit(1)
  } else {
    console.log('✅ Successfully deployed to GitHub Pages!')
  }
})
```

#### Step 5: Install Dependencies

```bash
npm install
npm install --save-dev gh-pages
```

#### Step 6: Build Locally

Verify your build works:

```bash
npm run build
```

Check that `build/` folder is created with output files.

#### Step 7: Push Code to GitHub

Commit and push your changes:

```bash
git add .
git commit -m "Setup GitHub Pages deployment"
git push origin main
```

#### Step 8: Configure GitHub Pages Settings

1. Go to your GitHub repository
2. Click **Settings** → **Pages**
3. Under "Source":
   - **Branch**: Select `gh-pages`
   - **Folder**: Select `/ (root)`
4. Click **Save**

GitHub automatically creates the `gh-pages` branch when you first deploy.

#### Step 9: Build and Deploy

Run the deployment command:

```bash
npm run deploy
```

This:
1. Runs `npm run build` → creates optimized files in `build/`
2. Runs `publish-ghpages.js` → pushes `build/` to `gh-pages` branch
3. GitHub Pages serves your site within 1-2 minutes

#### Step 10: Verify Deployment

1. Wait 1-2 minutes for GitHub to process
2. Go to **Settings** → **Pages**
3. You'll see: "✅ Your site is live at: `https://saaysalim.github.io/Salim-Saay`"
4. Click the link to view your live portfolio

### Commands Reference

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start local development server on http://localhost:5173 |
| `npm run build` | Build for production (creates `build/` folder) |
| `npm run deploy` | Build + deploy to GitHub Pages |
| `npm run preview` | Preview production build locally |

### Troubleshooting Deployment

| Issue | Solution |
|-------|----------|
| Site shows 404 | Verify `homepage` in package.json matches your GitHub Pages URL |
| Blank page | Check `base` in `vite.config.ts` matches repository name `/Salim-Saay/` |
| Deployment fails | Ensure `gh-pages` is installed: `npm install --save-dev gh-pages` |
| Changes not showing | Clear browser cache (Ctrl+Shift+Delete) or wait 5 minutes |
| `gh-pages` branch missing | Run `npm run deploy` once to create it |

### Workflow Summary

**For development:**
1. Make changes locally
2. Run `npm run dev` to verify
3. Test thoroughly

**For deployment:**
1. Commit: `git add . && git commit -m "message"`
2. Push: `git push origin main`
3. Deploy: `npm run deploy`
4. Verify at: https://saaysalim.github.io/Salim-Saay/

Deployment references:
- README-DEPLOY.md
- DEPLOY_TO_GITHUB_PAGES.md

## Known Notes
- If backend is unavailable, PostFeed falls back to localStorage.
- Current backend auth and persistence are for development/demo use only.

## Recommended Next Improvements
- Add a client-side router for URL-based navigation.
- Move static content into structured JSON or CMS source.
- Add automated tests for PostFeed reducers and API behavior.
- Harden backend auth and password storage for production readiness.

## Author
Salim Saay

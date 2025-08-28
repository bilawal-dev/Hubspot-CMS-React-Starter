# HubSpot CMS React Starter (React + Tailwind CSS v4)

A minimal, production-ready starter to build React-powered modules for HubSpot CMS. Generated with `hs create react-app my-cms-react-app`, preconfigured with Tailwind CSS v4 and a webpack pipeline that builds to `dist/` and uploads to your HubSpot Design Manager.

### What you get
- React 17 + webpack 5 build (outputs `main.js` and `main.css`)
- Tailwind CSS v4 via PostCSS (`@tailwindcss/postcss`)
- HubSpot CMS module scaffold in `src/modules/app.module`
- Optional auto-upload during development via the HubSpot webpack plugin
- Simple example UI in `src/App.jsx`

## Quick start

Prerequisites
- Node.js 18+ and npm (or Yarn)
- HubSpot CLI installed globally: `npm i -g @hubspot/cli`
- Access to a HubSpot portal (Dev/Test or Production)

1) Clone and enter the project
   ```bash
git clone <your-repo-url>
cd Hubspot-CMS-React-Starter
```

2) Install dependencies
   ```bash
   npm install
   ```

3) Configure HubSpot CLI and project portal
- Authenticate: `hs account auth`
- Set a default account: `hs account use <your-account-alias-or-id>`
- Create or edit a `hubspot.config.yml` at the repo root with your portal info. Example:
```yaml
defaultPortal: hubspot-cms-react-starter
portals:
  - name: hubspot-cms-react-starter
    portalId: YOUR_PORTAL_ID
    authType: personalaccesskey
    auth:
      tokenInfo:
        accessToken: YOUR_ACCESS_TOKEN
        expiresAt: 'YYYY-MM-DDTHH:MM:SS.sssZ'
    accountType: DEVELOPER_TEST
    personalAccessKey: YOUR_PERSONAL_ACCESS_KEY
    parentAccountId: YOUR_PARENT_ACCOUNT_ID
```

4) Start development
- Build only (watch):
```bash
npm run start:dev
```
- Watch and auto-upload to your portal (Design Manager):
   ```bash
npm run start:upload
```

5) Build production bundle
  ```bash
  npm run build
  ```

6) Upload to HubSpot Design Manager
  ```bash
  npm run upload
  ```

7) Use in HubSpot
- In Design Manager, look for the folder `hubspot-cms-react-starter` (default destination)
- Add the module at `modules/app.module` to any page/template
- Publish or Preview to see the React app render

## Scripts
The following scripts are available in `package.json`:

- `start:dev` — webpack watch (development build) to `dist/`
- `start:upload` — webpack watch + auto-upload to your portal
- `build` — clean build to `dist/` (production)
- `upload` — upload `dist/` to HubSpot
- `deploy` — production build + upload

Notes
- Upload scripts currently reference an example account alias (`sandboxEG`) and destination folder (`hubspot-cms-react-starter`). Update these to match your environment, or use the HubSpot CLI flags directly.

## Tailwind CSS v4
- Tailwind is enabled via PostCSS. See `postcss.config.js` and `src/index.css`.
- Global stylesheet entry:
```css
@import "tailwindcss";
```

## How it works

Build output
- Webpack compiles `src/index.js` to `dist/main.js` and extracts styles to `dist/main.css`.

Module packaging
- The module lives in `src/modules/app.module/` and is copied to `dist/modules/app.module/`.
- Assets are required by HubL in the module template:
```1:2:src/modules/app.module/module.html
  {{ require_css(get_asset_url('../../main.css')) }}
  {{ require_js(get_asset_url('../../main.js'), 'footer') }}
  ```
- The React app mounts for each module instance detected on the page:
```8:23:src/index.js
const targetModulesData = document.querySelectorAll(
  '.hubspot-cms-react-starter > script[type="application/json"]',
);
targetModulesData.forEach(({ dataset, textContent }) => {
  const root = document.getElementById(`App--${dataset.moduleInstance}`);
  return ReactDOM.render(
    <ErrorBoundary>
      <App
        portalId={dataset.portalId}
        moduleData={JSON.parse(textContent)}
        moduleInstance={dataset.moduleInstance}
      />
    </ErrorBoundary>,
    root,
  );
});
```

Destination folder in Design Manager
- By default, uploads go to the folder `hubspot-cms-react-starter`. You can change this in two places:
  - Webpack auto-upload plugin destination in `webpack.config.js`:
    - `dest: 'hubspot-cms-react-starter'`
  - Manual upload scripts in `package.json` (`hs upload ... dist hubspot-cms-react-starter`)

## Renaming the project
You can rename the folder and module label to fit your project.

Change these occurrences (search and replace):
- `hubspot-cms-react-starter` in `webpack.config.js` (upload destination)
- `hubspot-cms-react-starter` in `package.json` scripts (upload destination and any `--account` alias)
- Module label/icon in `src/modules/app.module/meta.json` (`label`, `icon`)
- CSS class in `src/modules/app.module/module.html` and mount selector in `src/index.js` if you want a different class name
- Optional: `name` in `package.json`

After renaming, rebuild and upload:
```bash
npm run build && npm run upload
```

## Project structure (high level)
```
Hubspot-CMS-React-Starter/
├─ src/
│  ├─ index.js, index.css
│  ├─ App.jsx
│  └─ modules/
│     └─ app.module/
│        ├─ module.html
│        ├─ meta.json
│        └─ fields.json
├─ dist/                      # built assets (created by webpack)
├─ webpack.config.js
├─ postcss.config.js
├─ hubspot.config.yml         # your portal config (create/edit this)
└─ package.json
```

## Troubleshooting
- Module renders but no styles:
  - Confirm `main.css` is present in your Design Manager folder
  - Ensure `postcss.config.js` includes `@tailwindcss/postcss`
- Folder uploads to the wrong place:
  - Update the destination in `webpack.config.js` and `package.json` upload scripts
- CLI authentication errors:
  - Re-run `hs account auth` and `hs account use <alias>`
  - Verify your `hubspot.config.yml` matches your portal

## Why this starter
- Mirrors the official `hs create react-app` output
- Adds Tailwind v4 wiring out of the box
- Keeps the module structure HubSpot expects for easy reuse across portals

## License
Apache-2.0

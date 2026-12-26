# Copilot instructions

## Project shape
- This is a legacy Angular 10 single-page application (TypeScript 3.9, RxJS 6, SCSS), not a modern standalone-component Angular app. Preserve the existing NgModule and `RouterModule.forChild` patterns; check compatibility before using newer Angular APIs.
- The root router in [src/app/app-routing.module.ts](../src/app/app-routing.module.ts) lazy-loads the admin (`/admin`), client area (`/areacliente`), and public blog (`/blog`). The `/` route renders the public landing page. Feature module ownership/declarations live beside each feature.
- The public landing page is split into sections/components in [src/app/public-site](../src/app/public-site). `PublicSiteService` coordinates section navigation, scrolling, and selected-therapy events between them; reuse `selectTherapy$`, `menuProtocols$`, and methods such as `navigateTo()` rather than duplicating this coordination.
- [src/app/shared-kernel/shared-kernel.module.ts](../src/app/shared-kernel/shared-kernel.module.ts) is the shared UI/toolkit boundary (forms, Bootstrap wrappers, directives, pipes, editor, HTTP, and status components). Reuse its exported pieces instead of duplicating shared primitives. Site-wide header/footer and related widgets are in `src/app/common-components`.

## Data and integration boundaries
- Therapy/category and package content is served from JSON in `src/assets/data` by `TherapyDataService` (`src/app/therapy/services/therapy-data.service.ts`). It caches categories/packages in service fields; packages are filtered by `visivel`. Keep JSON property names aligned with the interfaces in `src/app/therapy/models`.
- Patient, blog, and login data use the external REST API through feature services (`PatientService`, `PublicBlogService`, `AdminBlogService`, `AuthService`). The dev API is `https://localhost:5001/api/v1/`; production uses `https://massoterapiaapi.azurewebsites.net/api/v1/`. Keep API host and site/contact settings in both `src/environments/environment.ts` and `environment.prod.ts`; `angular.json` replaces the dev file for production builds.
- Keep HTTP calls in services and expose the existing RxJS `Observable` patterns to components (method names commonly end in `$`). Patient forms/list/detail models are distinct; inspect `src/app/patient/patient-data/models` before changing request or response shapes.
- Admin routes are protected by `AuthGuard`, but current authentication state is held only in memory by `AuthService`; do not assume it is persisted across reloads. The patient feature currently imports `AdminModule` to reuse scheduling UI, so check declarations/exports before moving that component.
- External integrations include the configured WhatsApp URL, Google Analytics page-view call in `AppComponent`, and AOS loaded globally by `angular.json`. Preserve these integration points when adjusting navigation or global scripts/styles.

## Local workflows
- Use the repository-pinned Node version, `16.14.2` (`package.json`), and the committed lockfile; install dependencies with `npm install` when needed.
- `npm start` runs `ng serve` at `http://localhost:4200/`; local API calls target `https://localhost:5001/api/v1/`, so the backend must be available for API-backed pages. Static therapy content can load without it.
- `npm run build` is the production build (`ng build --prod`). `npm test` runs Karma/Jasmine in Chrome in watch mode; use `npm test -- --watch=false` for a single run and ensure Chrome is installed. `npm run lint` runs the legacy TSLint checks.
- `npm run e2e` invokes the legacy Protractor setup; check `e2e/` and local browser/driver compatibility before relying on it.

## Project conventions
- Keep the UI and user-facing copy in Portuguese, matching the existing content and naming in the therapy/blog data.
- Components are NgModule-declared, generally organized by feature with colocated HTML/SCSS/spec files; component styles use SCSS. Global theme and third-party styles belong in `src/styles.scss` / `src/app/style` rather than being re-added per component.
- Follow the repository's TSLint rules in `tslint.json` (notably single quotes, semicolons, spaces, selector prefixes `app`, and 140-character line limit). This codebase has inconsistent historical formatting, so keep edits focused and consistent with the surrounding file.
- When changing routes, service contracts, or data models, trace both the feature module/component and its consumers; lazy-loaded module boundaries and JSON/API field names are part of the runtime contract.

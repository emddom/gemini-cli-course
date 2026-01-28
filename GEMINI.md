# Project Context: FoodSmash

## Project Overview
FoodSmash is a dummy Nuxt 3 application designed to demonstrate and teach the capabilities of the Gemini CLI. Ideally, it serves as a platform for users to discover and share unique food combinations.

**Key Technologies:**
*   **Framework:** Nuxt 3 (Vue 3)
*   **Language:** TypeScript
*   **Styling:** CSS (`app/assets/css/main.css`)
*   **Icons:** `lucide-vue-next`
*   **Testing:** Vitest, `@nuxt/test-utils`

## Architecture & Structure
The project follows a standard Nuxt 3 directory structure:
*   `app/`: Contains the main application source code.
    *   `app.vue`: Main application entry point.
    *   `pages/`: Application routes (e.g., `index.vue`, `create.vue`).
    *   `layouts/`: Layout components (`default.vue`).
    *   `assets/`: Static assets like CSS.
*   `test/`: Contains test files.
    *   `nuxt/`: Nuxt environment tests (integration/component tests).
*   `public/`: Static files served at the root (favicon, robots.txt).
*   `nuxt.config.ts`: Main Nuxt configuration file.

## Building and Running

### Prerequisites
*   Node.js (and npm)

### Key Commands
*   **Install Dependencies:**
    ```bash
    npm install
    ```
*   **Start Development Server:**
    ```bash
    npm run dev
    ```
    Access the app at `http://localhost:3000`.
*   **Run Tests:**
    ```bash
    npm run test
    ```
    Runs tests using Vitest.
*   **Build for Production:**
    ```bash
    npm run build
    ```

## Development Conventions

*   **Component Style:** Use Vue 3 Composition API with `<script setup lang="ts">`.
*   **Styling:** Global styles are defined in `app/assets/css/main.css` and imported in `nuxt.config.ts`.
*   **Testing:**
    *   Tests are located in the `test/` directory.
    *   `vitest.config.ts` is configured with two projects: one for unit tests (`node` environment) and one for Nuxt-specific tests (`nuxt` environment).
    *   Use `@nuxt/test-utils` for testing Nuxt components.


### Additional Coding Preferences

- Do not use semicolons for any JavaScript/TypeScript.
- Do not use Tailwind classes in component templates.
- Keep project dependencies minimal.
- Use relative imports and NOT a path alias.



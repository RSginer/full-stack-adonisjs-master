# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> Contexto base para copilotos de IA (Claude Code / Cursor) sobre este repo.

## Qué es este proyecto

Starter kit full-stack con autenticación por **access tokens**. Es el repo hilo
conductor del máster AI4Devs. Monorepo con dos apps independientes (sin workspaces
compartidos, cada una con su propio `package.json` y `node_modules`):

- `backend/` — API JSON en **AdonisJS 7** (TypeScript).
- `frontend/` — SPA en **React 19 + Vite**.

## Stack

| Capa | Tecnología |
|---|---|
| Backend framework | AdonisJS 7 (api starter kit) |
| ORM / DB | Lucid + SQLite (`better-sqlite3`) |
| Validación | VineJS |
| Auth | `@adonisjs/auth` · guard `api` (access tokens) |
| Frontend | React 19 + TypeScript + Vite |
| Routing FE | React Router |
| Estilos | Tailwind CSS v4 + shadcn/ui |
| Testing backend | Japa (`@japa/api-client`, `@japa/assert`, `@japa/plugin-adonisjs`) |
| SDD | OpenSpec (`/opsx:*`) |

## Comandos

### Backend (`cd backend`)
- `npm run dev` — servidor con HMR en `http://localhost:3333`
- `npm run test` — suite Japa (bootstrap en `tests/bootstrap.ts`)
- `npm run migration:run` — aplica migraciones
- `npm run migration:fresh` — recrea la BD desde cero
- `npm run typecheck` — `tsc --noEmit`
- `node ace list:routes` — inspecciona el árbol de rutas

### Frontend (`cd frontend`)
- `npm run dev` — Vite dev server en `http://localhost:5173`
- `npm run build` — build de producción
- `npm run typecheck` — `tsc --noEmit`

## Arquitectura backend

Todas las rutas viven bajo `/api/v1` (`backend/start/routes.ts`), que solo cablea
controllers — sin lógica de negocio:

- Públicas: `GET /health`, `POST /account/register`, `POST /account/login`
- Protegidas con `middleware.auth()`: `POST /account/logout`, `GET /account/profile`,
  `GET /users`, `GET /users/:id`

Pipeline de middleware (`backend/start/kernel.ts`): container bindings → force JSON
→ CORS → body parser → auth initialization. `ForceJsonResponseMiddleware` fuerza
`Accept: application/json` para que los errores del framework salgan siempre como
JSON (clave para una API pura, sin vistas).

Modelo único `User` (`backend/app/models/user.ts`) con mixin `AuthFinder` y
`DbAccessTokensProvider` (tokens `oat_*`, expiran a 30 días, tabla
`auth_access_tokens`). El guard `api` (`backend/config/auth.ts`) es solo de tokens;
el login valida credenciales en el controller y emite el token manualmente, no hay
grant de password en el guard.

## Convenciones del backend

- Lógica **en controllers**, no en el archivo de rutas (`start/routes.ts` solo cablea).
- Validación de input **siempre** con un validator de VineJS (`app/validators/`).
- Serialización de salida **siempre** vía `UserTransformer` (`app/transformers/`),
  nunca devolviendo el modelo crudo (el `password` se excluye, pero el contrato
  de salida vive en un único sitio).
- Rutas bajo prefijo `/api/v1`. Las protegidas usan `middleware.auth()`.
- Imports con subpath imports (`#controllers/*`, `#models/*`, …), no rutas relativas.

## Arquitectura frontend

`App.tsx` define las rutas con `BrowserRouter`: `/` redirige a `/dashboard`;
`/login` y `/signup` son públicas; `/dashboard` está envuelta en `ProtectedRoute`
(`frontend/src/components/`), que redirige a `/login` si `authService.isAuthenticated()`
es falso.

`frontend/src/services/authService.ts` es la única puerta a la API: wrapper sobre
`fetch` que inyecta el header `Authorization` y persiste token + usuario en
`localStorage`. Expone `signup`, `login`, `logout`, `fetchProfile`, `getToken`,
`isAuthenticated`. No hay contexto de React para auth — los componentes consultan
el servicio directamente.

Tipos compartidos de auth en `frontend/src/types/auth.ts`. `lib/utils.ts` define
`cn()` (clsx + tailwind-merge) usado por los componentes shadcn/ui.

## OpenSpec

Flujo spec-driven con los slash commands `/opsx:propose`, `/opsx:apply`,
`/opsx:archive`. La configuración vive en `openspec/config.yaml`.

## No hacer

- No metas lógica de negocio en `start/routes.ts`.
- No devuelvas modelos Lucid directamente en las respuestas.
- No commitees `.env` ni `backend/tmp/db.sqlite3`.

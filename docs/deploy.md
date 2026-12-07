# Guía de Despliegue Reproducible — JunaMap (`v1.0.0`)

Este documento permite levantar **JunaMap** desde un entorno limpio, incluyendo base de datos en Supabase, ejecución local con Node.js, contenedor Docker y despliegue en Vercel.

---

## 1. Entorno objetivo y dependencias fijadas

- **Runtime:** Node.js `>= 20.0.0` (CI validado en Node `20`).
- **Frontend:** React `19.2.8`, Vite `8.2.2`, Leaflet `1.9.4`, `react-leaflet` `5.0.0`, Tailwind CSS `4.3.3`, `@supabase/supabase-js` `2.119.0`.
- **Pruebas y análisis:** Vitest `5.1.0`, ESLint `10.9.0`.
- **Contenedor:** `node:20-alpine` (build) + `nginx:alpine` (servidor estático en puerto `80`, mapeado a `8080` en `docker-compose.yml`).
- **Backend / Persistencia:** Supabase (PostgreSQL + Supabase Auth + Row Level Security).
- **Versiones exactas bloqueadas:** ver [package.json](../package.json) y [package-lock.json](../package-lock.json).

---

## 2. Variables de entorno (públicas vs. secretos)

| Variable | Tipo | Uso | Ubicación |
| :--- | :--- | :--- | :--- |
| `VITE_SUPABASE_URL` | Pública (cliente) | URL base del proyecto Supabase. | `.env` / Vercel Env Vars |
| `VITE_SUPABASE_ANON_KEY` | Pública (cliente) | Clave anónima (*publishable*) controlada por políticas RLS. | `.env` / Vercel Env Vars |
| `SUPABASE_SERVICE_ROLE_KEY` | **Secreto** | **No utilizada** en frontend ni almacenada en el repositorio. | Solo panel privado de Supabase |
| Contraseña cuenta `webjunamap@gmail.com` | **Secreto** | Credencial del moderador en Supabase Auth. | Inyección manual en login; nunca en código |

---

## 3. Inicialización de Base de Datos (Supabase)

Si se despliega sobre una instancia nueva de Supabase, ejecutar los scripts de `sql/` en el **SQL Editor** en el siguiente orden exacto:

1. `sql/esquema_incremento_2.sql` — Crea tablas (`usuarios`, `categorias`, `productos`, `locales`, `locales_productos`, `verificar_locales`, `reportes_locales`), vista `vista_locales_mapa` y políticas RLS base.
2. `sql/proteger_actualizacion_locales.sql` — Agrega política `RESTRICTIVE` que limita `UPDATE` sobre `public.locales` exclusivamente al moderador autenticado (`webjunamap@gmail.com`).
3. `sql/permisos_reportes_moderacion.sql` — Otorga `SELECT` y `UPDATE` sobre `public.reportes_locales` al moderador autenticado.
4. `sql/auditar_retiros_locales.sql` — Crea la función y el trigger `auditar_retiro_local` para registrar automáticamente los retiros en `verificar_locales`.

### Configuración adicional en panel de Supabase Auth
- Crear usuario de moderación en **Authentication → Users** (`webjunamap@gmail.com`).
- En **Authentication → URL Configuration → Redirect URLs**, autorizar las URLs de recuperación de contraseña:
  - Desarrollo local: `https://localhost:5173/?reset=true`
  - Producción (Vercel): `https://<tu-dominio>.vercel.app/?reset=true`

---

## 4. Despliegue local desde cero (Node.js)

```bash
# 1. Clonar repositorio y ubicarse en la versión liberada
git clone https://github.com/lasr2016/Junamap.git
cd Junamap
git checkout v1.0.0

# 2. Configurar variables de entorno
cp .env.example .env

# 3. Instalar dependencias exactas del lockfile
npm ci

# 4. Verificar calidad antes de ejecutar
npm run lint
npm test
npm run build

# 5. Iniciar servidor local
npm run dev
```

**Comprobación esperada:**
- `npm run lint` finaliza con código de salida `0`.
- `npm test` muestra `6 passed (6)`.
- `npm run build` genera `dist/` sin errores.
- Al abrir `https://localhost:5173/`, el mapa renderiza pines de Talca sin errores en consola.

---

## 5. Despliegue contenerizado (Docker Compose)

> **Importante:** Vite inyecta las variables `VITE_*` en tiempo de compilación (`npm run build`). Asegúrate de haber ejecutado `cp .env.example .env` **antes** de construir la imagen para que el contenedor conecte a Supabase en vivo (de lo contrario operará en modo respaldo `locales.json`).

```bash
cp .env.example .env
docker compose up -d --build
```

**Comprobación:**
- `docker ps` muestra el contenedor `junamap-app` en estado `Up`.
- Abrir `http://localhost:8080` y confirmar carga del mapa y catálogo.
- Detener con `docker compose down`.

---

## 6. Despliegue en Vercel (Entorno público de demostración)

1. Conectar el repositorio GitHub en Vercel apuntando a la rama `main` (o tag `v1.0.0`).
2. Configurar:
   - **Framework Preset:** Vite
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
3. Definir `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY` en *Settings → Environment Variables*.
4. Ejecutar el deploy y verificar la prueba de humo (carga del mapa, filtro por producto, envío de postulación de prueba y acceso a `/admin`).

# JunaMap (`v1.0.0`)

Aplicación web responsiva diseñada bajo un enfoque *mobile-first* que permite a estudiantes de educación superior en **Talca** localizar de manera rápida, confiable y verificada comercios que aceptan la beca **BAES (Junaeb)**, además de habilitar postulaciones comunitarias, reportes de errores y un panel de moderación autenticado con auditoría.

---

## Características principales

- **Mapa interactivo georreferenciado (Leaflet + OpenStreetMap):** pines diferenciados por categoría (*Almuerzo, Cafetería, Minimarket, Panadería*), cálculo de distancia Haversine 100% en cliente (las coordenadas GPS nunca se envían al servidor) y respaldo neutral en Plaza de Armas de Talca cuando no hay permisos de GPS.
- **Búsqueda y filtros rápidos:** buscador insensible a mayúsculas y tildes, chips de categoría, filtro por producto BAES específico y **Modo Invitado con Favoritos locales** (`localStorage`).
- **Postulación comunitaria con geocodificación asistida:** formulario público con validación de rango geográfico de Talca, sanitización contra XSS y mini-mapa interactivo redimensionable (`LocationPickerMap`).
- **Reportes de comercios y errores:** envío de reportes estructurados persistidos en Supabase (`reportes_locales`).
- **Panel de Moderación (`/admin`) con Supabase Auth:** inicio de sesión formal, recuperación y cambio de contraseña, aprobación/rechazo de postulaciones con ajuste de coordenadas, **gestión de locales publicados** (edición y retiro lógico), bandeja de reportes y **auditoría histórica** (`verificar_locales`).
- **Tolerancia a fallos (`FL-05`):** si Supabase no responde o faltan credenciales, la aplicación activa un respaldo controlado con `src/data/locales.json` y muestra un aviso visual sin caerse.

---

## Requisitos Previos

### Opción A: Node.js (desarrollo, pruebas y compilación)
- **Node.js:** v20.0.0 o superior (recomendado v20 LTS / v24 LTS).
- **Git**

### Opción B: Docker (ejecución contenerizada sin instalar Node.js)
- **Docker Desktop** (o Docker Engine + Docker Compose) en ejecución.

---

## Instalación y Ejecución Rápida

### 1. Clonar el repositorio y configurar variables de entorno
```bash
git clone https://github.com/lasr2016/Junamap.git
cd Junamap
cp .env.example .env
```

> **Nota sobre variables de entorno y seguridad:**
> `.env.example` provee la URL pública del proyecto y la `anon-key` (*publishable key*) de Supabase necesaria para el cliente frontend en entornos de evaluación. La seguridad del sistema no depende de ocultar esta clave pública, sino de las políticas **Row Level Security (RLS)** activas en PostgreSQL (`sql/esquema_incremento_2.sql`, `sql/proteger_actualizacion_locales.sql` y `sql/permisos_reportes_moderacion.sql`). La clave privada `service_role` **nunca** se incluye en el repositorio ni en el cliente.

### 2. Ejecutar con Node.js (desarrollo)
```bash
npm ci
npm run dev
```
Abre en tu navegador la URL indicada en consola (por defecto `https://localhost:5173/`).

### 3. Probar en celular (red local con HTTPS para GPS)
```bash
npm run dev -- --host
```
1. Conecta el computador y el celular a la misma red Wi-Fi.
2. Abre en el celular la URL `Network` mostrada en consola (ej. `https://192.168.1.x:5173`).
3. Acepta el certificado autofirmado local (*Configuración avanzada → Acceder*) para habilitar la API de geolocalización.

### 4. Ejecutar con Docker Compose
```bash
docker compose up -d --build
```
- Abrir en navegador: [http://localhost:8080](http://localhost:8080)
- Detener contenedor:
```bash
docker compose down
```

---

## Scripts de Verificación y Calidad

| Comando | Propósito |
| :--- | :--- |
| `npm run lint` | Ejecuta ESLint sobre todo el proyecto. |
| `npm test` | Ejecuta la suite automatizada de regresión en Vitest (`src/__tests__/regression.test.js`). |
| `npm run build` | Compila el bundle de producción en `dist/` con Vite. |
| `npm run preview` | Sirve localmente la compilación de `dist/`. |

El pipeline de Integración Continua en [.github/workflows/ci.yml](.github/workflows/ci.yml) ejecuta automáticamente `npm ci`, `npm run lint`, `npm test` y `npm run build`.

---

## Documentación del Paquete de Entrega

- [Notas de Versión (`RELEASE_NOTES.md`)](RELEASE_NOTES.md)
- [Manual de Usuario (`docs/user-guide.md`)](docs/user-guide.md)
- [Guía de Despliegue Reproducible (`docs/deploy.md`)](docs/deploy.md)
- [Arquitectura Vigente y Límites (`docs/architecture.md`)](docs/architecture.md)
- [Manual de Operación / Runbook (`docs/runbook.md`)](docs/runbook.md)
- [Guía de Respaldo y Recuperación (`docs/recovery.md`)](docs/recovery.md)
- [Scripts SQL de Supabase (`sql/`)](sql/)
- [Evidencia de Verificación Local (`evidence/ci-local-verification.md`)](evidence/ci-local-verification.md)
- [Declaración de Uso de IA (`IA-USAGE.md`)](IA-USAGE.md)

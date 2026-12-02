# Arquitectura Vigente y Límites — JunaMap (`v1.0.0`)

## 1. Visión General

JunaMap sigue una arquitectura **SPA (Single Page Application) cliente-first desacoplada** con persistencia gestionada en **Supabase (PostgreSQL + Auth + RLS)** y cartografía gratuita basada en **Leaflet + OpenStreetMap**.

```mermaid
flowchart LR
    U[Navegador Estudiante / Locatario / Moderador] --> SPA[React 19 + Vite 8 SPA]
    SPA -->|Teselas gratuitas DA-01| OSM[OpenStreetMap / Leaflet]
    SPA -->|Favoritos locales DA-02| LS[localStorage del navegador]
    SPA -->|GPS solo en RAM DA-02| HAV[Cálculo Haversine en cliente]
    SPA --> SVC[src/services/localService.js]
    SVC -->|Lectura optimizada| VIEW[(Supabase: vista_locales_mapa)]
    SVC -->|Postulaciones / Reportes / Moderación + RLS| DB[(Supabase PostgreSQL + Auth)]
    SVC -.->|Fallback FL-05 si falla red| JSON[src/data/locales.json]
```

---

## 2. Componentes Principales

| Archivo / Módulo | Responsabilidad |
| :--- | :--- |
| `src/App.jsx` | Interfaz principal: mapa Leaflet, buscador, chips de categoría/producto, favoritos en Modo Invitado, *BottomSheet* táctil, modal de postulación con `LocationPickerMap`, modal de reportes y panel `/admin`. |
| `src/GestionarLocales.jsx` | Submódulo del panel de moderación para buscar, editar y retirar del mapa locales publicados. |
| `src/services/localService.js` | Capa única de acceso a datos y seguridad en cliente: `sanitizeInput`, consultas a `vista_locales_mapa`, respaldo automático (`getLocalesWithStatus`), postulaciones, reportes, gestión de locales y flujos de Supabase Auth. |
| `src/utils/pinIcons.js` | Generación de íconos SVG diferenciados por categoría con color de respaldo seguro (`DEF-03`). |
| `src/data/locales.json` | Catálogo estático de respaldo activado automáticamente si Supabase falla o faltan variables de entorno (`FL-05`). |
| `src/__tests__/regression.test.js` | Suite de regresión en Vitest (6 pruebas: `REG-01` a `REG-06`). |

---

## 3. Modelo de Datos y Seguridad (Supabase / PostgreSQL)

Definido en `sql/esquema_incremento_2.sql` y endurecido con los scripts de cierre:
- **Tablas maestras y de dominio:** `usuarios`, `categorias`, `productos`, `locales`, `locales_productos` (N:M).
- **Auditoría y reportes:** `verificar_locales` (historial de aprobaciones, rechazos y retiros) y `reportes_locales` (alertas ciudadanas).
- **Vista optimizada (`ADR-02`):** `vista_locales_mapa` entrega los locales activos y verificados con sus categorías y productos pre-agregados para mantener la carga móvil bajo 3 segundos (`RNF-01`).
- **Políticas RLS activas:**
  - Usuarios anónimos solo leen locales verificados y activos; solo pueden insertar postulaciones (`estado = 'pendiente'`) y reportes.
  - Política `RESTRICTIVE` (`sql/proteger_actualizacion_locales.sql`): solo el moderador autenticado (`webjunamap@gmail.com`) puede ejecutar `UPDATE` sobre `public.locales`.
  - Permisos de moderación (`sql/permisos_reportes_moderacion.sql`): solo el moderador autenticado lee y actualiza `public.reportes_locales`.
  - Trigger de auditoría (`sql/auditar_retiros_locales.sql`): cada desactivación (`activo: true → false`) inserta automáticamente un registro en `verificar_locales`.

---

## 4. Decisiones Arquitectónicas Vigentes

- **ADR-01 (Incremento 1):** Uso de OpenStreetMap + Leaflet (costo operativo cero, `DA-01`) y cálculo de distancias Haversine 100% en cliente sin enviar coordenadas GPS al backend (`DA-02`).
- **ADR-02 (Incremento 2):** Adopción de Supabase (PostgreSQL) con esquema normalizado, vista pre-agregada `vista_locales_mapa`, capa `localService.js` con fallback (`FL-05`) y políticas RLS + Supabase Auth para `/admin`.

---

## 5. Límites Declarados del Sistema

- **Privacidad (`DA-02`):** No existen cuentas de estudiantes ni almacenamiento de ubicación GPS en base de datos; favoritos viven solo en `localStorage`.
- **Alcance funcional:** Sin pagos, sin lectura de saldo BAES/Edenred y sin reseñas públicas (`PBI-08` postergado).
- **Cobertura geográfica:** Validada para el área urbana de Talca.
- **Escala:** Optimizado para entorno académico/comunitario (revisar estrategia de paginación/caché si supera 5.000 comercios).

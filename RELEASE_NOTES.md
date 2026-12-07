# Notas de Versión — JunaMap

## `v1.0.0` (Versión Final de Liberación y Transferencia)

Esta versión consolida los Incrementos 1 y 2 más la fase final de estabilización, seguridad, moderación completa y documentación reproducible para transferencia.

### Novedades y mejoras desde `v1.0.0-rc1`

1. **Gestión de locales publicados (`src/GestionarLocales.jsx`):**
   - Nueva pestaña en el Panel de Moderación (`/admin`) para listar, buscar (insensible a mayúsculas y tildes), editar datos/horarios/coordenadas y retirar del mapa locales publicados (borrado lógico `activo = false`).
2. **Auditoría automática de retiros (`sql/auditar_retiros_locales.sql`):**
   - Trigger PostgreSQL `auditar_retiro_local` que registra en `public.verificar_locales` el local retirado, el correo del moderador autenticado y la fecha/hora exacta.
3. **Endurecimiento de autenticación y permisos RLS:**
   - Se eliminó el acceso de demostración en `/admin`; ahora se exige sesión real mediante **Supabase Auth** (`webjunamap@gmail.com`), con flujo de recuperación y cambio de contraseña.
   - Política `RESTRICTIVE` en `public.locales` (`sql/proteger_actualizacion_locales.sql`) para restringir actualizaciones exclusivamente al moderador autenticado.
   - Permisos explícitos de lectura y actualización sobre `public.reportes_locales` para la cuenta de moderación (`sql/permisos_reportes_moderacion.sql`).
4. **Modo Invitado y Favoritos locales:**
   - Se eliminaron botones sin implementar (*"Próximamente"*) y se habilitó el guardado de favoritos en `localStorage` (`junamap_favoritos_v1`) con íconos SVG y filtro dedicado, preservando la privacidad del estudiante (`DA-02`).
5. **Geocodificación asistida (`LocationPickerMap`):**
   - Mini-mapa interactivo redimensionable en Leaflet/OSM sincronizado con los campos de latitud y longitud, disponible tanto en la postulación pública como en la moderación.
6. **Sistema normalizado de reportes (`reportes_locales`):**
   - Modal para reportar comercios o errores desde la ficha de cada local o el menú lateral, con bandeja de gestión en `/admin`.
7. **Accesibilidad y experiencia móvil:**
   - Arrastre optimizado del panel inferior (*BottomSheet*) por cuadro de animación, ajuste responsivo de campos numéricos en celular y etiquetas accesibles asociadas a controles de formulario.
8. **Calidad y CI:**
   - Suite de regresión ampliada a **6 pruebas automatizadas** en Vitest (`src/__tests__/regression.test.js`).
   - Pipeline CI en `.github/workflows/ci.yml` (`npm run lint`, `npm test`, `npm run build`).
   - Paquete completo de documentación operativa y de transferencia (`README.md`, `docs/user-guide.md`, `docs/deploy.md`, `docs/architecture.md`, `docs/runbook.md`, `docs/recovery.md`, `IA-USAGE.md`).

### Requisitos del entorno
- Node.js `>= 20.0.0` (o Docker + Docker Compose).
- Proyecto Supabase (PostgreSQL + Auth + RLS) inicializado con los scripts de `sql/`.

### Limitaciones conocidas y exclusiones de alcance
- Cobertura geográfica validada exclusivamente para el radio urbano de **Talca** (`lat` entre `-35.48` y `-35.38`, `lng` entre `-71.72` y `-71.58`).
- Sin pasarelas de pago, sin consulta de saldo de tarjeta BAES ni integración con APIs privadas de Edenred/Junaeb.
- Sin sistema de reseñas/calificaciones de estudiantes (`PBI-08`, postergado) ni notificaciones push.
- Los favoritos se almacenan únicamente en el navegador del dispositivo (`localStorage`); no se sincronizan entre dispositivos.
- La configuración de URLs autorizadas para recuperación de contraseña (`/?reset=true`) se gestiona en el panel web de Supabase (*Authentication → URL Configuration*), fuera de los scripts SQL.
- Entorno académico/demostrativo operado sobre plan gratuito de Supabase y Vercel.

---

## `v1.0.0-rc1` (Cierre Incremento Funcional 2 — 2026-11-16)
- Migración desde catálogo estático (`locales.json`) a PostgreSQL/Supabase mediante `localService.js` y vista `vista_locales_mapa`.
- Formulario público de postulación (`PBI-04`), panel básico de moderación (`PBI-05`) y tabla `verificar_locales`.
- Suite inicial de pruebas de regresión en Vitest (`PBI-07`) y respaldo automático (`FL-05`).

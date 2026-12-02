# Declaración de Uso y Verificación de IA — JunaMap (`v1.0.0`)

Este documento transparenta el uso de herramientas de Inteligencia Artificial durante el desarrollo, estabilización y documentación de **JunaMap**, junto con los controles humanos aplicados.

---

## 1. Ámbitos donde se utilizó asistencia de IA

- **Apoyo en refactorización y depuración:** asistencia para revisar código React (`App.jsx`, `GestionarLocales.jsx`, `localService.js`), diseño de pruebas unitarias en Vitest (`src/__tests__/regression.test.js`) y ajuste de políticas SQL/RLS para Supabase.
- **Estructuración documental:** apoyo en la redacción y organización del paquete de entrega técnica (`README.md`, `RELEASE_NOTES.md`, `docs/*.md`) a partir de los archivos reales del repositorio y los informes previos del equipo.

---

## 2. Verificación Humana Obligatoria

Ningún cambio asistido por IA fue aceptado sin verificación directa del equipo:
1. **Compilación y análisis estático:** ejecución local y en CI (`.github/workflows/ci.yml`) de `npm run lint` y `npm run build` con código de salida `0`.
2. **Pruebas automatizadas:** ejecución de `npm test` verificando las 6 pruebas de regresión (`REG-01` a `REG-06`) en verde.
3. **Pruebas funcionales en vivo:** validación manual del mapa, filtros, favoritos, postulación con mini-mapa, reportes, autenticación real en `/admin`, edición/retiro en *Gestionar locales* y verificación de registros en `verificar_locales` sobre Supabase real.
4. **Revisión por pares y trazabilidad:** revisión de diffs, scripts SQL y Pull Requests antes de integrar en `main`.
5. **Control de veracidad:** toda métrica, archivo, ruta, política RLS y limitación declarada en la documentación fue contrastada contra el código fuente y los scripts reales del repositorio.

# GUÍA DE TRABAJO EN EQUIPO — JunaMap
## Liberar y transferir el producto
**Liberación, aceptación, operación y transferencia | Semanas 16 y 17**

| SEMANA | RESULTADO | ENTRADA | DEFENSA |
| :--- | :--- | :--- | :--- |
| **16–17** | Producto final desplegado y transferible (`JunaMap v1.0.0`) | Tercera demostración y defensa · S15 (`v1.0.0-rc1`) | **Semana 18** |

> **Pregunta rectora:** ¿Qué evidencias prueban que un tercero puede desplegar, usar y continuar el producto sin depender de sus autores?

---

## 1. Propósito y resultados esperados

| Resultado | Definición de trabajo | Evidencia mínima |
| :--- | :--- | :--- |
| **Aprender** | Procesar observaciones verificables de la tercera defensa y hallazgos técnicos detectados sobre `v1.0.0-rc1`, convirtiéndolos en decisiones trazables. | Matriz `OBS → decisión → acción → evidencia` (Sección 2) y commits/SQL en repositorio. |
| **Enfocar** | Fijar el alcance final de cierre para JunaMap `v1.0.0`, priorizando seguridad, moderación completa y reproducibilidad sobre funcionalidades accesorias. | Backlog de cierre (Sección 6) y criterios `GATE-01` a `GATE-06` (Sección 7). |
| **Liberar** | Construir, probar (`npm run lint`, `npm test`, `npm run build`), auditar dependencias (`npm audit`: 0 vulnerabilidades) y etiquetar la versión `v1.0.0` desplegada en entorno controlado. | CI verde (`.github/workflows/ci.yml`), `evidence/ci-local-verification.md`, `evidence/security-audit.md`, `RELEASE_NOTES.md` y tag `v1.0.0`. |
| **Transferir** | Entregar documentación completa (usuario, despliegue, arquitectura, operación y recuperación) y comprobar que un tercero levanta y opera JunaMap sin soporte verbal. | `README.md`, `docs/*.md` y registro de prueba independiente `TRF-01` a `TRF-05`. |

---

## 2. Retroalimentación de la tercera defensa

> **Nota de estado real:** A la fecha de emisión de este documento, la retroalimentación formal escrita del docente correspondiente a la Semana 15 se encuentra **pendiente de recepción** (`OBS-S15-DOC`). Mientras tanto, el equipo registró y resolvió observaciones técnicas verificables detectadas sobre `v1.0.0-rc1` tras la defensa:

| ID | Observación verificable | Severidad | Decisión / acción | Evidencia |
| :--- | :--- | :--- | :--- | :--- |
| **OBS-S15-DOC** | Retroalimentación formal docente de la tercera defensa pendiente de entrega. | Por definir | Incorporar observaciones apenas sean publicadas y vincularlas a `GATE-01` antes del acta final. | Pendiente de publicación docente. |
| **OBS-21** | El panel `/admin` permitía acceso de demostración sin sesión real y carecía de recuperación/cambio de contraseña. | Alta | Eliminar acceso demo, exigir sesión real de Supabase Auth (`webjunamap@gmail.com`) y blindar `UPDATE` en BD con política RLS `RESTRICTIVE`. | Commits `fe28aa7`, `175fd32` y `sql/proteger_actualizacion_locales.sql`. |
| **OBS-22** | No existía forma en la interfaz para editar o retirar locales ya publicados ni auditoría automática de retiros. | Alta | Implementar pestaña **Gestionar locales** (`src/GestionarLocales.jsx`) con borrado lógico (`activo = false`) y trigger PostgreSQL en `verificar_locales`. | Commits `175fd32`, `ee3ce57` y `sql/auditar_retiros_locales.sql`. |
| **OBS-23** | El menú mostraba botones *"Próximamente"* (cuentas de estudiante) y *"Reportar error"* con `alert()`, además de exigir coordenadas manuales sin ayuda visual. | Media | Reemplazar por **Modo Invitado + Favoritos** (`localStorage`), implementar modal y tabla `reportes_locales` con RLS, e integrar mini-mapa `LocationPickerMap`. | Commit `fe28aa7` y `sql/permisos_reportes_moderacion.sql`. |
| **OBS-24** | El repositorio carecía de paquete formal de transferencia (`README.md` incompleto en rama de trabajo, sin manuales de usuario, operación ni recuperación). | Alta | Restaurar `README.md` y crear `RELEASE_NOTES.md`, `docs/user-guide.md`, `docs/deploy.md`, `docs/architecture.md`, `docs/runbook.md`, `docs/recovery.md` e `IA-USAGE.md`. | Paquete documental en repositorio (Anexo B); pendiente validación externa `TRF-01`. |

---

## 3. Retrospectiva y acuerdos finales

| Tipo | Práctica observada | Acción verificable | Responsable / fecha |
| :--- | :--- | :--- | :--- |
| **Mantener** | Ramas aisladas por funcionalidad, revisión de PR y pipeline CI en GitHub Actions (`.github/workflows/ci.yml`). | Conservar ejecución obligatoria de `lint`, `test` y `build` en verde antes de fusionar a `main`. | Equipo / Semanas 16–17 |
| **Corregir** | Documentación raíz (`README.md`) sobreescrita con notas temporales de rama, perdiendo pasos de instalación. | Mantener `README.md` siempre alineado con la instalación reproducible y mover notas de avance a `docs/` o `RELEASE_NOTES.md`. | Miguel Espinoza / S16–S17 (Cumplido) |
| **Detener** | Dejar vulnerabilidades de dependencias sin remediar o liberar tags sin prueba por terceros. | Ejecutar `npm audit` limpio (Cumplido: `0` vulnerabilidades) y no declarar `GO` final sin completar `TRF-01` con un revisor externo. | Equipo / S17 (En curso) |
| **Comenzar** | Validación de operación, respaldo SQL y transferencia documentada para terceros. | Mantener actualizados `docs/deploy.md`, `docs/runbook.md` y `docs/recovery.md` y ejecutar prueba externa `TRF-01`. | Luis Salas y Krishna Uribe / S17 |

---

## 4. Diagnóstico de preparación del producto

| Área | Estado | Evidencia / ubicación | Brecha / acción |
| :--- | :--- | :--- | :--- |
| **Flujos principales** | Operativos | Mapa, filtros, favoritos, postulación con mini-mapa, reportes, `/admin` Auth y `GestionarLocales.jsx`. | Ejecutar verificación final tras merge a `main`. |
| **Regresión** | Verde | `src/__tests__/regression.test.js` (`6/6` tests en verde) y `evidence/ci-local-verification.md`. | Mantener ejecución en CI al fusionar PR a `main`. |
| **Seguridad** | Verificada (`Verde`) | Políticas RLS en `sql/*.sql`, `sanitizeInput`, cero GPS en BD y `npm audit` con **`0` vulnerabilidades** (`evidence/security-audit.md`). | Mantener vigilancia en actualizaciones futuras. |
| **Despliegue** | Documentado, en cierre | `README.md`, `docs/deploy.md`, `Dockerfile`, `docker-compose.yml`, `sql/*.sql`. | Fusionar PR a `main`, crear tag `v1.0.0` y validar instalación limpia (`DEP-01`). |
| **Documentación** | Actualizada a `v1.0.0` | `README.md`, `RELEASE_NOTES.md`, `docs/{user-guide,deploy,architecture,runbook,recovery}.md`, `IA-USAGE.md`. | Actualizar hash del commit final en Sección 18 tras merge a `main`. |
| **Transferencia** | Pendiente | Documentación lista; aún no ejecutada por persona externa. | Coordinar y registrar prueba independiente `TRF-01`–`TRF-05`. |

---

## 5. Objetivo de liberación, audiencia y límites

| Campo | Definición |
| :--- | :--- |
| **Audiencia / destinatario** | Estudiantes de educación superior con beca BAES en Talca, locatarios/colaboradores, moderador de JunaMap y equipo docente/evaluador externo. |
| **Objetivo final** | Permitir localizar comercios verificados que aceptan BAES en Talca, guardar favoritos en Modo Invitado, postular o reportar locales y moderarlos con autenticación real y auditoría en un entorno reproducible y transferible. |
| **Entorno de entrega** | Aplicación web SPA desplegada en Vercel conectada a instancia controlada de Supabase (PostgreSQL + Auth + RLS) y repositorio GitHub reproducible vía Node.js o Docker. |
| **Incluye** | Incremento 1 (mapa Leaflet/OSM, Haversine en cliente, filtros, BottomSheet), Incremento 2 (Supabase, `vista_locales_mapa`, postulaciones, `/admin`, Vitest, CI) y cierre final (Modo Invitado/Favoritos, reportes, geocodificación asistida, `GestionarLocales`, auditoría de retiros, RLS restrictivo, `npm audit` limpio y manuales). |
| **Excluye** | Pasarelas de pago, lectura de saldo de tarjeta BAES, integración con servidores Edenred/Junaeb, cuentas personales de estudiantes, almacenamiento de GPS en servidor (`DA-02`), reseñas/calificaciones (`PBI-08`) y notificaciones push. |
| **Señal de liberación** | `npm audit` en 0 vulnerabilidades (Cumplido), PR fusionado a `main` con CI verde, tag `v1.0.0` publicado y prueba independiente `TRF-01` aprobada sin soporte verbal. |

---

## 6. Backlog final y decisiones de alcance

| Orden | ID | Trabajo / resultado | Motivo / decisión | Estado |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **SEC-AUTH-01** | Eliminar clave demo en `/admin`, exigir Supabase Auth real y aplicar RLS restrictivo (`locales` y `reportes_locales`). | Bloqueante de seguridad e integridad (`OBS-21`, `RSK-12`). | **Completado** |
| 2 | **PBI-05-EXT** | Implementar **Gestionar locales** (`GestionarLocales.jsx`) y trigger de auditoría de retiros (`auditar_retiros_locales.sql`). | Completa el ciclo de vida de moderación sin pérdida de historial (`OBS-22`). | **Completado** |
| 3 | **UX-FINAL-01** | Modo Invitado + Favoritos locales, sistema de reportes (`reportes_locales`) y geocodificación asistida (`LocationPickerMap`). | Cierre de brechas funcionales y privacidad (`OBS-23`, `DA-02`). | **Completado** |
| 4 | **DOC-PKG-01** | Restaurar `README.md` y crear `RELEASE_NOTES.md`, manuales en `docs/`, `IA-USAGE.md` y `evidence/`. | Requisito obligatorio para operación y transferencia (`OBS-24`). | **Completado** |
| 5 | **SEC-DEP-01** | Ejecutar `npm audit fix` y verificar `0` vulnerabilidades sin romper `lint`, `test` ni `build`. | Bloqueante de seguridad (`GATE-04`). | **Completado** |
| 6 | **REL-01** | Fusionar `feat/estabilizacion-evaluacion-final` a `main`, verificar CI verde y crear tag `v1.0.0`. | Identidad inmutable de release (`GATE-05`). | **En curso** |
| 7 | **TRF-01** | Ejecutar prueba independiente de instalación y operación con evaluador externo. | Aceptación real de transferencia (`GATE-06`). | **Pendiente** |
| No | **PBI-08** | Sistema de calificaciones, comentarios y notificaciones push. | Postergado desde Sem 13: agrega riesgo y alcance fuera del flujo central. | **Fuera de alcance** |

---

## 7. Criterios Go/No-Go de la liberación

| ID | Condición de liberación | Prueba / evidencia | Estado |
| :--- | :--- | :--- | :--- |
| **GATE-01** | No existen defectos bloqueantes abiertos ni observaciones críticas de S15 sin cierre. | Sección 8 (`DEF-01`–`DEF-06` cerrados) + verificación pendiente de feedback formal docente (`OBS-S15-DOC`). | **Pendiente** *(a espera de feedback S15)* |
| **GATE-02** | Flujos comprometidos (`AC-08`–`AC-15`) cumplen aceptación. | Matriz de aceptación (Sección 10) comprobada en entorno integrado. | **Cumplido en rama** *(re-validar tras merge)* |
| **GATE-03** | Regresión prioritaria, lint y build sin fallos. | `evidence/ci-local-verification.md` (`6/6` Vitest, ESLint 0, Vite 8.4.1 build `1.51 s`) + CI GitHub Actions. | **Cumplido** |
| **GATE-04** | Controles críticos de seguridad y dependencias verificados (`0` vulnerabilidades abiertas). | Scripts RLS en `sql/`, `.gitignore`, sin `service_role` y `npm audit` = `found 0 vulnerabilities` (`evidence/security-audit.md`). | **Cumplido** |
| **GATE-05** | Versión `v1.0.0` etiquetada en `main` y reproducible en entorno limpio. | Merge PR → `main`, tag `v1.0.0` y prueba de instalación según `docs/deploy.md`. | **En curso** |
| **GATE-06** | Documentación completa y transferencia comprobada por tercero externo. | Paquete `docs/*.md` completo + registro real `TRF-01`–`TRF-05`. | **Pendiente** *(docs listos, falta prueba externa)* |

---

## 8. Gestión y clasificación final de defectos

| ID | Reproducción y resultado observado | Severidad | Corrección / prueba de cierre |
| :--- | :--- | :--- | :--- |
| **DEF-01** | *(Incremento 2)* Nombres `latitud`/`longitud` vs `lat`/`lng` dejaban marcadores en `undefined`. | Alta | **Cerrado:** Adaptador numérico en `src/services/localService.js` + `REG-01` en Vitest. |
| **DEF-02** | *(Incremento 2)* Formulario aceptaba espacios en blanco como nombre de local. | Media | **Cerrado:** `trim()`/`sanitizeInput` y validación mínima (`minLength={3}`). |
| **DEF-03** | *(Incremento 2)* Local sin categoría rompía el color del pin en el mapa. | Crítica | **Cerrado:** Categoría por defecto `"Almuerzo"` y color seguro en `src/utils/pinIcons.js`. |
| **DEF-04** | Panel `/admin` mantenía clave de demostración y `UPDATE` de locales sin política `RESTRICTIVE`; reportes sin permisos `SELECT/UPDATE` para moderador. | Bloqueante | **Cerrado:** Sesión real Supabase Auth + `sql/proteger_actualizacion_locales.sql` + `sql/permisos_reportes_moderacion.sql` (`175fd32`). |
| **DEF-05** | Retiro de locales publicados no dejaba registro automático de auditoría; campos de lat/lng ensanchaban el panel en móvil. | Media | **Cerrado:** Trigger `sql/auditar_retiros_locales.sql` y diseño responsivo en `src/App.jsx` (`ee3ce57`). |
| **DEF-06** | `README.md` fue reemplazado por notas de rama perdiendo guía de instalación; `npm audit` reportaba 8 vulnerabilidades (1 crítica en `cross-spawn`). | Alta | **Cerrado:** `README.md` restaurado y `npm audit fix` ejecutado → `found 0 vulnerabilities`, `6/6` tests y build `1.51 s` en verde. |

---

## 9. Responsables y plan de liberación

| Momento | Resultado verificable | Responsable | Revisor | Evidencia |
| :--- | :--- | :--- | :--- | :--- |
| **S16 inicio** | Estabilización de pendientes de Incrementos 1–2 (Modo Invitado, Favoritos, Reportes, Auth `/admin`, `LocationPickerMap`). | Miguel Espinoza | Diego López | Commit `fe28aa7` + `docs/informe_cambios_evaluacion_final.md` |
| **S16 mitad** | Módulo `GestionarLocales`, auditoría SQL de retiros, endurecimiento RLS y accesibilidad. | Diego López | Miguel Espinoza | Commits `175fd32`, `ee3ce57` + `sql/*.sql` |
| **S16 cierre** | Paquete documental (`README.md`, `RELEASE_NOTES.md`, `docs/*.md`, `IA-USAGE.md`), remediación `npm audit fix` y verificación local (`test`/`lint`/`build`). | Miguel Espinoza | Luis Salas y Krishna Uribe | `evidence/ci-local-verification.md` + `evidence/security-audit.md` |
| **S17 inicio** | Incorporar feedback S15 (al recibirse), merge PR a `main`, verificar CI verde y crear tag `v1.0.0`. | Miguel Espinoza / Diego López | Equipo completo | CI verde en GitHub + tag `v1.0.0` |
| **S17 mitad** | Prueba independiente de despliegue y operación por tercero externo (`TRF-01`–`TRF-05`). | Luis Salas / Krishna Uribe | Equipo revisor externo | Registro real en Sección 21 |
| **S17 cierre** | Cierre de `GATE-01`–`GATE-06`, firma de Acta `GO` y ensayo cronometrado de defensa S18. | Todo el equipo | Todo el equipo | Anexo D completado + guion Sección 27 |

---

## 10. Matriz de aceptación final

| ID | Escenario / criterio | Método | Evidencia / resultado |
| :--- | :--- | :--- | :--- |
| **AC-08** | Postulación válida con checkbox BAES y coordenadas dentro de Talca se inserta en Supabase con `estado = 'pendiente'`. | Prueba funcional + inspección tabla `locales` | **Aprobado** (`localService.js` + `LocationPickerMap`) |
| **AC-09** | Moderador autenticado aprueba postulación ajustando pin/coordenadas; actualiza a `'verificado'` y registra en `verificar_locales`. | E2E manual `/admin` + consulta SQL `verificar_locales` | **Aprobado** |
| **AC-10** | Mapa público consulta `vista_locales_mapa` y muestra solo locales activos y estrictamente verificados. | Inspección Network + política RLS | **Aprobado** |
| **AC-11** | Acceso no autenticado a `/admin` o intento de `UPDATE` anónimo es rechazado por Supabase Auth y política `RESTRICTIVE`. | Prueba manual + `sql/proteger_actualizacion_locales.sql` | **Aprobado** |
| **AC-12** | Coordenadas fuera de Talca, nombre vacío o `<script>` son bloqueados o sanitizados (`RSK-14`, `QA-08`). | Validación cliente + `REG-05` en Vitest | **Aprobado** |
| **AC-13** | Carga móvil 4G simulada mantiene pines interactivos `< 3.0 s` (`RNF-01`). | Lighthouse móvil (`FCP 2.3 s`, `82` pts en Sem 13) | **Aprobado** *(re-verificar tras deploy `v1.0.0`)* |
| **AC-14** | Estudiante guarda/filtra favoritos en Modo Invitado (`localStorage`) y envía reportes persistidos en `reportes_locales`. | Prueba manual + `REG-06` + bandeja `/admin` | **Aprobado** |
| **AC-15** | Moderador edita y retira un local publicado en *Gestionar locales*; desaparece del mapa y queda trazado en `verificar_locales`. | Prueba funcional `GestionarLocales.jsx` + trigger SQL | **Aprobado** |

---

## 11. Regresión y compatibilidad entre incrementos

| Flujo protegido | Riesgo | Suite / escenario | Resultado / ubicación |
| :--- | :--- | :--- | :--- |
| **Cálculo de distancias (`calcDist`)** | Tipos texto/numéricos de BD provocan `NaN` en Haversine. | `REG-01` (Vitest) | **Verde** · `src/__tests__/regression.test.js` |
| **Filtrado por producto (`visibleLocales`)** | Relación N:M de Supabase rompe filtro de comidas (`Completos`) o casos sin coincidencias (`Sushi`). | `REG-02`, `REG-03`, `REG-04` (Vitest) | **Verde** · `src/__tests__/regression.test.js` |
| **Sanitización XSS (`sanitizeInput`)** | Payloads `<script>` en postulaciones o reportes no se limpian. | `REG-05` (Vitest) | **Verde** · `src/__tests__/regression.test.js` |
| **Favoritos en Modo Invitado** | Filtrado por IDs locales (`localStorage`) rompe el listado principal. | `REG-06` (Vitest) | **Verde** · `src/__tests__/regression.test.js` |
| **Fallback sin red (`FL-05`) y sin GPS** | Caída de Supabase deja pantalla blanca o falla centrado neutral en Talca. | Prueba manual (Network Offline + GPS denegado) | **Verde** · `getLocalesWithStatus()` en `localService.js` |

---

## 12. CI, construcción y control de cambios

| Control | Cuándo | Criterio esperado | Evidencia |
| :--- | :--- | :--- | :--- |
| **Análisis estático (ESLint)** | Cada push/PR a `main` y `feat/**` | `npm run lint` finaliza con código `0`. | `.github/workflows/ci.yml` + `evidence/ci-local-verification.md` |
| **Pruebas automatizadas (Vitest)** | Cada push/PR y previo a release | `npm test` pasa `6/6` pruebas (`100%`). | `.github/workflows/ci.yml` + `evidence/ci-local-verification.md` |
| **Build de producción (Vite)** | Cada push/PR y release | `npm run build` compila `dist/` con código `0` (`1.51 s`). | `.github/workflows/ci.yml` + `evidence/ci-local-verification.md` |
| **Revisión por pares** | Antes de fusionar PR a `main` | Aprobación de un compañero distinto al autor. | Historial de PRs en GitHub (`PR #1`, `#2`, `#3` y PR de cierre) |
| **Artefacto versionado** | En release `v1.0.0` | `package.json` (`1.0.0`), `RELEASE_NOTES.md` y tag `v1.0.0` apuntan al mismo commit en `main`. | `package.json` actualizado; tag `v1.0.0` al fusionar PR |

---

## 13. Escenarios de calidad medibles

| ID | Atributo y condición | Medida / umbral | Método / evidencia |
| :--- | :--- | :--- | :--- |
| **QA-06 / RNF-01** | Rendimiento en lectura móvil (4G simulada, 1.6 Mbps, 150 ms RTT) conectado a Supabase. | Carga interactiva `< 3.0 s` y query `< 600 ms`. | Lighthouse móvil (`FCP 2.3 s`, `82 pts`) y Spike de `vista_locales_mapa` (`210 ms` promedio vs `580 ms` JOINs). |
| **QA-07 / RN-01** | Integridad de moderación ante consultas anónimas a locales pendientes o `UPDATE` no autorizado. | `0` registros pendientes expuestos y `0` filas modificadas por anónimos. | Políticas RLS en `sql/esquema_incremento_2.sql` y `sql/proteger_actualizacion_locales.sql`. |
| **QA-08** | Seguridad ante inyección HTML/XSS en postulaciones y reportes. | Etiquetas `<script>` eliminadas antes de persistir y escapadas por React. | `REG-05` en `src/__tests__/regression.test.js` (`Verde`). |
| **QA-09 (Accesibilidad)** | Navegación y etiquetado de controles en formularios y *Gestionar locales*. | Etiquetas asociadas a inputs de coordenadas, buscador y grupos de controles. | Revisión de código en `src/App.jsx` y `src/GestionarLocales.jsx` (`docs/avances20-11.md`). |
| **QA-10 (Operabilidad)** | Despliegue limpio por tercero siguiendo `README.md` y `docs/deploy.md`. | Instalación funcional sin asistencia verbal (`≤ 25 min`). | **Pendiente** de medición real en `TRF-01`. |

---

## 14. Seguridad y privacidad antes de liberar

| Control | Riesgo | Verificación | Evidencia / estado |
| :--- | :--- | :--- | :--- |
| **Entradas y errores** | Inyección XSS, coordenadas fuera de Talca o nombres vacíos (`RSK-14`). | `sanitizeInput`, validación de rango geográfico y `try/catch` controlado. | `REG-05` verde + `localService.js` / **Verde** |
| **Permisos aplicables** | Modificación no autorizada de locales o lectura indebida de reportes (`RSK-12`). | Supabase Auth obligatorio en `/admin` + RLS `RESTRICTIVE` en `locales` y `reportes_locales`. | `sql/proteger_actualizacion_locales.sql` + `sql/permisos_reportes_moderacion.sql` / **Verde** |
| **Datos mínimos (`DA-02`)** | Exposición de ubicación GPS o datos personales de estudiantes. | Sin cuentas de estudiantes; GPS vive solo en RAM del navegador y favoritos solo en `localStorage`. | Inspección Network + `localService.js` / **Verde** |
| **Secretos y configuración** | Exposición de `service_role` o contraseñas en repositorio. | `.env` ignorado en `.gitignore`; `.env.example` contiene solo `anon_key` pública protegida por RLS; `service_role` inexistente en cliente. | `.gitignore` + `.env.example` / **Verde** |
| **Dependencias (`npm audit`)** | Bibliotecas vulnerables críticas o altas en el árbol de dependencias. | Se detectaron 8 vulnerabilidades iniciales; tras ejecutar `npm audit fix` se validó `found 0 vulnerabilities`, `6/6` tests y build exitoso. | `evidence/security-audit.md` / **Verde (`0` vulnerabilidades)** |

---

## 15. Entorno, dependencias y configuración

| Elemento | Especificación verificable | Ubicación / evidencia |
| :--- | :--- | :--- |
| **Entorno objetivo** | SPA desplegada en Vercel + Supabase (entorno académico controlado) y ejecución local vía Node.js 20+ o Docker Nginx. | `docs/deploy.md`, `Dockerfile`, `docker-compose.yml` |
| **Versiones / herramientas** | Node `20`, React `19.2.8`, Vite `8.4.1`, Leaflet `1.9.4`, `@supabase/supabase-js` `2.119.0`, Vitest `5.1.0`, ESLint `10.9.0`. | `package.json`, `package-lock.json`, `Dockerfile` |
| **Variables de entorno** | `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY` documentadas en plantilla de ejemplo. | `.env.example`, `README.md` |
| **Persistencia** | Esquema relacional PostgreSQL + vista `vista_locales_mapa` + políticas RLS + trigger de auditoría. | `sql/esquema_incremento_2.sql` y scripts en `sql/` |
| **Red / servicios** | Desarrollo Vite HTTPS puerto `5173`; contenedor Nginx puerto `8080:80`; API HTTPS Supabase y teselas OSM. | `vite.config.js`, `nginx.conf`, `docker-compose.yml` |
| **Secretos** | Clave `service_role` y contraseña del moderador (`webjunamap@gmail.com`) nunca versionadas; inyección externa. | `.gitignore`, `docs/deploy.md` |

---

## 16. Procedimiento reproducible de despliegue

| Paso | Acción reproducible | Resultado esperado | Comprobación |
| :--- | :--- | :--- | :--- |
| **1** | `git clone https://github.com/lasr2016/Junamap.git && cd Junamap && git checkout v1.0.0` | Código fuente inmutable identificado en el tag de release. | `git describe --tags` |
| **2** | `cp .env.example .env` | Variables públicas de Supabase listas para Vite. | Verificar `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY` |
| **3** | *(Solo si es BD nueva)* Ejecutar en orden los 4 scripts de `sql/` en Supabase SQL Editor y configurar `webjunamap@gmail.com` + `Redirect URLs` en Auth. | Tablas, `vista_locales_mapa`, RLS y trigger activos. | `SELECT * FROM vista_locales_mapa LIMIT 5;` |
| **4** | `npm ci` | Dependencias instaladas exactamente desde `package-lock.json`. | Código de salida `0` |
| **5** | `npm run lint && npm test && npm run build` | Linter limpio, `6/6` tests verdes y `dist/` generado. | Salida de consola sin errores |
| **6** | `npm run dev` *(o `docker compose up -d --build`)* | Aplicación sirviendo en `https://localhost:5173` (o `http://localhost:8080`). | Carga de mapa y pines en navegador |
| **7** | Prueba de humo: filtrar por `"Completos"`, marcar favorito, abrir formulario con mini-mapa y acceder a `/admin`. | Flujos principales operativos y sin banner de error `FL-05`. | Consola DevTools limpia y `200 OK` en Network |
| **8** | Registrar fecha, commit/tag y resultado en el acta de despliegue. | Despliegue auditable y repetible. | Registro `DEP-01` / `TRF-01` |

---

## 17. Operación, salud y recuperación

| Situación | Señal observable | Acción / recuperación | Evidencia |
| :--- | :--- | :--- | :--- |
| **Contenedor detenido** | `http://localhost:8080` no responde. | Revisar `docker logs junamap-app` y reiniciar con `docker compose up -d`. | `docs/runbook.md` |
| **Supabase inaccesible / pausado** | Banner controlado de respaldo local (`FL-05`); mapa carga `locales.json`. | Reactivar proyecto en panel Supabase y verificar `.env`; el mapa sigue usable en solo lectura. | `localService.js` + `docs/runbook.md` |
| **Local retirado por error** | Local desaparece del mapa y figura como `retirado` en `verificar_locales`. | Restaurar con `UPDATE public.locales SET activo = TRUE WHERE id = <ID>;` (borrado lógico). | `docs/recovery.md` + `sql/auditar_retiros_locales.sql` |
| **Corrupción de datos / BD limpia** | Inconsistencias en tablas o políticas RLS. | Re-ejecutar en orden los 4 scripts versionados en `sql/` y reconfigurar Auth. | `docs/recovery.md` |
| **Versión fallida en producción** | Falla de humo tras despliegue. | Rollback de código a tag previo (`v1.0.0-rc1`) o *Promote to Production* en Vercel *(nota: no revierte esquema SQL)*. | `docs/recovery.md` |

---

## 18. Identidad de release y notas de versión

| Elemento | Valor / acción | Comprobación |
| :--- | :--- | :--- |
| **Identificador** | `v1.0.0` *(evolución de `v1.0.0-rc1`)* | `package.json` (`1.0.0`) y tag `v1.0.0` en `main` |
| **Commit / build** | Commit base `ee3ce57` + cierre documental/audit *(actualizar al hash exacto de `git rev-parse --short v1.0.0` tras el merge)* | `git show v1.0.0` + ejecución CI en GitHub Actions |
| **Alcance** | Catálogo verificado en mapa, filtros, Modo Invitado/Favoritos, postulación con mini-mapa, reportes, `/admin` Auth, *Gestionar locales* y auditoría. | `RELEASE_NOTES.md` + Secciones 5 y 6 |
| **Correcciones** | `DEF-01` a `DEF-06` cerrados (`npm audit`: `0` vulnerabilidades). | Commits `fe28aa7`, `175fd32`, `ee3ce57` + `sql/*.sql` + `evidence/security-audit.md` |
| **Limitaciones** | Cobertura Talca, sin pagos/saldo BAES, favoritos solo locales, sin `PBI-08`, plan gratuito Supabase/Vercel, Redirect URLs fuera de SQL. | `RELEASE_NOTES.md` + `docs/architecture.md` |
| **Estado** | **Candidata lista para release (`NO-GO` temporal)** hasta completar `GATE-05` (tag `v1.0.0`) y `GATE-06` (`TRF-01`). | Sección 7 y Anexo D |

---

## 19. Manual de usuario

| Sección del manual | Contenido verificado | Evidencia |
| :--- | :--- | :--- |
| **Acceso** | Navegadores compatibles, URLs y operación en Modo Invitado sin registro. | `docs/user-guide.md` (§1) |
| **Consulta y filtros** | Mapa Leaflet, activación de GPS / fallback Talca, buscador sin tildes, chips, BottomSheet y Favoritos (`localStorage`). | `docs/user-guide.md` (§2) |
| **Postulación y reportes** | Formulario con validación de rango Talca, mini-mapa `LocationPickerMap` y modal de reportes. | `docs/user-guide.md` (§2.4 y §3) |
| **Moderación (`/admin`)** | Login Supabase Auth, recuperación/cambio de clave y las 4 pestañas (*Postulaciones, Gestionar locales, Reportes, Auditoría*). | `docs/user-guide.md` (§4) |
| **Errores habituales** | Tabla de mensajes reales (`FL-05`, validaciones en rojo, sesión expirada, permisos GPS) y solución. | `docs/user-guide.md` (§5) |

---

## 20. Manual técnico y de operación

| Contenido | Requisito comprobable | Ubicación |
| :--- | :--- | :--- |
| **Arquitectura actual** | Diagrama, módulos (`App.jsx`, `GestionarLocales.jsx`, `localService.js`), modelo RLS, ADR-01/02 y límites. | `docs/architecture.md` |
| **Requisitos técnicos** | Node 20+, Docker, dependencias fijadas y scripts de verificación. | `README.md`, `package.json`, `package-lock.json` |
| **Instalación y despliegue** | Pasos exactos desde entorno limpio (Node, Docker, Vercel y orden de `sql/`). | `docs/deploy.md`, `README.md` |
| **Configuración** | Diferencia entre variables públicas (`VITE_*` con RLS) y secretos (`service_role`, clave admin). | `.env.example`, `docs/deploy.md` |
| **Operación** | Healthchecks, logs de consola/Docker/Supabase y tabla de incidentes. | `docs/runbook.md` |
| **Recuperación** | Fallback `FL-05`, reactivación de locales retirados, reconstrucción SQL y límites de rollback. | `docs/recovery.md` |
| **Mantenimiento y transparencia** | Pruebas Vitest, CI GitHub Actions, notas de versión y declaración de IA. | `.github/workflows/ci.yml`, `RELEASE_NOTES.md`, `IA-USAGE.md` |

---

## 21. Prueba independiente de transferencia

> **Estado real:** Aún **no ejecutada** por un tercero externo al equipo. La documentación de entrada (`README.md`, `docs/deploy.md`, `docs/user-guide.md`, `docs/runbook.md`) está lista para realizar esta prueba antes de firmar el acta final.

| ID | Tarea del receptor | Criterio de aceptación | Resultado / evidencia |
| :--- | :--- | :--- | :--- |
| **TRF-01** | Clonar `v1.0.0`, configurar `.env` y levantar JunaMap en entorno limpio (Node o Docker). | Ejecución exitosa sin instrucciones verbales del equipo (`≤ 25 min`). | **Pendiente de ejecución** |
| **TRF-02** | Verificar conexión a Supabase (`vista_locales_mapa`), filtros y Modo Invitado/Favoritos. | Pines cargados sin banner de error y favoritos persistentes tras recargar. | **Pendiente de ejecución** |
| **TRF-03** | Postular local de prueba con mini-mapa, aprobarlo en `/admin`, editarlo y retirarlo en *Gestionar locales*. | Ciclo completo consistente y registrado en pestaña *Auditoría*. | **Pendiente de ejecución** |
| **TRF-04** | Simular desconexión de red (DevTools Offline) y verificar respuesta según `docs/runbook.md`. | Aviso controlado `FL-05` sin pantalla blanca; receptor diagnostica usando runbook. | **Pendiente de ejecución** |
| **TRF-05** | Ubicar pruebas automatizadas (`npm test`), CI y limitaciones en `RELEASE_NOTES.md`. | Receptor ejecuta `npm test` (`6/6` verdes) y confirma coherencia documental. | **Pendiente de ejecución** |

---

## 22. Aceptación, decisión de liberación y constancia

| Campo | Registro de decisión |
| :--- | :--- |
| **Producto y versión** | JunaMap `v1.0.0` (candidata en cierre) |
| **Criterios aplicables** | `GATE-01` a `GATE-06` (Sección 7) |
| **Estado observado** | `GATE-03` y `GATE-04` cumplidos (`6/6` tests, lint 0, build `1.51 s`, `0` vulnerabilidades); `GATE-02` verificado en rama; **pendientes** `GATE-01` (feedback docente S15), `GATE-05` (merge a `main` + tag `v1.0.0`) y `GATE-06` (prueba externa `TRF-01`–`TRF-05`). |
| **Excepciones aceptadas** | Exclusión de pagos/saldo BAES, reseñas (`PBI-08`), notificaciones push y operación en entorno académico controlado (Vercel + Supabase Free Tier). |
| **Receptor / evaluador** | Equipo revisor cruzado de aula / evaluación docente *(pendiente de asignación y ejecución)*. |
| **Fecha y evidencia** | `2026-12-02` · `evidence/ci-local-verification.md` + `evidence/security-audit.md`. |
| **Decisión** | **NO-GO temporal (Candidata lista para cierre)** — Pasar a **GO** tras publicar tag `v1.0.0` en `main` y completar prueba independiente `TRF-01`. |

---

## 23. Riesgos residuales, limitaciones y continuidad

| ID | Limitación / riesgo | Impacto | Tratamiento / responsable |
| :--- | :--- | :--- | :--- |
| **RSK-11 / RSK-21** | Plan gratuito de Supabase pausa proyectos inactivos y el entorno académico no está dimensionado para carga productiva masiva. | Medio en demo / Alto fuera de alcance | Declarado en `RELEASE_NOTES.md`; fallback `FL-05` evita pantalla blanca; reactivación documentada en `docs/runbook.md` (Miguel Espinoza). |
| **RSK-22** | *Redirect URLs* de recuperación de contraseña y rollback de esquema SQL se gestionan fuera de Git. | Medio | Documentado explícitamente en `docs/deploy.md` y `docs/recovery.md` (Diego López). |
| **RSK-23** | Bundle JS principal (`633.05 kB`) supera la advertencia de `500 kB` de Vite (sin afectar `FCP < 3 s`). | Bajo | Aplicar *code-splitting* dinámico para `/admin` y Leaflet en iteraciones futuras. |
| **FUT-01** | `PBI-08` (reseñas/calificaciones), sincronización de favoritos y notificaciones push fuera de corte. | No impide flujo principal | Registrados en backlog futuro y excluidos explícitamente en `RELEASE_NOTES.md`. |

---

## 24. Trazabilidad final de producto a prueba

| Necesidad / evidencia | Requisito / PBI | Aceptación | Prueba / estado | Release |
| :--- | :--- | :--- | :--- | :--- |
| `RET-06` (catálogo dinámico) | `PBI-06` (`localService.js` + `vista_locales_mapa`) | `AC-10`, `AC-13` | `REG-01..04` + Lighthouse / **Verde** | `v1.0.0` |
| `RET-06` / `OBS-23` (postulación comunitaria) | `PBI-04` + `LocationPickerMap` | `AC-08`, `AC-12` | `REG-05` + validación Talca / **Verde** | `v1.0.0` |
| `RET-08` / `OBS-21` / `OBS-22` (moderación y auditoría) | `PBI-05` + `GestionarLocales` + RLS + Trigger | `AC-09`, `AC-11`, `AC-15` | `sql/*.sql` + prueba E2E `/admin` / **Verde** | `v1.0.0` |
| `RET-07` (regresión automatizada) | `PBI-07` (Vitest + GitHub Actions CI) | `GATE-03` | `6/6` Vitest + ESLint + Build / **Verde** | `v1.0.0` |
| `DA-02` / `OBS-23` (privacidad y reportes) | Modo Invitado, Favoritos y `reportes_locales` | `AC-14` | `REG-06` + `permisos_reportes_moderacion.sql` / **Verde** | `v1.0.0` |
| `OBS-24` (seguridad deps y transferencia) | `SEC-DEP-01` + `DOC-PKG-01` + `TRF-01` | `GATE-04`, `GATE-05`, `GATE-06` | `npm audit` **Verde** (`0`); Docs listos; `TRF-01` **Pendiente** | `v1.0.0` |

---

## 25. Evidencia grupal e individual

| Integrante | Aporte significativo / revisión | Efecto | Evidencia | Aprendizaje |
| :--- | :--- | :--- | :--- | :--- |
| **Miguel Espinoza** | Cierre de pendientes de incrementos anteriores: Modo Invitado y Favoritos locales, geocodificación asistida (`LocationPickerMap`), sistema de reportes (`reportes_locales`), autenticación y recuperación/cambio de clave con Supabase Auth en `/admin`, CI, remediación `npm audit fix` y paquete documental. | Eliminó funciones inconclusas, formalizó la seguridad del acceso administrativo, dejó `0` vulnerabilidades y completó el paquete de transferencia. | Commit `fe28aa7`, `.github/workflows/ci.yml`, `README.md`, `RELEASE_NOTES.md`, `docs/*.md`, `evidence/` | La liberación exige alinear código, seguridad real de autenticación, dependencias limpias y documentación operable desde cero. |
| **Diego López** | Implementación del módulo **Gestionar locales** (`GestionarLocales.jsx`), trigger SQL de auditoría de retiros, endurecimiento RLS en `locales` y `reportes_locales`, mejoras de accesibilidad/UX móvil y registro técnico de avances. | Completó el ciclo de vida de moderación con trazabilidad histórica en BD y cerró brechas críticas de permisos RLS. | Commits `175fd32`, `ee3ce57`, `src/GestionarLocales.jsx`, `sql/{proteger_actualizacion_locales,permisos_reportes_moderacion,auditar_retiros_locales}.sql`, `docs/avances20-11.md` | La seguridad en aplicaciones cliente-first depende de políticas RLS restrictivas y auditoría automática en la base de datos. |
| **Luis Salas** | Apoyo en documentación técnica de cierre, trazabilidad del informe final de liberación y revisión de coherencia con la arquitectura de persistencia (`ADR-02` y `localService.js`). | Aseguró continuidad documental entre el Incremento 2 y la versión final `v1.0.0` para facilitar la transferencia. | Revisión y trazabilidad del documento Semanas 16–17 y base `localService.js` / `ADR-02` | Documentar decisiones arquitectónicas y límites facilita que terceros entiendan y mantengan el sistema. |
| **Krishna Uribe** | Apoyo en redacción y revisión del informe final, validación de coherencia entre criterios de aceptación (`AC-08`–`AC-15`), matriz de regresión y preparación de prueba de transferencia. | Mantuvo alineados los requisitos, criterios verificables y evidencia de pruebas del producto final. | Revisión de secciones de aceptación/trazabilidad del informe final y base de suite Vitest | La trazabilidad extremo a extremo evita declarar como terminado aquello que no tiene evidencia verificable. |

---

## 26. Plan operativo de la Semana 17

| Momento | Resultado comprometido | Criterio | Responsable | Evidencia |
| :--- | :--- | :--- | :--- | :--- |
| **Inicio S17** | Remediación `npm audit fix`, PR `feat/estabilizacion-evaluacion-final` → `main`, CI verde y tag `v1.0.0`. | `0` vulnerabilidades, `6/6` tests, lint 0, build verde y deploy en Vercel. | Miguel Espinoza / Diego López | `evidence/security-audit.md` + PR + tag `v1.0.0` |
| **Inicio S17** | Incorporación de retroalimentación docente S15 (al recibirse). | Observaciones trazables en Sección 2. | Equipo completo | Sección 2 actualizada |
| **Mitad S17** | Ejecución de prueba independiente de transferencia por tercero externo (`TRF-01`–`TRF-05`). | Instalación y operación sin apoyo verbal sustantivo. | Luis Salas / Krishna Uribe | Registro real en Sección 21 |
| **Mitad S17** | Corrección de cualquier traba documental detectada en `TRF-01`. | Incidencias de transferencia cerradas y verificadas. | Equipo completo | Commit de ajuste documental |
| **Cierre S17** | Verificación final de `GATE-01`–`GATE-06` y firma de Acta `GO` (Anexo D). | Todos los Gates en verde con evidencia real. | Equipo completo | Anexo D firmado |
| **Cierre S17** | Ensayo cronometrado de demostración y defensa individual Semana 18. | Los 4 integrantes explican flujo completo, arquitectura, seguridad y límites. | Todos | Guion Sección 27 ensayado |

---

## 27. Guion de demostración y defensa de la Semana 18

| Orden | Qué demostrar | Evidencia visible | Responsable |
| :--- | :--- | :--- | :--- |
| **1** | Problema (estudiantes BAES en Talca), valor entregado y alcance/límites finales. | `README.md`, `RELEASE_NOTES.md` y backlog de cierre. | Krishna Uribe |
| **2** | Versión exacta (`v1.0.0`), commit, pipeline CI verde y entorno desplegado. | GitHub Actions, `git describe --tags` y URL pública en Vercel. | Miguel Espinoza |
| **3** | Flujo principal en vivo: mapa, filtros, Modo Invitado/Favoritos, postulación con mini-mapa y reporte. | Demostración en vivo en navegador móvil/escritorio. | Miguel Espinoza |
| **4** | Moderación completa en vivo: login Supabase Auth `/admin`, aprobación, edición/retiro en *Gestionar locales* y *Auditoría*. | Panel `/admin` + tabla `verificar_locales` en vivo. | Diego López |
| **5** | Casos borde y resiliencia: coordenadas fuera de Talca, XSS y desconexión de red (`FL-05`). | Validaciones en vivo + DevTools Offline. | Diego López |
| **6** | Pruebas automatizadas (`6/6` Vitest), seguridad RLS y auditoría de dependencias (`0` vulnerabilidades). | Terminal (`npm test`, `npm audit`) + `sql/*.sql`. | Luis Salas |
| **7** | Transferencia, manuales (`docs/*.md`), limitaciones y decisión final Go/No-Go. | Paquete documental + `TRF-01` + Anexo D. | Luis Salas / Krishna Uribe |
| **8** | Defensa individual sin asistencia. | Preguntas cruzadas sobre todo el producto. | Cada integrante |

---

## Anexo A. Comprobación final de liberación

| Estado | Condición final | Evidencia / ubicación |
| :---: | :--- | :--- |
| ☐ *(En curso)* | Versión, tag y commit final identificables. | `package.json` (`1.0.0`); pendiente merge a `main` y tag `v1.0.0`. |
| ☑ | Alcance y backlog coinciden con la versión. | `RELEASE_NOTES.md`, Secciones 5 y 6. |
| ☐ *(Parcial)* | Observaciones de la Semana 15 tienen acciones trazables. | Auto-observaciones `OBS-21`–`OBS-24` cerradas; pendiente feedback formal docente (`OBS-S15-DOC`). |
| ☑ | No existen defectos bloqueantes ni riesgos críticos sin respuesta. | `DEF-01`–`DEF-06` cerrados y `npm audit` en `0` vulnerabilidades. |
| ☑ | Aceptación y regresión prioritarias aprobadas. | `src/__tests__/regression.test.js` (`6/6`) y Sección 10. |
| ☑ | Build y CI final verificables. | `.github/workflows/ci.yml` y `evidence/ci-local-verification.md`. |
| ☑ | Seguridad y privacidad revisadas según riesgo. | RLS (`sql/*.sql`), privacidad `DA-02` y `evidence/security-audit.md` (`0` vulnerabilidades). |
| ☑ | Atributos de calidad con pruebas y resultados. | Sección 13 (`QA-06`–`QA-09`; `QA-10` pendiente de `TRF-01`). |
| ☐ *(Pendiente)* | Instalación / despliegue reproducido en limpio. | `docs/deploy.md` listo; pendiente ejecución `DEP-01` sobre tag `v1.0.0`. |
| ☑ | Operación, salud y recuperación documentadas. | `docs/runbook.md` y `docs/recovery.md`. |
| ☑ | Manual de usuario probado y actualizado. | `docs/user-guide.md`. |
| ☐ *(Pendiente)* | Prueba de transferencia externa registrada. | Sección 21 (`TRF-01`–`TRF-05` pendientes). |
| ☑ *(NO-GO honesto)* | Acta Go/No-Go y limitaciones identificadas. | Sección 22, `RELEASE_NOTES.md` y Anexo D. |
| ☑ | Contribución y defensa individual preparadas. | Secciones 25 y 27. |

---

## Anexo B. Estructura del paquete de entrega (verificada en repositorio)

- `README.md` — Visión, instalación (Node.js, Docker, móvil HTTPS), ejecución y enlaces.
- `RELEASE_NOTES.md` — Cambios `v1.0.0`, requisitos y limitaciones.
- `docs/user-guide.md` — Manual de usuario (estudiantes, locatarios y moderador).
- `docs/deploy.md` — Construcción, configuración, scripts SQL y despliegue reproducible.
- `docs/runbook.md` y `docs/recovery.md` — Operación, salud, respaldo y recuperación.
- `docs/architecture.md` — Arquitectura vigente, modelo RLS, ADR-01/02 y límites.
- `sql/` — `esquema_incremento_2.sql`, `proteger_actualizacion_locales.sql`, `permisos_reportes_moderacion.sql`, `auditar_retiros_locales.sql`.
- `evidence/` — `ci-local-verification.md` y `security-audit.md`.
- `IA-USAGE.md` — Declaración y verificación humana de IA.

---

## Anexo D. Acta breve de transferencia y liberación

| Dato | Registro |
| :--- | :--- |
| **Versión y destinatario** | JunaMap `v1.0.0` (candidata en cierre) · equipo docente y revisor externo de aula |
| **Estado final de Gates** | `GATE-03` y `GATE-04` cumplidos; `GATE-02` verificado en rama; **pendientes** `GATE-01`, `GATE-05` y `GATE-06` |
| **Despliegue / entorno** | Vercel + Supabase (entorno académico controlado) y despliegue local reproducible (`docs/deploy.md`) |
| **Correcciones de cierre** | `OBS-21`–`OBS-24` y `DEF-04`–`DEF-06` cerrados (`npm audit`: `0` vulnerabilidades) |
| **Limitaciones aceptadas** | Cobertura Talca, sin pagos/saldo BAES, favoritos solo locales, sin `PBI-08`, plan gratuito Supabase/Vercel |
| **Evidencia de prueba independiente** | **Pendiente de ejecución** (`TRF-01`–`TRF-05`) |
| **Decisión final** | **NO-GO temporal** hasta publicar tag `v1.0.0` en `main` y completar prueba externa `TRF-01` |
| **Responsables y fecha** | Equipo JunaMap (Miguel Espinoza, Diego López, Luis Salas, Krishna Uribe) · `2026-12-02` |

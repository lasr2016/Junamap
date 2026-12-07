# Manual de Operación (Runbook) — JunaMap (`v1.0.0`)

Esta guía permite a un operador diagnosticar el estado del sistema, verificar logs y responder a fallas habituales sin intervención de los autores.

---

## 1. Verificación de Salud (*Healthcheck*)

### Entorno local / Docker
1. **Contenedor activo:**
   ```bash
   docker ps --filter "name=junamap-app"
   ```
   Estado esperado: `Up` en puerto `8080 -> 80/tcp`.
2. **Disponibilidad HTTP:** abrir `http://localhost:8080` (o `https://localhost:5173` en modo Vite) y verificar código `200 OK` en la pestaña *Network* de DevTools.
3. **Conexión a Supabase:** comprobar que en *Network* la petición `GET /rest/v1/vista_locales_mapa` devuelve `200 OK` y que **no** aparece el banner de respaldo local (`FL-05`).
4. **Privacidad (`DA-02`):** verificar en *Network* que ninguna petición a Supabase incluye coordenadas GPS del estudiante.

---

## 2. Observabilidad y Logs

- **Frontend (Navegador):** consola de DevTools (`F12 → Console`). `localService.js` registra advertencias controladas (`console.warn`) sin exponer credenciales ni datos personales cuando activa el fallback o reintenta desde la tabla `locales`.
- **Contenedor Nginx (Docker):**
  ```bash
  docker logs --tail 50 junamap-app
  ```
- **Base de datos y Auth (Supabase):** panel web de Supabase → *Logs* (Postgres / API / Auth) y tabla `public.verificar_locales` (pestaña **Auditoría** en `/admin`).

---

## 3. Procedimientos ante Incidentes Habituales

| Situación | Señal observable | Acción de diagnóstico y respuesta |
| :--- | :--- | :--- |
| **Contenedor Docker detenido** | `http://localhost:8080` no responde o `docker ps` no muestra `junamap-app`. | Ejecutar `docker logs junamap-app` para revisar causa y reiniciar con `docker compose up -d`. |
| **Supabase inaccesible o proyecto pausado** | Aparece el aviso de respaldo local (`FL-05`) y el mapa muestra los datos de `src/data/locales.json`. | Verificar estado del proyecto en el panel de Supabase (el plan gratuito pausa proyectos tras inactividad prolongada) y reactivarlo. Confirmar que `.env` tiene `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY`. |
| **Error de permisos al editar/retirar locales o ver reportes en `/admin`** | Mensaje *"Inicia sesión con la cuenta de moderación de Supabase"* o error `403`/`RLS` en consola. | 1. Confirmar sesión activa con `webjunamap@gmail.com`.<br>2. Verificar en Supabase SQL Editor que estén aplicados `sql/proteger_actualizacion_locales.sql` y `sql/permisos_reportes_moderacion.sql`. |
| **Enlace de recuperación de contraseña no redirige bien** | Al abrir el correo de reset, Supabase devuelve error de redirect no permitido. | En Supabase → *Authentication → URL Configuration*, agregar la URL exacta (`https://localhost:5173/?reset=true` o dominio Vercel `/?reset=true`). |
| **Registros de prueba basura en catálogo** | Aparecen locales de prueba en moderación. | Usar el botón de limpieza o desactivarlos desde **Gestionar locales** (queda trazado en `verificar_locales`). |

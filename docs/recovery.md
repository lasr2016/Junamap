# Guía de Respaldo y Recuperación — JunaMap (`v1.0.0`)

Este documento describe cómo recuperar el servicio, los datos y la versión de código ante errores de operación, corrupción de datos de prueba o un despliegue fallido.

---

## 1. Recuperación ante Fallo de Conexión a Base de Datos (Automática)

- Si Supabase no está disponible o falla la consulta a `vista_locales_mapa`:
  1. `localService.js` reintenta automáticamente una consulta directa sobre la tabla `locales`.
  2. Si la conexión continúa fallando, activa de forma transparente el respaldo estático `src/data/locales.json` (`FL-05`) y muestra un aviso controlado en la interfaz para que el estudiante no vea una pantalla en blanco.
- **Limitación:** En modo respaldo la aplicación opera en solo lectura; las postulaciones, reportes y moderación requieren conexión activa a Supabase.

---

## 2. Recuperación de un Local Retirado por Error (Soft Delete)

Retirar un local desde **Gestionar locales** no elimina físicamente la fila: cambia `activo = false` y el trigger `auditar_retiro_local` registra el evento en `verificar_locales`.

Para restaurar un local retirado accidentalmente en Supabase SQL Editor:
```sql
UPDATE public.locales
SET activo = TRUE
WHERE id = <ID_DEL_LOCAL>;
```
Luego verificar que vuelve a aparecer en `SELECT id, nombre FROM public.vista_locales_mapa WHERE id = <ID_DEL_LOCAL>;`.

---

## 3. Respaldo y Reconstrucción del Esquema en Supabase

### Respaldo manual previo a cambios
Desde el panel de Supabase (*Database → Backups* o exportación CSV/SQL de `locales`, `locales_productos`, `verificar_locales` y `reportes_locales`), guardar una copia de respaldo antes de aplicar cambios estructurales.

### Reconstrucción desde cero (entorno limpio o corrupción de datos demo)
1. Abrir **Supabase SQL Editor** en el proyecto objetivo.
2. Ejecutar en orden exacto los 4 scripts versionados del repositorio:
   - `sql/esquema_incremento_2.sql`
   - `sql/proteger_actualizacion_locales.sql`
   - `sql/permisos_reportes_moderacion.sql`
   - `sql/auditar_retiros_locales.sql`
3. Validar con una consulta de control:
   ```sql
   SELECT count(*) FROM public.categorias;
   SELECT count(*) FROM public.productos;
   SELECT * FROM public.vista_locales_mapa LIMIT 5;
   ```
4. Reconfigurar la cuenta moderadora (`webjunamap@gmail.com`) y las *Redirect URLs* en *Authentication*.

---

## 4. Rollback de Código (Versión Fallida)

Si un nuevo despliegue falla las pruebas de humo o rompe el build:
1. Identificar el tag estable previo:
   ```bash
   git tag -l
   git checkout v1.0.0-rc1
   ```
2. Reconstruir y validar:
   ```bash
   npm ci
   npm test
   npm run build
   ```
3. En Vercel, utilizar *Deployments → Promote to Production* sobre el último despliegue estable verificado.

### Limitaciones declaradas de rollback
- **Código vs. Datos:** Hacer rollback de código (`git checkout` o redeploy en Vercel) **no revierte** cambios de esquema SQL ni filas ya insertadas en PostgreSQL. Cualquier migración destructiva de tablas requiere un script inverso explícito o restauración de respaldo de base de datos.
- **Configuración externa:** Las *Redirect URLs* de Supabase Auth y las variables de entorno en Vercel se gestionan fuera de Git y deben verificarse manualmente tras una restauración en un proyecto nuevo.

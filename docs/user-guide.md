# Manual de Usuario — JunaMap (`v1.0.0`)

Esta guía describe cómo utilizar **JunaMap** según el perfil de usuario: **Estudiante**, **Locatario / Colaborador** y **Moderador**.

---

## 1. Acceso y requisitos
- **Navegador recomendado:** Chrome, Edge, Firefox o Safari actualizado (móvil o escritorio).
- **URL de acceso:** instancia desplegada (Vercel) o entorno local (`https://localhost:5173` en desarrollo / `http://localhost:8080` en Docker).
- **Cuenta de estudiante:** **No se requiere registro.** Al ingresar operas automáticamente en **Modo Invitado Activo** sin entregar datos personales ni almacenar tu ubicación GPS en servidores externos.

---

## 2. Uso para Estudiantes (Consulta, Filtros y Favoritos)

### 2.1 Explorar el mapa y activar ubicación
1. Al abrir JunaMap verás el mapa interactivo centrado en **Talca** con pines diferenciados por color según categoría (*Almuerzo, Cafetería, Minimarket, Panadería*).
2. Para ordenar los locales por cercanía real, pulsa el control de ubicación en la zona superior y concede permiso de geolocalización al navegador.
3. Si deniegas el permiso de GPS, JunaMap centra automáticamente el mapa en la **Plaza de Armas de Talca** sin bloquear el uso.

### 2.2 Buscar y filtrar comercios
- **Buscador superior:** escribe nombre del local, calle, categoría o comida (ignora mayúsculas y tildes, ej. `cafeteria` o `completos`).
- **Filtros por categoría y producto:** selecciona un chip de categoría o producto específico para filtrar simultáneamente los pines del mapa y la lista inferior.
- **Panel inferior deslizable (*BottomSheet*):** arrastra el panel hacia arriba o abajo entre sus 3 posiciones (mínimo, medio y expandido) para explorar el listado o ver la ficha detallada de un local (dirección, horario, método de cobro y productos BAES).

### 2.3 Guardar Favoritos (Modo Invitado)
1. Pulsa el ícono de **corazón** en la ficha o tarjeta de cualquier comercio para marcarlo (se rellena en rojo).
2. Accede rápidamente a tus locales guardados desde el chip **Favoritos** o desde el menú lateral (*Mis Favoritos*).
3. Los favoritos se guardan localmente en tu navegador (`localStorage`). Si borras los datos del sitio o cambias de dispositivo, deberás marcarlos nuevamente.

### 2.4 Reportar un error o cambio en un local
1. Desde la ficha de un local pulsa **Reportar**, o abre el menú lateral y elige **Reportar un error o local**.
2. Selecciona el comercio (si corresponde), elige el motivo (ej. *El local ya no acepta tarjeta BAES*, *Horario incorrecto*, *Ubicación equivocada*) y agrega una descripción.
3. Pulsa **Enviar reporte**. El reporte quedará en cola para revisión del moderador.

---

## 3. Uso para Locatarios o Colaboradores (Postular un local)
1. Abre el menú lateral y selecciona **Registrar mi local** (o **Sugerir un local**).
2. Completa los campos obligatorios: nombre (mínimo 3 caracteres sin solo espacios), categoría, dirección, horario, productos BAES y confirma la casilla de aceptación de tarjeta BAES.
3. **Ubicación con geocodificación asistida:**
   - Haz clic en el mini-mapa o arrastra el pin hasta la ubicación exacta en Talca (puedes agrandar el mapa arrastrando su borde inferior o usando el botón de expandir).
   - También puedes ajustar manualmente los campos de **Latitud** y **Longitud** (se validan dentro del radio urbano de Talca).
4. Pulsa **Enviar postulación**.
5. **Resultado esperado:** aparece confirmación visual y la solicitud se guarda con estado `pendiente`. Por seguridad, el local no aparecerá en el mapa público hasta ser aprobado por un moderador.

---

## 4. Uso para Moderadores (Panel `/admin`)

### 4.1 Inicio de sesión y gestión de clave
1. Abre el panel de moderación desde el acceso administrativo.
2. Ingresa el correo autorizado (`webjunamap@gmail.com`) y la contraseña registrada en **Supabase Auth**.
3. **Recuperación de contraseña:** si olvidaste la clave, pulsa **¿Olvidaste tu contraseña?** para enviar el enlace de restablecimiento al correo de moderación.
4. **Cambio de contraseña:** una vez autenticado, puedes actualizar la contraseña desde el botón **Cambiar clave**.

### 4.2 Pestañas del Panel de Moderación
1. **Postulaciones:** revisa solicitudes pendientes, ajusta el pin visualmente con **Pinchar en mapa** o editando coordenadas, y pulsa **Aprobar** (publica en el mapa y registra auditoría) o **Rechazar**.
2. **Gestionar locales:** busca locales publicados (por nombre, dirección o categoría), edita sus datos/horarios o **Retira del mapa** un comercio con confirmación (lo desactiva sin perder su historial).
3. **Reportes:** revisa las alertas enviadas por estudiantes y márcalas como revisadas o descartadas.
4. **Auditoría:** consulta el historial cronológico de aprobaciones, rechazos y retiros registrados en `verificar_locales`.

---

## 5. Mensajes de estado y solución de problemas habituales

| Situación / Mensaje | Causa | Qué hacer |
| :--- | :--- | :--- |
| Aviso de datos locales / respaldo (`FL-05`) | Sin conexión a internet o indisponibilidad temporal de Supabase. | Puedes seguir consultando el catálogo base; recarga cuando vuelva la red. |
| Campos marcados en rojo al postular | Falta un dato obligatorio, el nombre tiene menos de 3 caracteres o las coordenadas están fuera de Talca. | Corrige los campos resaltados o ubica el pin dentro de Talca en el mini-mapa. |
| *"Inicia sesión con la cuenta de moderación de Supabase"* | Sesión expirada o cuenta no autorizada intentando editar/retirar locales. | Inicia sesión nuevamente en `/admin` con la cuenta autorizada. |
| No aparece mi ubicación en el mapa | Permiso de GPS denegado o conexión HTTP sin SSL en móvil. | Habilita permisos de ubicación en el navegador y usa HTTPS. |

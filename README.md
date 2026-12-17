# Agenda del profe

Agenda web para docentes en un solo archivo, sin instalación ni servidor.

- Vista mensual y semanal, con varias anotaciones por día
- Clases, exámenes, entregas, reuniones, tutorías y guardias, con grupo, aula y horario
- Repetición semanal, tareas pendientes, buscador y filtro por grupo
- Tema claro y oscuro, copias de seguridad en JSON e impresión

## Publicar en GitHub Pages
1. Crea un repositorio y sube `index.html` y `README.md`.
2. Ve a Settings > Pages, elige "Deploy from a branch", rama `main`, carpeta `/ (root)` y guarda.
3. En unos minutos estará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Activar cuentas y sincronización (Google Apps Script)
1. Crea una hoja de cálculo de Google vacía y no la compartas.
2. Abre Extensiones > Apps Script, pega el contenido de `Code.gs` y guarda.
3. Implementar > Nueva implementación > Aplicación web. Ejecutar como: **Yo**. Quién tiene acceso: **Cualquier usuario**. Autoriza el script.
4. Copia la URL que termina en `/exec` y pégala en `API`, dentro de `index.html`.
5. Si cambias `Code.gs`, ve a Gestionar implementaciones y publica una versión nueva.

No hay recuperación de contraseña: para restablecer una cuenta, borra su fila en la pestaña `usuarios` y vuelve a crearla con el mismo correo.

## En el móvil
Abre la web y usa "Añadir a pantalla de inicio".

## Datos
Cada cuenta solo ve lo suyo. Si se edita la misma anotación en dos dispositivos, queda la última sincronizada. Quien administra la hoja puede leer las anotaciones de todos. Evita anotar datos sensibles del alumnado.

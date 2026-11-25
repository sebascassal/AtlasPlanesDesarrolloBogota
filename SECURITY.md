# Seguridad

Este repositorio publica solo un visor estático (HTML, íconos y un service worker para uso sin conexión). No tiene servidor, formularios, cuentas de usuario ni recolección de datos, y no carga código de terceros: la única conexión externa es la tipografía de Google Fonts.

Medidas aplicadas:
- Política de seguridad de contenido (CSP) en la página: bloquea scripts, marcos y objetos externos, y envíos de formularios.
- Política de referencia restringida.
- Publicación solo por HTTPS en GitHub Pages.
- Rama principal protegida contra reescritura y borrado.

Para reportar un problema de seguridad, use el aviso privado de vulnerabilidades de GitHub (pestaña Security → Report a vulnerability) en lugar de un issue público.

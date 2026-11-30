# MCP Guatemala Dashboard

Repositorio institucional para la versión transferible del Dashboard MCP Guatemala.

## Arquitectura

- **Interfaz web:** HTML, CSS y JavaScript.
- **Fuente maestra:** Google Sheets, hoja `Resultados_publicacion`.
- **Servicio de datos:** Google Apps Script.
- **Componentes:** VIH, Tuberculosis y Malaria.
- **Publicación prevista:** GitHub Pages, después de validar la vista global y el formulario de ingreso.

## Sitios actuales

- Versión operativa actual: https://mcp-guatemala-dashboard-vih.urizaalejandro.chatgpt.site
- Repositorio: https://github.com/urizaalejandro-hue/mcp-guatemala-dashboard

## Regla de publicación

Este repositorio no debe contener credenciales, tokens ni datos sensibles. La aplicación debe consumir únicamente el endpoint público autorizado de Apps Script y mantener la fuente maestra en Google Sheets.

## Estado inicial

El repositorio se creó como respaldo transferible. La carga del código de producción se realizará después de corregir la vista global, que actualmente muestra “Sin dato” aunque la fuente maestra está conectada.

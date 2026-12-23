# Portfolio de Daniel Castillo Cortijo

Portfolio de desarrollo de software con siete proyectos, filtros, fichas y un CV descargable. El idioma inicial es español y el selector ES/EN guarda tu preferencia en el navegador.

## Despliegue en Render

Conecta el repositorio `SrCastilloo/Portfolio` en el panel de Render. Puedes usar una de estas configuraciones según el tipo de servicio.

| Campo | Static Site | Web Service con Docker |
|---|---|---|
| Branch | `main` | `main` |
| Root Directory | Vacío | Vacío |
| Build Command | `test -f dist/index.html` | El Dockerfile se encarga de preparar la imagen |
| Publish Directory | `dist` | — |
| Dockerfile Path | — | `./Dockerfile` |

Para un sitio nuevo, elige **New → Static Site** y pulsa **Deploy Static Site** tras completar los campos. Si ya tienes un **Web Service** con Docker, usa el servicio existente y despliega la última versión de `main`. El comando del Dockerfile ejecuta `server.mjs`, que escucha en el puerto que le asigna Render.

[Documentación de sitios estáticos](https://render.com/docs/static-sites) · [Documentación de Web Services](https://render.com/docs/web-services)

## Vista previa local

Ejecuta `node server.mjs` desde la raíz y abre [http://localhost:4173](http://localhost:4173). El sitio funciona sin instalar paquetes.

## Archivos

- `dist/index.html` contiene la estructura y los textos en español.
- `dist/app.js` contiene las fichas y los filtros.
- `dist/translations-en.js` e `i18n.js` gestionan la versión en inglés.
- `dist/assets/` contiene las ilustraciones y el CV preparado para publicación.

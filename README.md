# Portfolio de Daniel Castillo Cortijo

Sitio estático en español e inglés. La carpeta `dist` contiene la web completa, las ilustraciones y el CV para publicación. El CV comparte el correo profesional y LinkedIn. El selector ES/EN guarda la preferencia en el navegador.

## Publicación en Render

1. Crea un repositorio independiente en [GitHub](https://github.com/new). Puedes dejarlo privado. Sube el contenido de esta carpeta y comprueba que `dist/index.html` aparece en la rama `main`. Conserva `dist/assets` y todos los archivos de `dist`.
2. En el [panel de Render](https://dashboard.render.com/), elige **New → Static Site** y conecta ese repositorio.
3. Selecciona la rama `main`, deja **Root Directory** vacío y escribe `dist` en **Publish Directory**.
4. En **Build Command** usa `test -f dist/index.html`. Es una comprobación de que la carpeta se subió en el lugar correcto. El sitio funciona sin compilar ni instalar paquetes.
5. Pulsa **Deploy Static Site**. Cuando termine, abre la URL que termina en `.onrender.com`. Los cambios que subas a la rama seleccionada se desplegarán automáticamente con la configuración predeterminada.

## Comprobaciones

- La página muestra siete proyectos y el filtro Web & backend muestra cuatro.
- Cambia de ES a EN y comprueba que puedes abrir una ficha y pasar a la siguiente.
- Prueba la descarga del CV y revisa el correo y el enlace a LinkedIn.

Para una vista previa local con Node.js, ejecuta `node server.mjs` en esta carpeta y abre [localhost](http://localhost:4173). Render sirve los archivos de `dist` directamente.

Consulta la [guía de sitios estáticos de Render](https://render.com/docs/static-sites) y la [configuración de la carpeta raíz](https://render.com/docs/monorepo-support).

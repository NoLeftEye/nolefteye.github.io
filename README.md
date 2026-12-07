# Mi blog con Jekyll

Una plantilla de blog en español, lista para publicar con GitHub Pages.

## Personalización

Edita `_config.yml` para cambiar el título y la descripción. Edita `acerca.md`
para presentarte. La entrada de ejemplo está en `_posts/`.

Para publicar una entrada, crea un archivo Markdown en `_posts/` con un nombre
como `2026-12-06-mi-entrada.md` y este encabezado:

```markdown
---
layout: post
title: "Mi entrada"
description: "Una breve descripción."
---

Aquí va el contenido de la entrada.
```

La fecha del nombre determina la fecha de publicación; Jekyll no muestra por
defecto entradas con fecha futura.

## Vista previa local

Instala Ruby y Bundler, y después ejecuta:

```sh
bundle install
bundle exec jekyll serve --baseurl ""
```

Abre <http://localhost:4000/>. El parámetro `--baseurl ""` permite previsualizar
en la raíz incluso si configuraste el blog como sitio de proyecto.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub y sube estos archivos a su rama principal.
2. En `_config.yml`, configura `url` y `baseurl` según el tipo de sitio:
   - Sitio de usuario (`USUARIO.github.io`): `url: "https://USUARIO.github.io"`
     y `baseurl: ""`.
   - Sitio de proyecto (`REPOSITORIO`): `url: "https://USUARIO.github.io"`
     y `baseurl: "/REPOSITORIO"`.
   Sustituye `USUARIO` y `REPOSITORIO` por los nombres reales, respetando
   mayúsculas y minúsculas.
3. En el repositorio, abre **Settings → Pages**, elige **Deploy from a branch**
   como fuente, selecciona la rama principal y la carpeta `/ (root)`, y guarda.
4. Espera a que termine el despliegue. La dirección aparecerá en esa misma
   sección. Los siguientes cambios en esa rama se publicarán automáticamente.

Si usas un dominio personalizado, configura `url` con ese dominio y ajusta
`baseurl` a la ruta desde la que se sirva el sitio. Consulta la
[documentación de GitHub Pages](https://docs.github.com/es/pages) para configurar
el dominio.

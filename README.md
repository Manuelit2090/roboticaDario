
## Post

Los post se crean usando la sintaxis de MDX. Requieren al inicio del archivo en el frontmatter configurar el post con la siguiente información.

```text
title: 'Titulo del post'
description: 'Descripción del post'
pubDate: 'Mar 09 2026'
heroImage: '../imagendelpost'
timeOfRead: "2-min"
author: "autor"
```

Dentro del proyecto encontrara el archivo `src/content.config.ts` que contiene el schema para la creación de post.

**Nota**: Se recomienda usar MDX en vez de su antecesor MD, ya que este permite el uso de componentes personalizados dentro de los post.


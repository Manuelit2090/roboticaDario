
# Pagina Robotica Dario de Bedout

Repositorio del proyecto de launding page del equipo de robotica

Dentro del proyecto se encuentra la pagina de inicio, contacto y el blog junto a las plantillas para el renderizado de sus post. 




## Instalación

El proyecto esta hecho usando Astro y Ts. 

Se requiere tener instalado previamente Node Js ultima versión ademas se recomienda usar el gestor de paquetes pnpm.


**Instalación de dependencias**
```bash
  pnpm install
```


**Correr proyecto en modo desarrollo**
```bash
  pnpm run dev
```

**Nota**: Se abrira el proyecto en el puerto 4321 de su computadora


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


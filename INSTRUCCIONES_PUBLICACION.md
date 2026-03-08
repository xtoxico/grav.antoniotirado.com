# Instrucciones de Publicación en Grav (Template Quark)

Este documento describe el proceso para publicar nuevo contenido en este blog basado en el CMS [Grav](https://getgrav.org/) utilizando el template **Quark**.

## 1. Estructura del Directorio de Páginas

El contenido de Grav se gestiona a través de archivos Markdown, y la estructura de navegación del sitio se refleja directamente en la estructura de carpetas dentro de:

```
config/www/user/pages/
```

En este proyecto, verás carpetas numeradas, como por ejemplo:
- `01.home`
- `02.proyectos`
- `03.ponencias`
- `04.inquietudes`
- `05.trayectoria`

El prefijo numérico (ej: `04.`) indica a Grav el **orden** en el que deben aparecer estas páginas en el menú de navegación principal. Si creas una nueva sección principal, debes seguir esta nomenclatura.

## 2. Cómo publicar un nuevo artículo (Post)

Para añadir un nuevo post, por ejemplo dentro de la sección **Inquietudes**, debes seguir estos pasos:

### Paso 1: Crear la subcarpeta
Navega hasta la sección deseada:
`config/www/user/pages/04.inquietudes/`

Crea una nueva carpeta con el título de tu artículo en minúsculas y separado por guiones (esto será la URL). Por ejemplo para "20 Pasos Hacia Delante":
`20-pasos-hacia-delante`

### Paso 2: Crear el archivo `item.md`
Dentro de la carpeta que acabas de crear, debes crear un archivo llamado siempre **`item.md`**.
*Nota: Se usa el término `item` porque así es como Quark (y Grav por defecto) identifica una entrada individual dentro de una colección de blog. La carpeta padre de la sección, en este caso `04.inquietudes`, contiene el archivo `blog.md`.*

### Paso 3: Añadir la cabecera YAML (Frontmatter)
Todo archivo Markdown en Grav debe comenzar con un bloque YAML delimitado por `---` para definir sus propiedades y metadatos. Un post mínimo debe tener el siguiente aspecto al principio de `item.md`:

```yaml
---
title: 'Título de mi gran artículo'
date: '2026-03-08 21:00'
taxonomy:
    category:
        - Inquietudes
    tag:
        - mi-etiqueta1
        - otra-etiqueta
---
```

**Explicación de variables clave:**
- `title`: El título visible de tu publicación.
- `date`: Fecha de publicación. Se usa para la ordenación en el listado del blog. Usa el formato `YYYY-MM-DD HH:mm`.
- `taxonomy`: Permite organizar por `category` y `tag`. Es importante que la categoría conincida con las categorías que el blog padre esté filtrando (generalmente el mismo nombre de la sección).

### Paso 4: Redactar el contenido
Debajo del segundo bloque `---`, puedes escribir tu artículo usando formato Markdown estándar (títulos con `#`, negritas con `**`, listas con `-`, etc.).

### Paso 5: Añadir imágenes y estandarizar formato (GUM: libros)
Si tu artículo incluye imágenes, la mejor práctica es guardarlas dentro de la misma carpeta que acabas de crear, junto al `item.md` (p. ej. `cover.jpg`, `intro.png`).

Para mostrarlas en el texto, usa la sintaxis estándar de Markdown.

**⚠️ Formato estándar para reseñas de Libros:**
Para mantener un diseño coherente en la lista de inquietudes y lecturas, cuando añadas la portada de un libro, utiliza la funcionalidad nativa de Grav para redimensionar la imagen automáticamente, evitando portadas desproporcionadamente grandes:

```markdown
![Portada del libro](cover.jpg?resize=300)
```
*Asegúrate de que tus notas para el libro cuenten con apartados con estructura markdown coherente como por ejemplo: `### Sinopsis` o listas enumeradas claras para destacar el foco del tema.*

## Resumen en comandos del terminal
Ejemplo de flujo completo en terminal para crear un post con imagen:

```bash
# 1. Navegar a la sección
cd config/www/user/pages/04.inquietudes

# 2. Crear la carpeta para el post y entrar en ella
mkdir mi-nuevo-post
cd mi-nuevo-post

# 3. Copiar aquí la imagen que vayas a usar
cp ~/Descargas/imagen.jpg cover.jpg

# 4. Crear y editar el archivo con el contenido markdown y frontmatter
nano item.md
```

¡Con esto, el nuevo post estará automáticamente publicado y visible en el sitio CMS sin necesidad de compilar o usar de base de datos!

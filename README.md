# Laboratorio #2 - HTML5 y CSS3
*Estudiante:* Isnayana Hernandez
*Cédula:* 8-1044-359

# Descripción del laboratorio

El presente laboratorio consiste en desarrollar diferentes ejemplos prácticos utilizando HTML5 y CSS3 para comprender la estructura de una página web y la manera en que se puede personalizar su apariencia mediante hojas de estilo.

Durante el desarrollo se trabajó con metadatos HTML, tablas, enlaces externos, elementos semánticos y selectores CSS. También se practicó la vinculación de archivos CSS externos, la incorporación de un icono para identificar las páginas en la pestaña del navegador y la organización de los archivos del proyecto en carpetas.

Los ejemplos realizados permiten comprender cómo se organiza el contenido de una página web, cómo se presenta la información mediante tablas y cómo se aplican estilos a diferentes elementos utilizando etiquetas, clases e identificadores.

# Objetivo general

Aplicar los fundamentos de HTML5 y CSS3 mediante la creación de páginas web que utilicen tablas, enlaces, elementos semánticos, metadatos y hojas de estilo externas.

- Identificar la estructura básica de un documento HTML5.
- Incorporar metadatos para describir e identificar las páginas web.
- Crear tablas utilizando etiquetas como `<table>`, `<tr>`, `<th>` y `<td>`.
- Implementar enlaces externos mediante la etiqueta `<a>`.
- Utilizar elementos semánticos como `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>` y `<footer>`.
- Aplicar estilos mediante selectores de etiquetas, clases e identificadores.
- Vincular archivos CSS externos con documentos HTML.
- Incorporar un favicon para identificar las páginas en la pestaña del navegador.
- Organizar los archivos y documentar el proyecto mediante un repositorio de GitHub.

# Detalles del laboratorio

## Metadatos y estructura básica de HTML5

Se utilizaron elementos dentro de la etiqueta `<head>` para definir información de las páginas, como la codificación de caracteres, la configuración de la vista para diferentes dispositivos, la descripción, las palabras clave, el autor y el título del documento.

También se incorporó el favicon mediante la etiqueta `<link>`, utilizando una imagen almacenada dentro de la carpeta `imagen/`.

**Evidencia de código y estructura HTML**

<img width="542" height="276" alt="Captura de pantalla 2026-10-10 232011" src="https://github.com/user-attachments/assets/e3e84505-6e0c-47a3-a6fa-62ae42601cdb" />

## Creación de la Tabla #1

Se desarrolló una tabla titulada **Informe de gastos de viaje**, organizada para presentar información correspondiente a las ciudades de Buenos Aires y Córdoba.

La tabla utiliza encabezados, filas y celdas para distribuir los datos relacionados con fechas, gastos de comida, hotel, transporte y subtotales. También se emplean atributos como `rowspan` para agrupar información dentro de una misma columna.

**Evidencia del resultado de la Tabla #1**

<img width="959" height="496" alt="Captura de pantalla 2026-10-10 232141" src="https://github.com/user-attachments/assets/034fda01-8c60-4b2f-ac31-15f027b178df" />

## Aplicación de CSS mediante un archivo externo

Se creó el archivo `estilosTabla.css` para definir la apariencia de la tabla principal. Mediante reglas CSS se modificaron aspectos como la tipografía, los colores, los bordes, el espaciado, la alineación del contenido y la presentación de los encabezados y subtotales.

El archivo CSS se vincula con `index.html` mediante la etiqueta `<link rel="stylesheet">`, lo que permite separar la estructura del contenido de su presentación visual.

**Evidencia de los estilos aplicados**

<img width="250" height="32" alt="Captura de pantalla 2026-10-10 232252" src="https://github.com/user-attachments/assets/bd3312e4-d322-4176-a490-6b4b4a5750ab" />

## Selectores CSS aplicados a párrafos

En el ejemplo correspondiente se trabajó con un selector CSS combinado para aplicar estilos a elementos `<strong>` que se encuentran dentro de un párrafo.

Se utilizaron propiedades para modificar el tamaño de la fuente, el tipo de letra, el color del texto y el color de fondo, demostrando cómo los selectores permiten personalizar elementos específicos de una página.

**Evidencia del ejemplo de selectores CSS**

<img width="494" height="132" alt="Captura de pantalla 2026-10-10 232446" src="https://github.com/user-attachments/assets/13ba764a-4bb0-4464-b9c6-163e70bc654b" />


## Enlaces externos y pie de página

Se creó un ejemplo práctico de navegación web mediante una sección que contiene un título, un párrafo informativo y un enlace externo de consulta académica.

El enlace utiliza los atributos `target="_blank"` y `rel="noopener"` para abrir el recurso en una nueva pestaña y aplicar una medida de seguridad relacionada con esa apertura. También se agregó un pie de página mediante la etiqueta `<footer>`.

**Evidencia del ejemplo de navegación web**

<img width="940" height="333" alt="Captura de pantalla 2026-10-10 232530" src="https://github.com/user-attachments/assets/a3baf7f9-656e-4aa6-8f19-7594531ab47d" />

## Estructura semántica de HTML5

Se desarrolló un ejemplo que utiliza diferentes elementos semánticos para organizar el contenido de una página web. Entre ellos se encuentran `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>` y `<footer>`.

Estos elementos permiten distribuir la información según su función dentro de la página, facilitando la organización del código y la comprensión de su estructura.

También se aplicaron estilos CSS para diferenciar visualmente las secciones mediante colores, bordes, márgenes y espacios internos.

**Evidencia del ejemplo de estructura semántica**

<img width="952" height="499" alt="Captura de pantalla 2026-10-10 232649" src="https://github.com/user-attachments/assets/12fe946e-4a37-43ae-8bdd-66a7e9f7da39" />

# Estructura del proyecto

El proyecto se organizó mediante documentos HTML, hojas de estilo CSS, una carpeta para el icono y un archivo de documentación.

```text
Laboratorio-HTML5-CSS3/
├── index.html
├── tabla2.html
├── ejemplo3.html
├── ejemplo4.html
├── ejemplo5.html
├── estilosTabla.css
├── estilosParrafos.css
├── README.md
└── imagen/
    └── icono.ico
```

## Descripción de los archivos y carpetas

- **index.html:** contiene la tabla principal del informe de gastos de viaje.
- **tabla2.html:** contiene el segundo ejemplo de tabla HTML con encabezados y estilos externos.
- **ejemplo3.html:** presenta el ejemplo de párrafos y selectores CSS.
- **ejemplo4.html:** contiene el ejemplo práctico de navegación web, enlaces externos y pie de página.
- **ejemplo5.html:** presenta una estructura web organizada mediante elementos semánticos de HTML5.
- **estilosTabla.css:** contiene los estilos utilizados en las tablas.
- **estilosParrafos.css:** contiene los estilos correspondientes al ejemplo de párrafos y selectores.
- **imagen/:** almacena los recursos gráficos utilizados por el proyecto.
- **icono.ico:** es el favicon utilizado para identificar las páginas en el navegador.
- **README.md:** contiene la documentación del laboratorio, sus objetivos, evidencias y tecnologías utilizadas.

# Procesos de ejecución y visualización

## Requisitos previos

Para visualizar los ejemplos desarrollados se necesita:

- Un equipo con un navegador web actualizado.
- Los archivos HTML y CSS del proyecto.
- La carpeta `imagen/` con el archivo del favicon.
- Un editor de código para consultar o modificar los archivos, si es necesario.

## Ejecución del proyecto

Como el laboratorio utiliza HTML5 y CSS3, **no es necesario utilizar WampServer ni ejecutar código PHP** para visualizar los ejemplos desarrollados.

Para abrir las páginas localmente:

1. Descargar o extraer la carpeta del proyecto.
2. Verificar que los archivos HTML, CSS y la carpeta `imagen/` estén organizados correctamente.
3. Localizar el archivo `index.html`.
4. Abrirlo con un navegador web.
5. Comprobar que la tabla principal se muestre correctamente y que se apliquen los estilos definidos en `estilosTabla.css`.
6. Abrir los archivos `tabla2.html`, `ejemplo3.html`, `ejemplo4.html` y `ejemplo5.html` para visualizar los demás ejemplos.
7. Verificar que los enlaces funcionen y que las hojas de estilo y el favicon se carguen correctamente.

# Tecnologías utilizadas

- **HTML5:** utilizado para crear la estructura de las páginas, las tablas, los enlaces, los metadatos y los elementos semánticos.
- **CSS3:** utilizado para personalizar la presentación de los elementos mediante colores, bordes, tipografías, márgenes, espaciado y selectores.
- **Favicon (.ico):** utilizado para identificar las páginas mediante un icono en la pestaña del navegador.
- **Navegador web:** utilizado para visualizar las páginas y comprobar su presentación y funcionamiento.
- **GitHub:** utilizado para alojar y compartir los archivos del proyecto en un repositorio.
- **Markdown:** utilizado para elaborar la documentación del laboratorio en el archivo `README.md`.

# Conclusión
El desarrollo de este laboratorio permitió reforzar los conocimientos fundamentales de HTML5 y CSS3 mediante la elaboración de tablas, la incorporación de enlaces y la organización del contenido con elementos semánticos.

Asimismo, se practicó la utilización de metadatos, la vinculación de hojas de estilo externas y la aplicación de selectores CSS para modificar la apariencia de los elementos de una página web. La incorporación de un favicon y la organización de los archivos en un repositorio contribuyeron a completar y documentar el proyecto.

En general, el laboratorio permitió comprender mejor la relación entre la estructura HTML y la presentación visual mediante CSS, además de fortalecer las habilidades necesarias para desarrollar páginas web organizadas y fáciles de mantener.

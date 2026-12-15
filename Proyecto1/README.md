# Danganronpa 1 FanWiki

Wiki no oficial sobre los personajes de Danganronpa: Trigger Happy Havoc.

Autor: Mario García Canca.

Web:
<https://dwavee.github.io/Lenguaje_De_Marcas/Proyecto1/index.html>

Canal RSS:
<https://dwavee.github.io/Lenguaje_De_Marcas/Proyecto1/feed.xml>


## API UTILIZADA

- **Nombre:** No le puse nombre, es una API propia.
- **Categoría:** no sale de la lista *Public APIs*: Se creo con ayuda de Copilot, con tu visto bueno. Es una "API" de Danganronpa en JSON.
- **Origen:** los datos los recopiló una Copilot tomando como referencia la wiki [Danganronpa Fandom](https://danganronpa.fandom.com/wiki/Danganronpa_Wiki). Cada personaje lleva en `profile.source` la página de la wiki de la que sale.
- **Mantenimiento:** Mantenida por mi en este repositorio.
- **Documentación:** [`datos/personajes.json`](datos/personajes.json). 
- **Condiciones de uso:** El contenido de la wiki de Fandom usa una licencia Creative Commons con atribución (CC BY-SA), y la web cumple con ella. Los personajes y las imágenes pertenecen a sus creadores. Es un proyecto de clase, no oficial y sin ánimo de lucro.
- **Peticiones:** No hay peticiones a una API externa. Debido a que "yo" cree la API. Los datos salen de datos/ y el contenido de las páginas sale de ese fichero.

## Tabla de campos generales

| Campo | Tipo | Qué es para quien lee | Cómo se marca |
|---|---|---|---|
| `id` | texto | Identificador del personaje | Nombre de su ficha (`fichas/id.html`) y de la carpeta de sus imágenes |
| `name` | texto | Nombre | `h1` en la ficha, `h3` en las tarjetas, `th` en la comparativa |
| `japaneseName` | texto | Nombre original | `dd` con `lang="ja"` |
| `game` / `gameTitle` | texto | Juego al que pertenece | Aparece en los textos y metadatos como *Danganronpa: Trigger Happy Havoc* |
| `talent` | texto | Talento | `dd` bajo «Talento» y `td` en la comparativa |
| `role` | texto cerrado | Papel en la historia | `dd` en los datos básicos de la ficha |
| `description` | texto | Descripción | `p` en la ficha y `meta description` de la página |
| `profile.birthday` | texto o `null` | Cumpleaños | `time` con `datetime="MM-DD"` |
| `profile.height` | lista de textos | Altura | `dd` en la ficha y `td` numérico en la comparativa |
| `profile.bloodType` | texto o `null` | Grupo sanguíneo | `dd`, con «No disponible» si es `null` |
| `profile.likes` / `dislikes` | listas de textos | Gustos y disgustos | `ul` con un `li` por elemento y `td` en la comparativa |
| `profile.personality` | texto | Personalidad | Se utiliza como descripción en las fichas |
| `profile.source` | URL | Página del personaje en la wiki | `a` con enlace externo |
| `fate.status` | texto cerrado | Si sobrevive, muere o continúa activo | `dd` en el destino y clase `superviviente` o `fallecido` en la comparativa |
| `fate.chapter` | número o `null` | Capítulo | `dd`, con «No aplica» si es `null` |
| `fate.role` | texto | Papel final | `dd` en la sección de destino |
| `fate.context` | texto o `null` | Contexto | `dd`, con «No aplica» si es `null` |

## Contenido del Proyecto
- **`assets`:** Carpeta de archivos, con imagenes y media.
- **`cc`:** Carpeta con el fichero dentro.
- **`datos`:** Carpeta con el JSON.
- **`fichas`:** Carpeta con las fichas.


- **`index.html`:** Página principal.

Página principal con su video de presentación y algunos personajes destacados. También tiene un énlace al catálogo.


- **`catalogo.html`:** Los 17 personajes.

Con un aviso de Spoilers, todas las tarjetas de los personajes, con su foto, nombre, talento y cumpleaños.


- **`fichas/`:** 17 fichas con la misma estructura.


Nombre con aviso de Spoilers, con los gustos, datos y destino de cada personaje, junto a una foto de como acaba el personaje al finalizar el juego.


- **`comparativa.html`:** Tabla de los 16 estudiantes.


Con el aviso de Spoiler, gran tabla con el nombre, talento, gustos, altura y destino de todos los personajes, menos 1.


- **`sobre-los-datos.html`:** Origen y licencia de los datos.


Información de los datos: Origen, licencia y atribución, fragmento de JSON y HTML.


- **`propuesta.html`:** Formulario.


Formulario para añadir un personaje nuevo a la web, con datos básicos del mismo, rol, perfil, descripción y contacto.


- **`feed.xml`:** Canal RSS 2.0.

## Decisiones de marcado

1. **`dl` o tabla en las fichas.** Utilicé `dl` porque cada dato es un par «nombre: valor», y reservé la tabla para la comparativa, que sí organiza varias filas y columnas.
2. **Cómo advertir los spoilers.** Las fichas y la comparativa muestran una advertencia visible antes de presentar el destino o el estado final.
3. **Vídeo de presentación.** El vídeo incrustado usa reproducción automática y silenciamiento para permitir su carga, incluye controles y ofrece un enlace alternativo a YouTube.
4. **Cumpleaños sin año.** Los datos no incluyen año, así que no se utiliza `type="date"`: el formulario pide mes y día, y las páginas usan `time` con `datetime="MM-DD"`.
5. **Navegación semántica.** Todas las páginas comparten el menú principal y usan `aria-current="page"` para señalar la sección activa.

## Diseño responsive

El CSS utiliza tres puntos de adaptación:

- Hasta 600 px se reorganizan el menú, las tarjetas y las cuadrículas para ocupar menos columnas o una sola columna.
- Hasta 900 px la tabla comparativa deja de verse como una tabla tradicional y convierte cada fila en un bloque vertical.
- Desde 901 px se aplican las reglas principales de escritorio.

Las imágenes utilizan `max-width: 100%` y `height: auto` para conservar sus proporciones. El diseño se comprobó especialmente a 360 px de ancho y se revisó el desbordamiento horizontal.

El sitio adapta automáticamente sus variables de color mediante `@media (prefers-color-scheme: dark)`.

## Evidencias

`assets/img/evidencias/`

![Portada-Movil-Claro](assets/img/evidencias/portada-movil-claro.png)

![Evidencia-Portada-Movil](assets/img/evidencias/ficha-movil-oscuro.png)

![Evidencia-Catálogo-Oscuro](assets/img/evidencias/catalogo-escritorio-oscuro.png)

![Tabla-Escritorio](assets/img/evidencias/tabla-escritorio.png)

![Tabla-Movil](assets/img/evidencias/tabla-movil.png)

![Evidencia Canal](assets/img/evidencias/canal.jpg)


## Validación

![Validación](assets/img/evidencias/html-validacion-index.png)

![Validación](assets/img/evidencias/html-valdiacion-comparativa.png)

![Validación](assets/img/evidencias/html-validacion-catalogo.png)

![Validación](assets/img/evidencias/css-validacion.png)


## La paleta de colores

Los colores se definen mediante variables CSS en `:root`. El modo oscuro se activa automáticamente con `@media (prefers-color-scheme: dark)`.

| Variable | Modo claro | Modo oscuro | Uso |
|---|---|---|---|
| `--color-texto` | `#3e2a3e` | `white` | Texto general |
| `--color-fondo` | `#ffeafb` | `#473741` | Color base del fondo |
| `--degradado-fondo` | `linear-gradient(to bottom right, #ffeafb, #fceff8)` | `linear-gradient(to bottom right, #473741 0%, #614558 100%)` | Fondo degradado de las páginas |
| `--fondo-tarjeta` | `#ffffff` | `#E8DCE8` | Fondo de tarjetas |
| `--rosa-fuerte` | `#42062e` | `#42062e` | Bordes principales |
| `--borde-web` | `#42062e` | `white` | Borde exterior y algunos elementos |
| `--rosa` | `#FF25B6` | `#FF25B6` | Títulos, enlaces y efectos |
| `--rojo` | `#FF0000` | `#FF0000` | Color rojo de destacados |
| `--sombra` | `#FF25B6` | `white` | Sombras y resplandores |
| `--texto-modo-oscuro-bordes` | `rgb(0, 0, 0)` | `white` | Bordes y textos que cambian según el tema |
| `--texto-modo-oscuro2` | `white` | `black` | Color alternativo de texto |
| `--texto-negro` | `black` | `black` | Texto que se mantiene negro |


## Tipografías

- **Títulos:** *Poor Richard*, cargada desde `assets/media/fonts/poor-richard.ttf`, con una fuente serif alternativa.
- **Texto general:** *Exo 2*, cargada desde `assets/media/fonts/Exo2-Regular.ttf`, con una fuente sans-serif alternativa.

## Decisiones de diseño

1. **Adaptación por tamaños de pantalla.** Las reglas para móvil vamos a decir que debi de leerlas antes... La Web esta preparada para escritorio y adaptada para tablet y movil, al reves vaya.

2. **Catálogo en cuadrícula.** En escritorio, las tarjetas de estudiantes se distribuyen en cuatro columnas. En pantallas de hasta 600 px, el catálogo pasa a una sola columna.
3. **Fichas de personaje.** En escritorio, la sección de descripción distribuye el texto y la imagen en dos columnas. En móvil se reorganiza en una sola columna. La información de la ficha también pasa a una columna en pantallas pequeñas.
4. **Tabla comparativa adaptable.** Hasta 900 px, cada fila se presenta como un bloque vertical y se oculta la cabecera de tabla. Las celdas muestran su etiqueta mediante `data-label` y `content: attr(data-label)`.
5. **Cabecera adaptable.** La cabecera se muestra en columna en pantallas de hasta 600 px y utiliza `fondo_cabecera2.jpeg` como imagen de fondo.
6. **Imágenes y contenido.** Las imágenes se limitan al ancho disponible y conservan sus proporciones mediante `max-width: 100%` y `height: auto`. También se revisaron las cuadrículas y las tablas para facilitar su visualización en móvil.
7. **Modo claro y oscuro automáticos.** El tema sigue la preferencia del sistema mediante `prefers-color-scheme`.
8. **Interacción y teclado.** Enlaces y controles tienen estilos de foco con `:focus-visible`; las tarjetas y algunos elementos incluyen efectos visuales al pasar el cursor.

## Cierre

En el repositorio conviven HTML5, CSS, JSON y el canal de sindicación RSS en XML, además de las imágenes que acompañan a las páginas. El HTML organiza el contenido, el CSS controla su presentación y el JSON mantiene los datos reutilizables.

Una decisión de marcado de mi web es el uso de `<time datetime="MM-DD">` para los cumpleaños sin año de los personajes y `<figure>` con `<figcaption>` para asociar cada imagen a su pie de foto.

En HTML 4.01 o XHTML 1.0 no existía un elemento específico para fechas ni una etiqueta nativa que vinculara semánticamente una imagen con su leyenda, por lo que había que recurrir a `<span>`, `<p>` o `<div>` con clases. Con HTML5 se gana semántica nativa legible tanto por navegadores como por lectores de pantalla y un código más limpio y expresivo.

Para el canal se usó RSS 2.0 porque su estructura es sencilla, directa y ampliamente compatible con cualquier lector de feeds. Está ubicado como `feed.xml` en la raíz del proyecto y enlazado desde el `<head>` de `index.html` para que los lectores lo detecten automáticamente.

Suscribirse al canal tiene sentido para visitantes interesados en Danganronpa que quieran recibir avisos cuando se actualicen las fichas o se añadan personajes.
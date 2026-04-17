# imwr

Indie Málaga WebRing (imwr) es un anillo web, o *webring*, constituido por desarrolladores y creativos malagueños. Su objetivo es motivar a más personas a crear su página web para conectar a través de un Internet más descentralizado y personal. En este anillo son bienvenidos los portfolios y páginas web hechas a mano de programador@s, bloguer@s y artistas que tengan alguna relación con Málaga.

## Cómo unirse

Para añadir tu página web al anillo, debe cumplir estas condiciones:

1. **Debe ser una página personal**. Aunque sea con un pseudónimo. Preferiblemente, debe haber alguna parte, por pequeña que sea, que hable de quién es el autor. No puede ser la página de una empresa o un producto.
1. Actualmente no se exigirá que tenga un dominio propio, pero esto podría pasar a ser un requisito en el futuro.
1. **Debe estar escrita a mano**. No se aceptarán webs hechas con herramientas no-code (canva, wordpress, etc).
1. **Debe tener una actividad propia**. Esto significa que debe presentar artículos, fotografías, wikis, código... páginas de contenido propio en general. No se aceptarán webs que sean una mera colección de enlaces a redes sociales o currículums encubiertos.
1. **Debe actualizarse con una mínima frecuencia**. Si hay indicios de que alguna página haya sido abandonada, se contactará con el propietario y se eliminará en caso de confirmación o falta de respuesta, tras un periodo prudencial.
1. Finalmente, **debe referenciar el anillo web** en algún lugar visible, como el pie o la barra de navegación, cómo mínimo de la página principal.

    ```html
    <a href="https://imwr.net/#your-id-here" target="_blank" rel="noopener">imwr</a>
    ```

    El uso de minúsculas (`imwr` y no `IMWR`) es obligatorio. El estilo (fuente tipográfica, color) queda a elección del sitio.

    Esta referencia debe existir en la página web en el momento de abrir la PR, o de lo contrario ésta será rechazada.
1. La PR debe consistir en una modificación del `index.html`, añadiendo un elemento a la lista con los enlaces al sitio web.
   - Opcionalmente, pueden añadirse también sus feeds RSS y/o TWTXT. De añadirlos, deberán usar las clases `feed-rss` y/o `feed-twtxt`.

# Generador de Historias de Instagram

La versión simple de mis generadores de historias: cargás una foto, le ponés un texto con estilo y descargás la imagen lista para subir.

**Probalo acá:** https://famatias.github.io/Generador-de-historias-simple/

## Cómo se usa

1. Cargás una imagen de fondo. Se recorta sola al formato historia (360×640, proporción 9:16).
2. Escribís tu mensaje y elegís fuente (diez opciones, de Inter a Pacifico y Playfair Display), color, tamaño y posición del texto (arriba, centro o abajo).
3. Elegís un efecto de animación (fade in, deslizar hacia arriba, máquina de escribir, rebote o giro) y lo previsualizás.
4. Descargás el resultado como PNG.

Todo pasa en tu navegador: la foto no se sube a ningún servidor.

## Un detalle honesto

La animación se ve en la previsualización, pero el archivo que baja es una imagen PNG fija, con el texto ya puesto. Si querés la historia animada de verdad, para eso hice el generador de videos.

## Tecnologías

Un solo `index.html` con Tailwind y Google Fonts por CDN, y canvas para componer la imagen. Sin cuentas, sin claves y sin nada que instalar.

# El mundo del capitaloceno

Sitio de recursos del taller **«Pensar el capitaloceno desde las manifestaciones culturales»**, del área Culturas y Mundo Contemporáneo (CIIE · Dirección de Formación Docente Permanente · DGCyE, Provincia de Buenos Aires).

La portada muestra solo un globo terráqueo en 3D con las salas en órbita. Cada sala se abre en una pestaña nueva (`?sala=e1`, `?sala=biblio`, etc.) y reúne un tipo de recurso:

- La propuesta, los tres encuentros y el trabajo final
- Casos de conflicto ambiental, ambientalismo popular, mapas y observatorios
- Canciones y música, arte y fotografía, literatura y manifiestos, lecturas y conceptos
- Documentos de apoyo, bibliografía (APA) y galería de imágenes
- Un buscador: se escribe, se presiona Enter y los resultados se abren en una pestaña nueva (`?buscar=palabra`)

## Juego: Huellas del capitaloceno

`mision.html` es un juego de ocho misiones para grupos (idea inspirada en «Rastros de la nube»). Cada misión abre un recurso del taller y pide observar, verificar con una pregunta de opción múltiple y reflexionar. Al completarla se gana una pieza de una frase, que se arma entre todos en la Sala de comando. Incluye una guía para quien coordina. El avance se guarda solo en el dispositivo (localStorage).

Las preguntas de verificación se escribieron a partir de la lectura de cada fuente: los casos de la Ley de Bosques, la cuenca Matanza-Riachuelo y el relleno del CEAMSE; el sitio del OCMAL; la muestra ¡Basta! del Museo Moderno; la nota de Agencia Tierra Viva sobre el discurso de Rita Segato; el manifiesto de mujeres indígenas de Brasil (2021) y Canciones urgentes para mi tierra.

## Enlaces

- Sitio publicado: https://casa-del-capitaloceno-ciie.vercel.app
- Sitio del taller (propuesta paso a paso): https://pensar-el-capitaloceno-ciie.vercel.app
- Sitio original: https://sites.google.com/view/pensar-el-capitaloceno-mc/página-principal

## Cómo está hecho

La página es `index.html`, sin instalación ni compilación. El globo en 3D usa la biblioteca [globe.gl](https://github.com/vasturiano/globe.gl) (licencia MIT), guardada en `vendor/` junto con el contorno de los continentes (`vendor/tierra.json`, de Natural Earth vía world-atlas). Si el navegador no puede mostrar 3D, aparece un globo dibujado. Los recursos están en la lista `R` y las salas en la lista `SALAS`, dentro del mismo archivo. Para sumar un recurso, se agrega una línea a `R` indicando en qué salas aparece.

Colores y tipografía de la identidad DGCyE: celeste #00B1C7, gris #414042, magenta #E5177E y Encode Sans.

Las imágenes de las salas y de la galería fueron generadas con inteligencia artificial para ilustrar los ejes del taller; no muestran lugares reales.

Diseño inspirado en [Escuela Bilateria](https://jjdeharo.github.io/), de Juan José de Haro.

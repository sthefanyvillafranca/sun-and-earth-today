# ☀️ The Sun and the Earth, today

<p align="center">
  <img src="docs/inicio.jpg" width="100%" alt="El Sol, la Tierra y Marte en 3D sobre un fondo de estrellas, con el título «El Sol y la Tierra, hoy»" />
</p>

Una web en 3D donde el Sol, la Tierra y Marte se ven como están hoy. Nada está dibujado a mano: lo que ves se fotografió desde la órbita en las últimas horas.

> *A 3D web page showing the Sun, the Earth and Mars as they are today. Nothing is hand-drawn: what you see was photographed from orbit in the last few hours.*

**[▶ Verlo en directo · *See it live*](https://sthefanyvillafranca.github.io/sun-and-earth-today/)**

## De dónde sale cada imagen

| Lo que ves | Fuente |
|---|---|
| El Sol en luz ultravioleta (30,4 nm) | NOAA · satélite GOES-19, instrumento SUVI |
| Las nubes de la Tierra | NASA GIBS · VIIRS |
| La superficie de la Tierra | NASA Earth Observatory |
| Marte | Solar System Scope (CC BY 4.0) |

<p align="center">
  <img src="docs/sol.jpg" width="100%" alt="Primer plano del Sol en ultravioleta junto al texto «El Sol, hace unos minutos»" />
</p>

Al deslizar, la página se acerca a cada uno. Las regiones brillantes del Sol son tormentas magnéticas: nadie las puso ahí, salen de la física del plasma. El Sol y las nubes de la Tierra son imágenes de hoy; Marte es un mapa, y la página lo avisa.

## ¿Y si tú pusieras las reglas?

El recorrido termina con una pregunta y dos controles: uno mueve la Tierra y otro mueve Marte, más cerca o más lejos del Sol. Desde ahí ya no son fotos: es un modelo sencillo, y la página lo dice.

> *The tour ends with a question and two sliders: one moves the Earth and the other moves Mars, closer to the Sun or farther away. From there on it is no longer photographs but a simple model, and the page says so.*

<p align="center">
  <img src="docs/mueve-la-tierra.jpg" width="100%" alt="La Tierra a 1,04 UA del Sol, con el hielo bajando desde los polos, junto al control de distancia y un dato científico" />
</p>

Con cada paso del control cambian tres cosas:

- **El planeta.** La Tierra se hiela o pierde sus mares; a Marte le crecen o se le borran los casquetes polares.
- **Las lecturas.** Distancia en kilómetros, lo que tarda la luz en llegar, la luz recibida, la duración del año y la temperatura media.
- **Un dato científico** que habla del cambio que acabas de hacer, con sus cifras. Por ejemplo: quitarle un 6 % de luz a la Tierra es volver al Sol de hace unos 700 millones de años, la época en que se heló casi entera.

<p align="center">
  <img src="docs/mueve-marte.jpg" width="100%" alt="Marte a 1,75 UA del Sol, con el casquete polar más grande, junto al control de distancia y un dato sobre el Marte antiguo" />
</p>

### Qué es exacto y qué es una estimación

| | |
|---|---|
| **Exacto** | La luz recibida (cae con el cuadrado de la distancia), la duración del año (tercera ley de Kepler), las distancias y el tiempo de la luz. |
| **Estimación** | La temperatura media y el hielo. Es un modelo sencillo, ajustado a los umbrales que dan los modelos climáticos completos; no es una predicción. |

### De dónde salen los datos

| Dato | Fuente |
|---|---|
| Órbitas, luz recibida, temperaturas y presión de los planetas | NASA Planetary Fact Sheets y NASA Science |
| La Tierra se hiela entera con un 6–10 % menos de luz | Voigt y Marotzke (2010); Yang et al. (2012) |
| Efecto invernadero desbocado entre 0,95 y 0,99 UA | Kopparapu et al. (2013); Leconte et al. (2013) |
| Cuánto brillaba y brillará el Sol | Gough (1981) |
| El dióxido de carbono que le queda a Marte | Jakosky y Edwards (2018) |
| El hielo del polo sur de Marte | Plaut et al. (2007), radar de Mars Express |

## Hecho con

- **Three.js** (WebGL) para la escena 3D.
- **GSAP** para las animaciones al deslizar.
- En español y en inglés, con un botón para cambiar de idioma.

Este repositorio contiene la versión publicada de la web, que sirve GitHub Pages.

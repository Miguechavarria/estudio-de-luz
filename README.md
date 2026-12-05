# Estudio de Luz

Herramienta **gratuita** para ilustradores que saben la teoría de luz y sombra pero les cuesta *imaginar* el punto de luz y cómo afecta a las formas.

**Úsala aquí:** https://Miguechavarria.github.io/estudio-de-luz/

## Qué hace

- **Figuras 3D articuladas**: maniquí de hombre, mujer y niño, y cuerpos anatómicos de hombre y mujer. Todos los que quieras, con manos de 3 falanges por dedo. Haz clic en cualquier parte y gírala. Cambia el cuerpo de una figura sin perder su pose para comparar proporciones.
- **Formas para estudiar**: cabeza escaneada, esfera, cubo, cilindro, cono, dona, nudo y bodegón.
- **Poses**: 12 poses dinámicas, 7 formas de mano y **pose desde una foto o un boceto** (la detección corre en tu navegador; la imagen no se sube a ningún lado). Si la imagen tiene varias figuras, arrastra un recuadro sobre cada una y se crea un maniquí con su pose.
- **Luces que mueves con el ratón**: sol, foco, bombilla, contraluz, ambiente, hemisférica y **fuego**.
- **Fuego simulado como gas real**: sube por flotación, rodea los dedos y escapa por los huecos al cerrar la mano, y se aplasta bajo un pie.
- **Para estudiar**: material *toon* de 2 o 3 tonos (ves exactamente dónde cae la línea de sombra), vista en grises, oclusión ambiental y rebote de luz.
- **Cámara como de verdad**: lentes de 8 a 300 mm (gran angular, normal, retrato, tele), ojo de pez real con distorsión de barril e inclinación (dutch angle). "Mantener encuadre" mueve la cámara al cambiar de lente para ver solo el cambio de perspectiva.
- **Escenas editables**: clic en cualquier objeto (armas, formas, puntos de la cadena) y muévelo, gíralo o escálalo con W / E / R. Guarda y abre la escena entera en un archivo `.json`, o ábrela con `?escena=escenas/archivo.json`.
- Esquemas clásicos (Rembrandt, split, mariposa, contraluz, tres puntos…) y cámaras predefinidas (frontal, laterales, superior, trasera, 3/4).

## Usarla sin internet

Es un solo archivo, `index.html`. Necesita internet la primera vez para descargar three.js, los modelos y el detector de poses desde CDNs públicos.

## Créditos

- [three.js](https://threejs.org) (MIT), modelos de ejemplo de three.js: maniquí **Xbot** (Mixamo) y cabeza de **Lee Perry-Smith** ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)).
- Cuerpos anatómicos: [Universal Base Characters](https://quaternius.com/packs/universalbasecharacters.html) de **Quaternius** (CC0).
- [MediaPipe Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) (Apache 2.0).
- Fuego basado en *Visual Simulation of Smoke* (Fedkiw, Stam y Jensen, SIGGRAPH 2001).

## Licencia

Código bajo licencia MIT: úsalo, cópialo y modifícalo libremente.

# Cocina de ladrillo 3D

Modelo 3D interactivo de una cocina industrial con ladrillo visto, hecho a partir de un plano dibujado a mano.
Es una página estática (un solo `index.html` + three.js r128 incluido), sin build ni dependencias externas.

## Qué incluye

- Cuatro vistas: **Como el dibujo** (isométrica), **Girar**, **Desde arriba** y **Recorrer** (W A S D o flechas, también botones táctiles).
- **Modo plano**: pasa el modelo a líneas, como un dibujo técnico.
- **Lámparas**: enciende y apaga colgantes y reflectores.
- **Materiales**: recorrido de a un material por vez. La cámara viaja hasta el objeto (sin atravesar los muebles), lo deja en primer plano con una marca, oscurece el resto de la cocina y muestra su nombre, color, descripción y marcas sugeridas.
  - Se avanza y retrocede con las flechas ‹ › de la pantalla, con las flechas del teclado o con un deslizamiento rápido del dedo. Al llegar al final vuelve al primero.
  - Tocá el contador ("5 / 23") para abrir la lista y saltar directo a cualquier material.
  - Arrastrando (lento) se gira un poco la vista alrededor del objeto; al soltar, vuelve sola al encuadre.
  - El botón ▶ reproduce el recorrido automáticamente (espera más en los textos largos); ❚❚ lo pausa.
  - El botón de enlace copia la dirección del material que estás viendo. Cualquier dirección con `#` abre directo en ese material, por ejemplo `.../index.html#heladera`.
  - Se sale con el mismo botón **Materiales**, con otra vista o con Esc.
  - Marcas: las sugerencias (Palmar y Fantini de Córdoba, Tector–Holcim de Malagueño, Sikaguard, San Lorenzo, Dekton Cosentino, Johnson Acero, FV, Faplac, Samsung/Drean, Morelli/Maraldi, Spar/TST, Tersuave/Sinteplast/Alba) son referencias; conviene confirmar disponibilidad y equivalencia de color en los corralones de Río Cuarto antes de cotizar. Se editan en la lista `STOPS` de `index.html`.
  - **Filtro por categorías**: arriba de la ficha hay botones (Revestimientos, Piedra, Muebles, Herrería y aberturas, Herrajes, Pintura, Artefactos, Bachas y grifería, Iluminación) con la cantidad de materiales de cada una. Al elegir una, las flechas, el reproductor y la lista recorren solo esos materiales. Un material puede estar en varias categorías (por ejemplo, una puerta es herrería, herraje y pintura). Se editan en `CATOF` de `index.html`.
- **Personas** (botón *Personas* para activarlas o quitarlas): un chef que revuelve la olla, usa el horno, la plancha, la canilla, la heladera y la alacena (los **abre de verdad**: puertas de heladera y alacena, puerta del horno que baja y chorro de agua), y una persona que empaqueta viandas y las lleva al **living** (puerta corrediza de dos hojas), al **patio** (puerta corrediza) y sale por la **puerta negra**, que abre hacia afuera, y vuelve con un paquete. Al cruzar cada abertura desaparecen contra el living, el patio o la calle. Los recorridos están en `actors` de `index.html`.
- **Celulares**: el menú de materiales se adapta solo a la pantalla (en vertical la ficha ocupa todo el ancho, con botones grandes abajo; en horizontal queda compacta; la lista se abre como panel; las categorías se desplazan con el dedo).
- Frente de piedra (Dekton) detrás de las mesadas contra pared; ladrillo visto en el resto. Mesada, frente y alféizar comparten la misma piedra, con el veteado mapeado en metros reales para que coincidan.
- Dos bachas de embutir de inox con dos piletas de 18 cm, borde y desagüe, cortadas en la mesada, y **la misma grifería** monocomando de pico alto en ambas.
- Cada material del recorrido lleva marca sugerida (heladera, cocina, lavavajillas, campana, bachas, grifería, luminarias, herrajes) y hay un paso de **Pintura del acero** con tipo y marca; el hidrorrepelente del ladrillo figura en el paso del ladrillo.
- Sector de empaquetado de viandas y estantería con batería de cocina.
- Techo industrial: losa de hormigón visto, vigas IPN negras, bandeja portacables galvanizada (se ve en Recorrer y al girar a baja altura; se oculta en las vistas desde arriba).
- Puerta corrediza con vista al patio y puerta industrial de dos hojas con vista al living.

## Ver en local

Abrí `index.html` con doble clic, o levantá un servidor simple:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Publicar con GitHub Pages

1. Creá un repositorio nuevo en GitHub (por ejemplo `cocina-ladrillo-3d`), público.
2. Subí todo el contenido de esta carpeta a la raíz del repositorio (arrastrando los archivos en la web, o con `git`):

   ```bash
   git init
   git add .
   git commit -m "Cocina de ladrillo 3D"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/cocina-ladrillo-3d.git
   git push -u origin main
   ```

3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`, y **Save**.
4. En uno o dos minutos queda en `https://TU-USUARIO.github.io/cocina-ladrillo-3d/`.

## Estructura

```
index.html                 la aplicación completa (HTML + CSS + JS)
vendor/three.min.js        three.js r128
vendor/LICENSE-three.txt   licencia MIT de three.js
.nojekyll                  evita que GitHub Pages procese el sitio con Jekyll
```

## Notas

- Medidas en metros, estimadas del dibujo: 7,8 m de largo, 3,7 m de ancho y 2,65 m de alto.
- Los códigos de color y las referencias comerciales son aproximados: contrastar siempre con muestra física y verificar disponibilidad local.
- Necesita un navegador con WebGL (cualquiera actual).

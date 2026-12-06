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
- **Personas** (al abrir la página **arranca sin gente**: hay que tocar el botón *Personas* para activarlas, y se quitan con el mismo botón): un chef que revuelve la olla, usa el horno, la plancha, la canilla, la heladera y la alacena (los **abre de verdad**), y una persona que empaqueta viandas. Caminan con giros suaves, frenan al llegar y tienen pequeños movimientos de reposo (respiración, miradas).
  - **Estilo arcilla 3D**: todas las figuras (chef, empaquetadora y chicos) son redondeadas y mates, con cabeza grande, ojos de punto, sonrisa, manos de muñeco, pantalón ancho con botamanga doblada y zapatillas con suela. En *Modo plano* cada pieza lleva contorno oscuro. Se editan en `person()` y en los colores de `chefA`, `packA`, `boyA` y `girlA` de `index.html`.
  - **Empaquetado**: arma la vianda con las manos sobre la mesada (espátula, termoselladora, etiquetadora), **extiende los brazos hacia la bolsa, la toma con las dos manos** y la lleva al **living** (puerta corrediza tipo granero) o al **patio** (puerta corrediza). Las manos siguen a la bolsa en todo momento (cinemática inversa de dos huesos), también al tomar una vianda de la pila y al reponerla.
  - **Puerta negra**: se usa solamente para **salir llevando un pedido**; vuelve con las manos libres.
  - **Visitas de los chicos**: cada tanto entran un **nene de 9 años y una nena de 8** (por el living o por el patio), **ríen al entrar**, caminan por los pasillos sin atravesar muebles hasta el chef o hasta quien empaqueta, le **hacen una pregunta** (globo de diálogo), reciben la respuesta y salen de nuevo al patio o al living. La persona consultada interrumpe lo que hace, se gira hacia ellos y retoma después. Las frases están en `QC`, `QP` y `QG`.
  - **La pareja se cruza**: cada tanto, en un cruce de pasillos (esquina de los dos pasillos, frente al patio o pasillo del empaquetado), el cocinero y quien empaqueta se detienen y **se hacen preguntas sobre los pedidos** (globos de diálogo, frases en `CQ`) o **se dan un beso** (con corazones y sonido, frases en `CK`). Después vuelven a lo que hacían.
  - Al cruzar cada abertura desaparecen contra el living, el patio o la calle. Los recorridos están en `packPlan` y en `actors` de `index.html`.
- **Sonido** (botón 🔊): sintetizado con Web Audio, sin archivos. Se escucha cuando están activadas las **Personas**. Incluye eco de cocina con paredes duras, zumbido de la heladera y aire de ambiente; olla con murmullo grave, burbujas que revientan y vapor; cuchara y metal con parciales que se apagan a distinta velocidad; plancha con base de fritura y gotitas de aceite que chisporrotean; canilla con chorro, chapoteo en la bacha y gotas; **pasos** sobre piso duro (más livianos y agudos los de los chicos); puertas corredizas que ruedan sobre el riel, heladera con el "pop" del burlete, horno con bisagra metálica, alacena de madera con imán y puerta negra que chilla; al empaquetar, papel, golpecitos, termoselladora y etiquetadora.
  - **Risa de los chicos**: voz sintetizada con fuente glótica y formantes de vocal abierta. Inhalan, hacen "ja-ja-ja" que se espacia y baja de tono, y terminan con un suspiro. Además hacen **risitas** cuando la nena pide quedarse, cuando el nene escucha la respuesta y al salir. El nene tiene la voz más grave y la nena más aguda (`vf` en `index.html`).
  - Es posicional (se escucha más fuerte y del lado correcto según dónde esté la cámara). Por política de los navegadores empieza con el **primer toque** en la pantalla.
- **Celulares**: la ficha de materiales se adapta al ancho y al alto de cada pantalla y queda **abajo y al centro**. En horizontal es compacta (descripción y marcas en dos columnas, flechas a los lados); en vertical ocupa el ancho con botones grandes abajo. Las categorías se despliegan con el botón de filtro. La cámara centra el material en el espacio que queda libre entre la barra de arriba y la ficha, y se aleja si ese espacio es chico, para que el material se vea siempre.
- Frente de piedra (Dekton) detrás de las mesadas contra pared; ladrillo visto en el resto. Mesada, frente y alféizar comparten la misma piedra, con el veteado mapeado en metros reales para que coincidan.
- Dos bachas de embutir de inox con dos piletas de 18 cm, borde y desagüe, cortadas en la mesada, y **la misma grifería** monocomando de pico alto en ambas.
- Cada material del recorrido lleva marca sugerida (heladera, cocina, lavavajillas, campana, bachas, grifería, luminarias, herrajes) y hay un paso de **Pintura del acero** con tipo y marca; el hidrorrepelente del ladrillo figura en el paso del ladrillo.
- Sector de empaquetado de viandas y estantería con batería de cocina.
- Techo industrial: losa de hormigón visto, vigas IPN negras, bandeja portacables galvanizada (se ve en Recorrer y al girar a baja altura; se oculta en las vistas desde arriba).
- Puerta corrediza con vista al patio y **puerta industrial tipo granero** hacia el living: una sola hoja de acero y vidrio colgada de un riel **por fuera de la cocina**, que corre hacia un costado y queda sobresaliendo del muro del lado del living (riel con separadores, colgadores con rueda, guía de piso y tiradores en caras opuestas, sin roces). Desde la ficha «Puerta industrial» se ve desde el living y la hoja se abre y cierra sola.
- **Planta de 4,20 m de ancho**: mueble de fondo, isla y mueble del frente de 0,60 m, con dos pasillos de 1,20 m donde pasan dos personas sin molestarse.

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

- Medidas en metros, estimadas del dibujo: 7,8 m de largo, 4,2 m de ancho y 2,65 m de alto.
- Los códigos de color y las referencias comerciales son aproximados: contrastar siempre con muestra física y verificar disponibilidad local.
- Necesita un navegador con WebGL (cualquiera actual).

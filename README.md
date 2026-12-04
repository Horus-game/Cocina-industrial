# Cocina de ladrillo 3D

Modelo 3D interactivo de una cocina industrial con ladrillo visto, hecho a partir de un plano dibujado a mano.
Es una página estática (un solo `index.html` + three.js r128 incluido), sin build ni dependencias externas.

## Qué incluye

- Cuatro vistas: **Como el dibujo** (isométrica), **Girar**, **Desde arriba** y **Recorrer** (W A S D o flechas, también botones táctiles).
- **Modo plano**: pasa el modelo a líneas, como un dibujo técnico.
- **Lámparas**: enciende y apaga colgantes y reflectores.
- **Materiales**: recorrido de a un material por vez. La cámara se acerca al objeto y muestra su nombre, color y referencia comercial (Egger, Dekton, inox AISI 304, acero RAL 9005, porcelanato San Lorenzo). Se avanza y retrocede con las flechas ‹ ›, con las flechas del teclado o deslizando el dedo; al llegar al final vuelve al primero. Se sale con el mismo botón **Materiales** o con Esc.
- Frente de piedra (Dekton) detrás de las mesadas contra pared; ladrillo visto en el resto.
- Sector de empaquetado de viandas y estantería con batería de cocina.
- Techo industrial: losa de hormigón visto, vigas IPN negras, bandeja portacables y conducto galvanizado (se ve en Recorrer y al girar a baja altura; se oculta en las vistas desde arriba).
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

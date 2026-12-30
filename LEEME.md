# Negocio 9: PDFs hechos con IA — Kit de lanzamiento

Este es tu kit para lanzar el producto digital que elegiste: **"IA en tu trabajo, sin vueltas"**, una guía práctica en PDF con 47 prompts para usar en el trabajo. Mercado: hispano completo (LatAm + España), en español neutro. Cobro: Hotmart (recomendado) o Mercado Pago. Presupuesto inicial: $0 en anuncios, solo contenido orgánico.

## Mapa de archivos

```
negocio-9-pdf-ia/
├── LEEME.md                              ← este instructivo
├── producto/
│   ├── IA-en-tu-trabajo-sin-vueltas.pdf  ← EL PRODUCTO (33 páginas, listo para subir)
│   ├── IA-en-tu-trabajo-sin-vueltas.html ← fuente editable del PDF
│   ├── IA-en-tu-trabajo-sin-vueltas-oscuro.pdf  ← versión 2: diseño oscuro (21 páginas, mismo contenido)
│   ├── IA-en-tu-trabajo-sin-vueltas-oscuro.html ← fuente editable de la versión oscura
│   ├── portada.jpg                       ← portada de la versión clásica
│   └── portada-oscuro.jpg                ← portada de la versión oscura
├── web/
│   ├── index.html                        ← página de ventas lista para publicar (diseño oscuro, muestra la versión oscura)
│   ├── portada-oscuro.jpg                ← portada que usa la página de ventas
│   └── portada.jpg                       ← portada de la versión clásica (no la usa la página)
├── textos/
│   └── ficha-kiwify-hotmart.md           ← nombre, descripciones, precio, email, términos
└── marketing/
    └── plan-contenido-14-dias.md         ← calendario de posts, guiones, DM y métricas
```

## Checklist de lanzamiento (orden recomendado)

### Paso 1 · Personalizar los textos (15 min)
Ya completé el autor (Marcos Inzaurralde) y el email de contacto (marcosinzaurralde1995@gmail.com) en la ficha y en la guía oscura. Si querés, abrí con un editor de texto (`textos/ficha-kiwify-hotmart.md` y `web/index.html`) y revisá:
- El precio, si no querés ARS 7.900 / USD 7.
- Pendiente: los dos botones de `web/index.html` (`href="#comprar"`). Cuando tengas el link de Kiwify/Hotmart, pegalo ahí. Hay dos (uno en la portada, uno en la sección "Empezá hoy mismo"). Hoy no cobran.
- Si no vas a usar el precio tachado, borrá la línea `<div class="cross">Precio de lista: $12.900</div>`.

Opcional: si cambiás algo en el HTML del producto, generá el PDF de nuevo (ver "Cómo regenerar el PDF").

### Paso 2 · Crear la cuenta y el producto (30-45 min)
1. Entrá a **kiwify.com.ar** (o **kiwify.com**) o **hotmart.com** y creá la cuenta de vendedor. Completá tus datos fiscales y la cuenta de cobro. Elegí la que te deje cobrar en Argentina con los datos que tengas: compará comisiones, plazos de retiro y métodos de cobro antes de decidir.
2. Creá un producto nuevo de tipo **digital / archivo**. Subí `producto/IA-en-tu-trabajo-sin-vueltas-oscuro.pdf` (la página de ventas muestra esta versión) o `producto/IA-en-tu-trabajo-sin-vueltas.pdf` si preferís la clásica.
3. Pegá el nombre, la descripción y los bullets desde `textos/ficha-kiwify-hotmart.md`. Precio: ARS 7.900 (y en USD para otros países si la plataforma lo permite).
4. En la página de checkout / página de ventas de la plataforma, pegá la descripción larga y los bullets. Si la plataforma te da una página de ventas propia, podés usar esa en vez de `web/index.html`.
5. Configurá el **email de entrega** con el texto de la ficha (la plataforma entrega el archivo automáticamente; el email es el extra).
6. Activá la **garantía de 7 días** si la plataforma lo permite y publicala en la página.
7. Hacé una **compra de prueba** (con el modo de prueba o con un cupón 100% de descuento) y verificá: que llegue el correo, que el PDF se descargue y se abra.

### Paso 3 · Publicar la página de ventas (10 min)
Opción A (más simple): usá la página de ventas que genera la propia plataforma y pegá los textos de la ficha. No necesitás publicar `web/index.html`.

Opción B (tu propia página gratis): entrá a **app.netlify.com/drop** y arrastrá la carpeta `web/` completa (con `index.html` y `portada-oscuro.jpg`). Te da un link público en segundos, gratis. Después editá los dos botones de `index.html` para que apunten al checkout de Kiwify/Hotmart, volvé a arrastrar la carpeta y listo. Netlify Drop crea un sitio nuevo cada vez que arrastrás: si querés conservar el mismo link, creá una cuenta gratis y "re-deployá" el mismo sitio.

### Paso 4 · Primeros compradores sin gastar en anuncios (14 días)
Seguí `marketing/plan-contenido-14-dias.md`. Necesitás:
- Una cuenta de Instagram o TikTok (puede ser nueva; usá un nombre claro, por ejemplo "IA sin vueltas" o tu nombre).
- Publicar 3 veces por semana y una historia por día. Sin mostrar la cara: grabación de pantalla + texto + música.
- Responder cada DM con el guion que está en el plan.

Meta realista de los primeros 14 días: 20-50 clics a la página, 1 a 5 ventas. Si no hay ninguna venta, mirá "Qué medir" al final del plan: primero se cambia el gancho del video, después el título y la portada, y recién al final el producto.

### Paso 5 · Recién después, pagar anuncios (opcional)
Cuando tengas 1 o 2 ventas orgánicas, usá los videos que mejor funcionaron como anuncios (Instagram/Facebook Ads o TikTok Ads) con un presupuesto chico (por ejemplo, ARS 3.000-5.000 por día) apuntando a la página. Probá dos videos distintos y cortá el que no rinde.

## Cómo regenerar el PDF si editás el HTML del producto
Abrí Git Bash en la carpeta del kit y corré:

```bash
cd ~/negocio-9-pdf-ia
"/c/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --disable-gpu --no-pdf-header-footer \
  --print-to-pdf="$(cygpath -w "$PWD/producto/IA-en-tu-trabajo-sin-vueltas.pdf")" \
  "file:///$(cygpath -m "$PWD/producto/IA-en-tu-trabajo-sin-vueltas.html")"
```

## Reglas importantes
- **No pegues datos confidenciales** en la guía de ejemplo: los prompts usan marcadores como `[CLIENTE]` a propósito.
- **No prometas resultados garantizados** en redes ("ganá USD 5.000 al mes"): la guía habla de ahorrar tiempo, no de ingresos. Tu responsabilidad como vendedor es cumplir lo que promete la página.
- **Tu nombre y tu email** tienen que quedar completos antes de publicar la página y los términos, porque son obligación de información al consumidor.
- **Reembolso:** respetá la garantía de 7 días que publicaste.
- **Precio tachado:** eliminá el "precio de lista" si no es real.
- **Contenido de terceros:** la portada es una imagen generada para este kit. Si cambiás la portada o usás música en videos, usá música con licencia libre.

## Lo que este kit no hace por vos
- No crea las cuentas de Kiwify/Hotmart, Instagram ni TikTok: eso lo tenés que hacer vos con tus datos.
- No puede hacer la compra de prueba ni publicar en redes por vos.
- No conecta el cobro: el link de pago lo pegás vos cuando crees el producto.

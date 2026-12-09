# Calculadora de precios · Rilievo Studio

Página estática (un solo `index.html` con sus fuentes, logos e íconos). No necesita servidor ni base de datos y funciona en GitHub Pages.

## Estructura

```
index.html             → toda la calculadora (estilos y código incluidos)
manifest.webmanifest   → permite instalarla como app en el celular
assets/logos/          → logo Rilievo con espiral y espiral sola (favicon)
assets/fonts/          → Dongle (títulos y precio) y Nunito (textos)
assets/icono-*.png     → íconos para el celular (logo redondo)
.nojekyll              → le dice a GitHub Pages que publique los archivos tal cual
```

## Publicarla en GitHub Pages

**Opción A · repositorio propio (recomendado, queda separada de la web de clientes)**

1. Crea un repositorio nuevo, por ejemplo `calculadora-rilievo` (público si usas GitHub gratis).
2. Sube **el contenido** de esta carpeta, de modo que `index.html` quede en la raíz.
3. Settings → Pages → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save.
4. En uno o dos minutos queda en `https://TU-USUARIO.github.io/calculadora-rilievo/`.

> Si `rilievostudio.com` ya está configurado como dominio de tu usuario en GitHub, la dirección será `https://rilievostudio.com/calculadora-rilievo/`.

**Opción B · dentro de la web actual**

Copia esta carpeta dentro de `rilievo-web/` con el nombre `calculadora` y súbela. Quedará en `https://rilievostudio.com/calculadora/`. No está enlazada desde la web y tiene `noindex`, así que Google no la muestra, pero cualquiera que sepa la dirección podría abrirla.

## Usarla en el celular

Abre la dirección en Safari → botón Compartir → **Agregar a pantalla de inicio**. Queda con el logo redondo como una app más.

## Pasar tus ajustes de un dispositivo a otro

Cada navegador guarda sus propios valores. Para copiar los tuyos, toca **Copiar enlace con mis ajustes** al final de la página y abre ese enlace en el otro dispositivo (por ejemplo, mándatelo por WhatsApp).

## Suscripciones

- **Precio** y **Se paga**: lo que cuesta el plan y si lo pagas al mes o al año (el anual se divide entre 12).
- **Piezas al mes**: cuántas piezas haces al mes con esa herramienta. El costo mensual se reparte entre ellas.
- **Cobrarla en esta pieza**: desmárcala cuando la pieza no usó esa herramienta (por ejemplo, un modelo que no salió de Meshy).

Los valores iniciales (Claude Pro y Meshy Pro a $20 al mes) son de referencia: cámbialos por lo que tú pagas.

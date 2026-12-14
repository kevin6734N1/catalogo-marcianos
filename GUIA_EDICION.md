# Guía de Edición - Catálogo Marcianos Brenda

Guía rápida para agregar nuevos sabores o adaptar la página a futuras campañas (Verano, Halloween, Fiestas Patrias, etc.) sin romper el despliegue en GitHub Pages.

---

## 1. Estructura del proyecto

- `index.html`: Estructura de la página, textos, SVGs inline, lista de sabores, enlaces de WhatsApp (`+51 949 245 436`) y scripts CDN (`Lucide` y `tsParticles`).
- `styles.css`: Paleta de colores, tipografías (`Fredoka` y `Nunito`), tarjetas, luces superiores y diseño responsive.
- `imagenes/`: Fotos cuadradas o verticales de cada sabor. **Evita duplicados**: deja una sola imagen por sabor (por ejemplo, `tamarindo.jpg`).

---

## 2. Cómo agregar o modificar un sabor

1. **Guarda la foto** en `imagenes/` con nombre en minúsculas y sin espacios (ejemplo: `imagenes/mango.jpg`).
2. **Abre `index.html`** y ubica la sección correspondiente:
   - `<section class="category clasicos">` para sabores normales.
   - `<section class="category gourmet">` para sabores gourmet.
3. **Copia y pega** una tarjeta `<article class="item-card">` dentro de `<div class="items-list">` y edita los 5 campos marcados:

```html
<article class="item-card">
    <img src="imagenes/mango.jpg" alt="Mango" onerror="this.style.display='none'">
    <div class="info">
        <div class="name-price">
            <span class="flavor-name">Mango</span>
            <span class="price">S/ 2.00<svg class="price-bow" aria-hidden="true"><use href="#svg-red-bow"/></svg></span>
        </div>
        <details>
            <summary><i data-lucide="snowflake" aria-hidden="true"></i><span>Ver ingredientes</span></summary>
            <div class="desc">Preparado con pulpa de mango natural. Dulce y refrescante.</div>
        </details>
    </div>
</article>
```

> **Tip:** Si ya no es Navidad, puedes quitar `<svg class="price-bow" ...><use href="#svg-red-bow"/></svg>` del bloque `.price` o cambiar el `#svg-red-bow` en el sprite superior por otro adorno.

### Etiquetas opcionales (`Nuevo` / `Regresa`)

Para destacar un sabor nuevo o que vuelve al catálogo, envuelve el nombre en `.flavor-heading`:

```html
<span class="flavor-heading">
    <span class="flavor-name">Chicle Bubbaloo</span>
    <span class="flavor-badge flavor-badge--new">Nuevo</span>
</span>
```

- Usa `flavor-badge--new` para **Nuevo** o `flavor-badge--return` para **Regresa**.
- Cuando ya no necesite etiqueta, deja solo `<span class="flavor-name">...</span>`.

Para **eliminar o pausar un sabor temporalmente**, borra su `<article class="item-card">...</article>` (o envuélvelo en `<!-- ... -->`) y elimina su archivo en `imagenes/` si ya no se usará.

---

## 3. Cómo cambiar de temática (Verano, Halloween, etc.)

### Paso A: Cambia la paleta en `styles.css`

Al inicio de `styles.css` está el bloque `:root`. Cambiando esas variables actualizas casi toda la web de golpe:

```css
:root {
    --cream-bg: #FAF3E3;       /* Fondo general */
    --cream-deep: #F3E6CC;     /* Borde interno de fotos */
    --card-bg: #FFFFFF;        /* Fondo de tarjetas */
    --gold-border: #E5D3B3;    /* Borde de tarjetas */
    --gold-accent: #D4A359;    /* Acentos y bordes destacados */
    --gold-soft: #FBF6EA;      /* Fondo de ingredientes */
    --xmas-red: #C82333;       /* Título hero, cápsula de precio */
    --xmas-red-dark: #9E1926;  /* Degradado rojo y subtítulo gourmet */
    --pine-green: #1B5E3A;     /* Banner WhatsApp y botón ingredientes */
    --pine-green-dark: #13462B;/* Degradado banner y título clásicos */
}
```

Ejemplos rápidos de paleta:
- **Verano (enero):** `--cream-bg: #FFF9EB`, `--xmas-red: #FF5A36` (coral/sandía), `--xmas-red-dark: #D9381E`, `--pine-green: #0E9F6E` (turquesa/menta) o `#0284C7` (azul piscina), `--gold-accent: #F59E0B` (sol).
- **Halloween (octubre):** `--cream-bg: #FFF4E6` (o fondo oscuro `#1F1629` con texto claro), `--xmas-red: #EA580C` (calabaza), `--xmas-red-dark: #9A3412`, `--pine-green: #6D28D9` (morado), `--gold-accent: #F59E0B`.

### Paso B: Ajusta los adornos en `index.html`

1. **Luces superiores (`.christmas-lights`):**
   - Para verano o una versión limpia, elimina el `<div class="christmas-lights">...</div>` y reduce el `padding-top` del `body` en `styles.css` (por ejemplo de `2.6rem` a `1.25rem`).
2. **Esquinas y mascota del Hero (`.hero-card`):**
   - `.corner-holly--left` y `.corner-holly--right`: quita o reemplaza estos `<svg>` (por ejemplo, hojas de palmera o telarañas).
   - `.hero-mascot`: el marcianito tiene el gorro navideño separado en los últimos 3 elementos (`<!-- Gorro navideño -->`); puedes quitar ese bloque en verano (y en Halloween cambiarlo por un sombrero o dejar solo sus 2 antenas).
   - `.float-santa-hat`: en el botón flotante `.whatsapp-float`, quita ese `<svg>` fuera de Navidad.
3. **Textos de campaña:**
   - `<title>` en `<head>`
   - `.hero-badge`: `"Ricos y Deliciosos · Pura Fruta · ¡Edición Navideña!"` -> por ejemplo `"¡Refrescantes y Naturales · Edición Verano!"`
   - `.whatsapp-label`: `"¡HAZ TUS PEDIDOS NAVIDEÑOS!"` -> `"¡HAZ TUS PEDIDOS DE VERANO!"`
   - `.closing-message`: `"¡Haz tus pedidos para tus reuniones y chocolatadas navideñas!"` -> por ejemplo `"¡Refresca tus tardes, paseos y reuniones con Marcianos Brenda!"`
4. **Iconos de Lucide (`data-lucide="..."`):**
   - Cambia `snowflake`, `sparkles` y `gift` por iconos acordes de [lucide.dev/icons](https://lucide.dev/icons/) (por ejemplo: `sun`, `palmtree`, `ice-cream-cone` para verano; `flame`, `candy`, `moon` para Halloween).
5. **Partículas de fondo (`#tsparticles` en `<script>` al final de `index.html`):**
   - Si no quieres nieve ni partículas en verano, borra `<div id="tsparticles"></div>`, el `<script>` de `tsParticles` y la llamada a `tsParticles.load(...)`.
   - Para Halloween, puedes conservarlo cambiando `particles.color.value` (por ejemplo `["#F97316", "#A855F7"]`) y bajando `number.value` a `15`.

---

## 4. Cómo publicar cambios en GitHub Pages

Desde la carpeta del proyecto en terminal:

```powershell
git status --short
git add index.html styles.css imagenes/
git commit -m "Actualizar catálogo"
git push origin main
```

GitHub Pages reconstruye automáticamente desde la rama `main` (`/`). En ~1 minuto los cambios quedan en vivo en:
https://kevin6734n1.github.io/catalogo-marcianos/

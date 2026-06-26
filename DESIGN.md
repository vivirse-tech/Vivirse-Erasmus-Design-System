# Vivirse Erasmus · DESIGN.md

> Guía canónica de diseño para agentes LLM.
> Lee este archivo **antes** de producir cualquier artefacto visual, componente o pantalla.
> Fuente única de verdad: `tokens.css` + `assets/` + este documento.

---

## 0. TL;DR para agentes

- **Marca:** Vivirse Erasmus — programa de movilidad estudiantil europea bajo la marca Vivirse.
- **Tipografía:** `Ubuntu` (300/400/500/700) + `Ubuntu Mono` para metadatos/tags. Nada más.
- **Color primario:** azul institucional `--erasmus-primary` (`#1A3A6B`) para estructura, `--erasmus-accent` (`#1A62BB`) para acción.
- **No hay paletas de país** en este sistema. La única paleta de color es la escala `--erasmus-*`.
- **Gesto firma:** `--gradient-erasmus` (azul oscuro → azul medio, 135°). El gradiente arcoíris Vivirse existe pero es secundario.
- **Radio:** botones `999px` (pill), cards `16–24px`, inputs `12px`.
- **Sombras:** usar variables `--shadow-*`, nunca escribir sombras a mano.
- **Placeholders > SVGs dibujadas a mano.** Si falta un asset, usá un placeholder a rayas con texto monoespaciado.

---

## 1. Cómo consumir este sistema

### 1.1. Archivos clave

| Archivo | Para qué sirve |
|---|---|
| `tokens.css` | Variables CSS. Importalo siempre: `<link rel="stylesheet" href="tokens.css" />`. Todas las clases deben leer `var(--*)`. |
| `Vivirse Erasmus Design System.html` | Documento visual de referencia. Abrilo para ver cada token en contexto. |
| `assets/` | Logos Erasmus (wordmark + favicon) y wordmark negro Vivirse. |

### 1.2. Reglas de agente

1. **Nunca inventes colores.** Solo `--erasmus-*`, `--vivirse-*` neutros y feedback. Si falta un tono, pedíselo al usuario.
2. **Nunca inventes tipografías.** Siempre `Ubuntu` + `Ubuntu Mono`.
3. **No uses paletas de país** (malta, dubai, canada…). No existen en este sistema.
4. **Nunca dibujes SVGs complejos a mano.** Usá `assets/icons/` existente o un placeholder.
5. **Siempre importá `tokens.css`** en el `<head>` antes de cualquier `<style>` propio.
6. **Siempre usá `data-screen-label`** en secciones y pantallas para contexto en preview.

---

## 2. Marca

### 2.1. Identidad

Vivirse Erasmus es la sub-marca institucional de Vivirse para programas de movilidad estudiantil europea. Su tono es más formal que el sistema global de Vivirse, pero mantiene la calidez y el tuteo de la marca madre.

- **Color principal:** azul institucional europeo (`--erasmus-primary: #1A3A6B`).
- **Hereda** el wordmark Vivirse + el logotipo específico `vivirse-erasmus.svg`.
- **No tiene sub-marcas de país.** Todos los destinos comparten la misma identidad Erasmus.

### 2.2. Uso de logos

- **Logo principal:** `assets/vivirse-erasmus.svg` sobre fondo blanco o `--erasmus-100`.
- **Sobre fondo oscuro (`--erasmus-primary`):** usar `filter: invert(1)` o la versión en blanco si existe.
- **Favicon:** `assets/vivirse-erasmus-favicon.svg`.
- **Wordmark genérico Vivirse:** `assets/vivirse-black.svg` cuando el contexto no es específicamente Erasmus.
- **Mínimo:** `120px` digital, `30mm` impreso.
- **Espacio libre:** altura de la letra "V" a cada lado.

---

## 3. Color

### 3.1. Neutros — `vivirse`

Uso: **texto, fondos, estructura**. Nunca como color de acento.

| Token | Hex | Uso |
|---|---|---|
| `--vivirse-white` | `#FFFFFF` | Fondo primario, superficies limpias. |
| `--vivirse-100` | `#D2D2D2` | Bordes muy suaves, deshabilitados. |
| `--vivirse-200` | `#969696` | Iconos inactivos, separadores. |
| `--vivirse-300` | `#595959` | **Texto secundario** (bajadas, metadatos, captions). |
| `--vivirse-500` | `#2E2E2E` | Texto cuerpo alternativo. |
| `--vivirse-black` | `#000000` | **Texto primario**, wordmark. |

### 3.2. Paleta Erasmus (8 pasos)

| Token | Hex | Uso |
|---|---|---|
| `--erasmus-100` | `#DCE8F7` | Fondos de bloque destacado, highlights suaves. |
| `--erasmus-200` | `#B5CFE9` | Superficies suaves, backgrounds de promo. |
| `--erasmus-300` | `#7AA8D4` | Hover sobre `100`, pills, acentos suaves. |
| `--erasmus-500` / `--erasmus-accent` | `#1A62BB` | **CTAs, links, focus, botones de acción.** |
| `--erasmus-600` | `#1550A0` | Hover sobre `500`, links activos. |
| `--erasmus-700` / `--erasmus-primary` | `#1A3A6B` | **Estructura: nav, headers, brand.** |
| `--erasmus-900` | `#0E2247` | Texto oscuro sobre `100`, estados dark. |

**Accesibilidad:** texto blanco sobre `--erasmus-500` / `700` / `900`. Texto `--erasmus-900` o `--vivirse-black` sobre `100`/`200`/`300`.

### 3.3. Feedback

| Token | Hex | Uso |
|---|---|---|
| `--feedback-success-500` / `-100` | `#26A340` / `#C9E8CF` | Confirmaciones, OK. |
| `--feedback-warning-500` / `-100` | `#FFA724` / `#FFE9C8` | Avisos, datos incompletos. |
| `--feedback-error-500` / `-100` | `#D10B1B` / `#F4C2C6` | Errores, destructivo. |

---

## 4. Gradientes

```css
--gradient-erasmus       /* Azul oscuro → azul medio (135°). Hero, lockups, brand. */
--gradient-erasmus-soft  /* Azul medio → azul claro (135°). Secciones suaves. */
--gradient-vivirse       /* Arcoíris Vivirse. Uso decorativo puntual, 1 vez por composición. */
```

**Regla:** `--gradient-erasmus` es la firma de esta sub-marca. `--gradient-vivirse` solo para conectar con la marca madre (e.g., encabezado de sección "Parte de la familia Vivirse").

---

## 5. Tipografía

### 5.1. Familia

```css
font-family: "Ubuntu", system-ui, -apple-system, sans-serif;
/* Monoespaciada */
font-family: "Ubuntu Mono", monospace;
```

Carga vía Google Fonts:
```html
<link href="https://fonts.googleapis.com/css2?family=Ubuntu:ital,wght@0,300;0,400;0,500;0,700;1,400&family=Ubuntu+Mono:wght@400;700&display=swap" rel="stylesheet" />
```

### 5.2. Escala desktop (≥1024px)

| Token CSS | Tamaño / Línea | Peso | Letter-spacing | Uso |
|---|---|---|---|---|
| `--fs-h1-hero` | 80 / 92 | 700 | -1.5 | Hero principal, landings. |
| `--fs-h1-h2-hero` | 58 / 70 | 700 | -1.5 | H1 estándar, H2 de hero. |
| `--fs-h2` | 46 / 58 | 700 | -1 | Títulos de sección. |
| `--fs-h3` | 37 / 46 | 700 | 0 | Subtítulos mayores. |
| `--fs-h4` | 30 / 36 | 700 | -1 | Títulos de card destacada. |
| `--fs-h5` | 30 / 40 | 500 | 0 | Títulos de card regular. |
| `--fs-h6` | 24 / 32 | 700 | 0 | Títulos menores, preguntas. |
| `--fs-quote-intro` | 24 / 36 | 500 | 0 | Citas, intros. |
| `--fs-body` | 19 / 32 | 400 | 0 | Texto cuerpo. |
| `--fs-header` | 20 / 26 | 400 | 0 | Items de nav. |
| `--fs-footer-h3` | 22 / 28 | 700 | 0 | Títulos de footer. |
| `--fs-footer` | 17 / 25 | 400 | 0 | Texto de footer, copyright. |
| `--fs-form-text` | 18 / 18 | 400 | 0 | Inputs, placeholders. |
| `--fs-anotation` | 13 / 20 | 400 | 0 | Captions, notas al pie, metadatos. |

### 5.3. Escala responsive

**Tablet (768–1023px):** h1 → 50/60, h2 → 41/49, h3 → 33/41.
**Mobile (<768px):** h1 → 40/48, h2 → 34/41, h3 → 29/36, h4 → 25/31, h5 → 25/31, h6 → 21/28, body → 18/26, footer → 15/23.

### 5.4. Reglas editoriales

- **Títulos:** sentence case en español, una sola línea ideal.
- **Cuerpo:** usar **negritas** sobre conceptos-ancla. No para énfasis genérico.
- **Subrayados:** solo para promesas fuertes, con `text-decoration-thickness: 2px` y `text-underline-offset: 3px`.
- **Eyebrows:** `12px / 700 / letter-spacing: 1.6px / uppercase`, color `--vivirse-300`.
- **Ubuntu Mono:** solo para tags técnicos, nunca para UI de usuario.

---

## 6. Grid y layout

| Breakpoint | Cols | Gutter | Offset lateral | Spacing de sección |
|---|---|---|---|---|
| Small (≤767) | 4 | 24px | 24px | — |
| Medium (768–1023) | 8 | 24px | 32px | — |
| Large (1024–1439) | 12 | 32px | 48px | — |
| Extra Large (≥1440) | 12 | 32px | — | 80px |

Tokens: `--grid-{sm|md|lg|xl}-{cols|gutter|offset|section}`.

**Vertical rhythm:**
- Entre secciones grandes: `96px`.
- Section head → primer bloque: `32px`.
- Subhead → contenido: `16px`.
- Entre cards en grid: `16–24px`.

---

## 7. Elevación (sombras)

Usar **siempre** las variables, nunca escribir `box-shadow` a mano:

| Token | Cuándo |
|---|---|
| `--shadow-button-normal` | Botones en reposo. |
| `--shadow-button-hover` | Botones en hover + `transform: translateY(-1px)`. |
| `--shadow-pressed` | Estado presionado (inset). |
| `--shadow-card-normal` | Cards en reposo. |
| `--shadow-card-hover` | Cards en hover. |

---

## 8. Radios

| Elemento | Radio |
|---|---|
| Pill / badge / botón | `999px` |
| Input | `12px` |
| Card pequeña | `16px` |
| Card principal | `20px` |
| Card destacada / hero pattern | `20–24px` |
| Hero / promo / brand-master | `24–28px` |

---

## 9. Componentes

### 9.1. Botones

Clase base: `.btn` (padding `14px 28px`, `border-radius: 999px`, `font-size: 16px`, `font-weight: 500`).

| Variante | Fondo | Texto | Notas |
|---|---|---|---|
| `.btn-primary` | `--erasmus-accent` (`#1A62BB`) | blanco | CTA principal. Shadow `button-normal`. |
| `.btn-erasmus-dark` | `--erasmus-primary` (`#1A3A6B`) | blanco | Uso en headers oscuros. |
| `.btn-outline` | transparente | `--erasmus-accent`, borde `1.5px` | Secundario, hover rellena. |
| `.btn-ghost` | transparente | `--erasmus-accent` | Terciario, hover `--erasmus-100`. |

**Tamaños:** `.btn-sm` (`10px 20px, 14px`), default, `.btn-lg` (`18px 36px, 18px`).

**Animación:** `hover → translateY(-1px)` + shadow-hover. `active → translateY(0)` + shadow-pressed.

### 9.2. Badges

`.badge` (padding `6px 12px`, `border-radius: 999px`, `13/500`), con dot `6×6px` circular.

Patrón Erasmus: background `--erasmus-100`, texto `--erasmus-900`, dot `--erasmus-600`.

### 9.3. Inputs

`.input`: `padding 14px 16px`, `border-radius 12px`, `border: 1.5px solid #00000018`, `font-size: var(--fs-form-text)`.
- `:focus` → `border-color: var(--erasmus-accent)`.
- `.error` → `border-color: var(--feedback-error-500)`.

Wrapper `.form-field`: `display: flex; flex-direction: column; gap: 6px`. Label en `13/500/--vivirse-300`.

### 9.4. Cards

- **Card estándar:** fondo blanco, `border-radius: 20px`, `shadow-card-normal`, hover → `shadow-card-hover`.
- **Card con placeholder:** imagen `aspect-ratio: 16/10`, fondo rayado diagonal + `--erasmus-100`, texto en `Ubuntu Mono 12px / --erasmus-700`.
- **Wobbly card (firmada):** fondo blanco, **borde `2px solid --erasmus-primary`**, `border-radius: 24px`, sin sombra.
- **Hero pattern card:** 2 columnas (texto + imagen), `border-radius: 20px`, `shadow-card-normal`, padding `32px`, título `46/700/-1`.

### 9.5. Alerts

`.alert` (padding `18px 20px`, `border-radius: 14px`, flex con dot `12×12px`).

Variantes: `.alert-{success|warning|error}` con background `--feedback-*-100` y dot + título en `--feedback-*-500`.

### 9.6. Tabs subrayadas

Borde inferior `1px solid #00000014`. Botones sin background, `font 17/400 / --vivirse-300`. Activo: `--erasmus-primary`, peso 700, `border-bottom: 3px solid --erasmus-accent`.

### 9.7. Nav / header institucional

- Fondo: `--erasmus-primary` (`#1A3A6B`).
- Logo: `vivirse-erasmus.svg` en blanco.
- Links: blanco `400`, hover `--erasmus-300`.
- CTA en nav: `.btn-outline` con borde blanco y texto blanco.

---

## 10. Patrones de marca

### 10.1. Palabra de acento

Dentro de un título largo, tintar una palabra clave con `--erasmus-accent`:
```html
<h2>Tu año <span style="color: var(--erasmus-accent)">Erasmus</span> empieza aquí</h2>
```

### 10.2. Decoraciones

| Patrón | Uso |
|---|---|
| **Flecha curva SVG** | Entre pasos, bajo CTAs. Color `--erasmus-accent` por defecto. |
| **Círculo + objeto** | Círculo sólido de `100px` en `--erasmus-accent` como fondo para icono centrado. |

Usar `assets/arrows/arrow-{01–13}.svg` para flechas. **Nunca dibujes flechas SVG nuevas desde cero.**

### 10.3. Highlight editorial

```html
<b>Erasmus+</b>   /* negrita, mismo color */
<u>GRATIS</u>     /* subrayado decorativo, promesas fuertes */
```

---

## 11. Iconografía

### 11.1. Flechas (13 variantes)

Ubicación: `assets/arrows/arrow-01.svg` … `arrow-13.svg`.
Color: heredan `currentColor` inline, o se tintan con `color: var(--erasmus-accent)`.

### 11.2. Iconos de categoría (23 variantes)

Ubicación: `assets/icons/{nombre}.svg`. Tamaño estándar: `60×60px` en cards, `24×24px` inline.

| Nombre | Uso sugerido en Erasmus |
|---|---|
| `school` / `book` / `top-teacher` | Programas académicos, universidades. |
| `travel` / `location` / `transport` | Destinos, movilidad. |
| `family` / `individual` | Tipo de programa. |
| `information` / `verified` | Requisitos, validaciones. |
| `payment` / `card` | Beca, financiación. |
| `quote` / `opinions` | Testimonios de estudiantes. |
| `objective` / `lifestyle` | Motivaciones, experiencia. |
| `translation` | Idiomas, cursos de lengua. |

### 11.3. Ilustraciones

`assets/illustrations/{home|travel|study|work|email|valores|live-travel-work}.svg`.
Usarlas en heroes, secciones "cómo funciona" y estados vacíos. **No crear ilustraciones nuevas.**

---

## 12. Checklist de calidad (antes de entregar)

- [ ] Importa `tokens.css` en el `<head>`.
- [ ] Usa `var(--*)` para todo color, tamaño, sombra.
- [ ] Tipografía solo `Ubuntu` / `Ubuntu Mono`.
- [ ] Botones con `border-radius: 999px` y shadow-button correcta.
- [ ] Cards con `border-radius` ≥ `16px` y shadow-card.
- [ ] Jerarquía tipográfica respeta la escala (§5.2/5.3).
- [ ] No hay paletas de país (malta, dubai, canada…) en el código.
- [ ] Color de acción es `--erasmus-accent`, color estructural es `--erasmus-primary`.
- [ ] Placeholders rayados para imágenes que faltan (no SVGs inventadas).
- [ ] `data-screen-label` en secciones y pantallas principales.
- [ ] Accesibilidad: blanco sobre `--erasmus-500+`, negro/`900` sobre `100–300`.

---

## 13. Anti-patrones (nunca hacer)

- ❌ Usar paletas de país (malta, dubai, canada, australia, ireland, uk) — no existen aquí.
- ❌ Inventar colores nuevos fuera de la escala `--erasmus-*`.
- ❌ Usar Inter, Roboto, Arial, system-ui como primaria.
- ❌ Gradientes de fondo de página completa.
- ❌ Bordes izquierdos de color en contenedores ("info box" típica AI-slop).
- ❌ Dibujar SVGs de flechas/ilustraciones nuevas — usar las existentes.
- ❌ Sombras escritas a mano.
- ❌ Text-align center en párrafos largos.
- ❌ Usar `--gradient-vivirse` como elemento principal — es secundario en este sistema.

---

_Revisión: Jun 2026 · Ubuntu 400/500/700 · tokens.css v2.1_

# Vivirse Erasmus — Design System

Sistema de diseño oficial de Vivirse Erasmus. Úsalo en tus proyectos con Claude para mantener consistencia visual en todos los productos de la sub-marca Erasmus.

---

## Cómo usarlo con Claude (Design Canvas)

1. En tu proyecto de Claude, abre **Import → Link code from GitHub**
2. Conecta tu cuenta de GitHub si aún no lo hiciste
3. Selecciona este repositorio: `vivirse-tech/Vivirse-Erasmus-Design-System`
4. Claude leerá automáticamente `DESIGN.md`, `tokens.css` y los assets

---

## Cómo usarlo con Claude Code

En tu proyecto, añade un archivo `CLAUDE.md` con:

```markdown
## Design System

Usa el Vivirse Erasmus Design System de GitHub: https://github.com/vivirse-tech/Vivirse-Erasmus-Design-System

Reglas obligatorias:
- Importa siempre `tokens.css` en el <head>
- Usa solo la fuente Ubuntu (300/400/500/700) + Ubuntu Mono
- Usa var(--*) para todos los colores, tamaños y sombras
- Color de acción: --erasmus-accent (#1A62BB). Color estructural: --erasmus-primary (#1A3A6B)
- No usar paletas de país (malta, dubai, canada…): no existen en este sistema
- Lee DESIGN.md completo antes de producir cualquier artefacto visual
```

---

## Estructura del repositorio

```
/
├── DESIGN.md                              ← Guía canónica para agentes LLM
├── tokens.css                             ← Variables CSS (Erasmus + base compartida)
├── Vivirse Erasmus Design System.html     ← Referencia visual del sistema
└── assets/                                ← Logo Erasmus, wordmark Vivirse (SVG)
```

---

## Identidad de color

| Token | Hex | Uso |
|---|---|---|
| `--erasmus-primary` | `#1A3A6B` | Estructura: nav, headers, brand |
| `--erasmus-accent` | `#1A62BB` | Acción: CTAs, links, focus |
| `--erasmus-100` | `#DCE8F7` | Fondos suaves, highlights |

---

## Licencia

[CC BY-NC 4.0](LICENSE) — Podés usar y adaptar este sistema citando a Vivirse, pero no para usos comerciales.

---

_Revisión: Jun 2026 · Ubuntu 400/500/700 · tokens.css v2.1_

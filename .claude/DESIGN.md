# Design System — Presupuesto Landing Page

## Identidad visual: Dark Slate + Accent Ámbar

Tono: profesional, confiable, artesanal. No corporativo genérico.
El presupuesto debe verse como si lo hubiera diseñado alguien con gusto, no un template.

---

## Paleta de colores

```css
:root {
  /* Fondos */
  --bg-primary:    #0D1117;   /* casi negro, con tinte azul muy sutil */
  --bg-surface:    #161B22;   /* cards y secciones */
  --bg-elevated:   #21262D;   /* hover states, inputs */
  --bg-border:     #30363D;   /* bordes y separadores */

  /* Texto */
  --text-primary:    #F0F6FC;  /* títulos y texto principal */
  --text-secondary:  #8B949E;  /* subtítulos, labels */
  --text-muted:      #484F58;  /* placeholders, fechas */

  /* Accent — ámbar cálido (transmite valor, no frialdad tech) */
  --accent:          #D4A017;  /* ámbar dorado — botones, highlights */
  --accent-hover:    #B8860B;
  --accent-subtle:   #2D2006;  /* fondo de badge de precio */
  --accent-text:     #FFC947;  /* texto sobre fondo oscuro */

  /* Semánticos */
  --success:         #3FB950;  /* ítems incluidos, checkmarks */
  --success-bg:      #0D2818;
  --info:            #58A6FF;  /* notas, info extra */
  --info-bg:         #0D1B2E;

  /* Tipografía */
  --font-display:    'Geist', system-ui, sans-serif;
  --font-body:       'Geist', system-ui, sans-serif;
  --font-mono:       'JetBrains Mono', monospace;  /* SOLO para precios */

  /* Espaciado */
  --radius-sm:   6px;
  --radius-md:   10px;
  --radius-lg:   16px;
  --radius-xl:   24px;
}
```

---

## Taste Dials

| Dial | Valor | Qué significa |
|---|---|---|
| Variance | 7 | Mezclar tamaños de tipografía, alineaciones alternadas — no todo igual |
| Density | 5 | Whitespace generoso pero no excesivo — propuesta de negocios, no portfolio artístico |
| Motion | 4 | Animaciones sutiles de entrada (fade-in al scroll) — nada llamativo |
| Creativity | 7 | Layouts no-convencionales, secciones con personalidad, no solo columnas |

---

## Tipografía

```html
<!-- En el <head> del HTML -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Geist:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
```

**Jerarquía:**
- H1 hero: `font-size: clamp(2.5rem, 6vw, 5rem)`, weight 700, tracking -0.03em
- H2 sección: `font-size: clamp(1.75rem, 4vw, 3rem)`, weight 600
- H3 subsección: `1.25rem`, weight 600
- Body: `1rem` / `1.1rem`, weight 400, line-height 1.7
- Precios: JetBrains Mono, weight 600, size escalado

---

## Componentes clave

### Badge de precio
```html
<span class="precio-badge">
  $550.000
</span>
```
```css
.precio-badge {
  font-family: var(--font-mono);
  background: var(--accent-subtle);
  color: var(--accent-text);
  border: 1px solid var(--accent);
  padding: 0.25rem 0.75rem;
  border-radius: var(--radius-sm);
  font-size: 1.1rem;
  font-weight: 600;
}
```

### Card de entregable
- Fondo: `var(--bg-surface)`
- Borde izquierdo: `3px solid var(--accent)` (no borde completo)
- Padding: `1.5rem`
- Hover: elevar con `box-shadow`

### Sección alternada
- Secciones pares: texto izquierda, visual/ícono derecha
- Secciones impares: invertir
- No centrar todo — crear ritmo visual

---

## Anti-slop rules

- ❌ No Inter (usar Geist)
- ❌ No fondo blanco puro `#ffffff`
- ❌ No gradientes de más de 2 colores
- ❌ No 3 cards idénticas en fila
- ❌ No hero centrado con "Tu éxito digital empieza aquí"
- ❌ No botones CTA naranjas genéricos con "¡Contáctanos!"
- ❌ No listas de bullet points planos sin jerarquía visual
- ✅ Texto del CTA específico y concreto ("Empezar el proyecto esta semana")
- ✅ Precios siempre en `font-mono`
- ✅ Cada sección con una decisión visual deliberada

# Bootstrap: Proyecto Presupuesto Landing Page

**Para el agente que lea esto:** Este documento es autocontenido. Contiene todo lo necesario para crear y configurar un proyecto nuevo de presupuesto web desde cero. No necesitás leer ningún otro repositorio. Ejecutá los pasos en orden.

---

## Visión general

**Qué vas a construir:** Un archivo `presupuesto.html` standalone (sin servidor, abre con doble click) que sirve como propuesta comercial premium para un cliente de landing page.

**Por qué HTML puro:** Es más fácil de compartir (un archivo adjunto), no requiere deployment, y permite diseños de alta calidad con Tailwind CDN.

**Stack:** HTML5 + Tailwind CSS 4 via CDN + Vanilla JS mínimo + Google Fonts

**Directorio del proyecto:** Crear en una carpeta nueva, fuera de cualquier repositorio existente. Sugerido: `C:\Users\[usuario]\proyectos\presupuesto-[nombre-cliente]\` o similar.

---

## Paso 1 — Crear la estructura del proyecto

```
presupuesto-[cliente]/
├── .claude/
│   ├── settings.json
│   ├── DESIGN.md
│   ├── agents/
│   │   └── presupuesto-designer.md
│   └── commands/
│       ├── nueva-seccion.md
│       └── exportar.md
├── .mcp.json
├── skills-lock.json
├── docs/
│   ├── INDEX.md
│   ├── requerimientos-cliente.md
│   └── specs/
├── assets/
│   └── (logos, imágenes — vacío al inicio)
├── presupuesto.html
└── CLAUDE.md
```

Ejecutar desde PowerShell:

```powershell
$proyecto = "presupuesto-cliente"  # cambiar por nombre real
$base = "$env:USERPROFILE\proyectos\$proyecto"
New-Item -ItemType Directory -Force -Path "$base\.claude\agents"
New-Item -ItemType Directory -Force -Path "$base\.claude\commands"
New-Item -ItemType Directory -Force -Path "$base\docs\specs"
New-Item -ItemType Directory -Force -Path "$base\assets"
Set-Location $base
git init
```

---

## Paso 2 — Configurar Claude Code

### Crear `.claude/settings.json`

```json
{
  "env": {
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "80"
  },
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo '[presupuesto] Proyecto activo — leer CLAUDE.md para contexto'"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write|Bash",
        "hooks": [
          {
            "type": "command",
            "command": "code-review-graph update --skip-flows 2>/dev/null || true"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "echo '✓ Sesión finalizada. Verificar presupuesto.html en browser antes de enviar.'"
          }
        ]
      }
    ]
  }
}
```

### Crear `.mcp.json`

```json
{
  "mcpServers": {
    "code-review-graph": {
      "command": "npx",
      "args": ["-y", "code-review-graph@latest"],
      "env": {
        "PROJECT_ROOT": "${workspaceFolder}"
      }
    }
  }
}
```

---

## Paso 3 — Instalar skills de diseño

Las skills provienen del repositorio `Leonxlnx/taste-skill` en GitHub. Son los "sentidos estéticos" del agente — le dicen cómo distinguir buen diseño de diseño genérico.

### Opción A — Si tenés `gstack` instalado

```bash
# Desde el directorio del proyecto
gstack add design-taste-frontend
gstack add high-end-visual-design
gstack add full-output-enforcement
gstack add image-to-code
```

### Opción B — Instalación manual

Si `gstack` no está disponible, crear `skills-lock.json` manualmente y clonar las skills:

```bash
# Clonar el repositorio de skills
git clone https://github.com/Leonxlnx/taste-skill.git /tmp/taste-skill

# Crear directorio de skills
mkdir -p .claude/skills

# Copiar las skills necesarias
cp -r /tmp/taste-skill/skills/taste-skill .claude/skills/design-taste-frontend
cp -r /tmp/taste-skill/skills/soft-skill .claude/skills/high-end-visual-design
cp -r /tmp/taste-skill/skills/output-skill .claude/skills/full-output-enforcement
cp -r /tmp/taste-skill/skills/image-to-code-skill .claude/skills/image-to-code
```

### Crear `skills-lock.json`

```json
{
  "version": 1,
  "skills": {
    "design-taste-frontend": {
      "source": "Leonxlnx/taste-skill",
      "sourceType": "github",
      "skillPath": "skills/taste-skill/SKILL.md",
      "computedHash": "899b84384f74f540ea5284d9b2e9234e050998b42eacc805410b518d4226c0b3"
    },
    "high-end-visual-design": {
      "source": "Leonxlnx/taste-skill",
      "sourceType": "github",
      "skillPath": "skills/soft-skill/SKILL.md",
      "computedHash": "f730e4132775f13eea19e3dc39afc6bb453cfc0498872b127ad8f0d47cfd802d"
    },
    "full-output-enforcement": {
      "source": "Leonxlnx/taste-skill",
      "sourceType": "github",
      "skillPath": "skills/output-skill/SKILL.md",
      "computedHash": "524f7c7950c3fde726101613f630140411c7d080e63be718687f4b38f919be81"
    },
    "image-to-code": {
      "source": "Leonxlnx/taste-skill",
      "sourceType": "github",
      "skillPath": "skills/image-to-code-skill/SKILL.md",
      "computedHash": "3d2ac14d956fdafc5500d2108b90895e134d847f9f199e7f1d18bf1f814cf7c8"
    }
  }
}
```

---

## Paso 4 — Crear el CLAUDE.md del proyecto

Este archivo es leído automáticamente por Claude Code al inicio de cada sesión. Define el contexto del proyecto.

### Crear `CLAUDE.md`

```markdown
# Proyecto: Presupuesto Landing Page — [NOMBRE CLIENTE]

Propuesta comercial en formato web para el cliente [NOMBRE CLIENTE].
Output final: `presupuesto.html` — un archivo standalone que el cliente abre en su browser.

---

## Stack

| Capa | Tecnología |
|---|---|
| Markup | HTML5 semántico |
| Estilos | Tailwind CSS 4 via CDN (sin npm) |
| Fuentes | Google Fonts (Geist + JetBrains Mono) |
| JS | Vanilla JS mínimo (solo animaciones de scroll si aplica) |
| Assets | Imágenes en `assets/` — referenciar con rutas relativas |

**Abrir el resultado:** doble click en `presupuesto.html` o live server en VS Code.

---

## Estructura del presupuesto

El HTML tiene estas secciones en orden:

1. **Hero** — nombre del proyecto, tagline, logo del cliente (si existe)
2. **El problema** — qué necesita resolver la landing page
3. **La solución** — enfoque propuesto, tecnología, diferenciadores
4. **Entregables** — lista concreta de qué se entrega
5. **Cronograma** — fases con duración estimada
6. **Inversión** — precio (con desglose opcional, en `font-mono`)
7. **Proceso de trabajo** — cómo se trabaja juntos, iteraciones, comunicación
8. **Garantías** — revisiones incluidas, soporte post-entrega
9. **CTA** — cómo avanzar, datos de contacto
10. **Footer** — firma, fecha de validez del presupuesto

---

## Reglas de diseño

- **Fuentes:** Geist (display y body), JetBrains Mono (SOLO para precios y números)
- **Tema:** ver `.claude/DESIGN.md` — seguir estrictamente, no inventar colores
- **Taste dials:** Variance 7 (asimetría moderada), Density 5 (equilibrado), Motion 4 (sutil), Creativity 7
- **Prohibido:** Inter, fondo blanco puro, gradientes arcoiris, cards 3 columnas iguales, copy genérico de IA
- **Requerido:** diseño que se vea artesanal y premium, no un template de Wix

---

## Workflow obligatorio (Superpowers)

```
superpowers:brainstorming (antes de cualquier código)
  → spec en docs/specs/presupuesto-v1.md
  → superpowers:writing-plans
  → implementar sección por sección
  → verificar en browser antes de entregar
```

**Regla:** NO escribir HTML hasta tener spec y plan aprobados por el usuario.

---

## Requerimientos del cliente

Leer `docs/requerimientos-cliente.md` antes de cualquier sesión de diseño.
Ese archivo contiene: nombre del cliente, industria, objetivos, referencias visuales, presupuesto esperado, deadline.

---

## Skills disponibles

| Skill | Cuándo usarla |
|---|---|
| `design-taste-frontend` | Antes de diseñar cualquier sección |
| `high-end-visual-design` | Para revisar calidad visual antes de entregar |
| `full-output-enforcement` | Para asegurar que el HTML esté completo y bien formado |
| `image-to-code` | Si el cliente provee un diseño o referencia visual |

---

## Comandos disponibles

- `/nueva-seccion` — agregar una sección nueva al presupuesto
- `/exportar` — preparar el HTML para enviar al cliente
```

---

## Paso 5 — Crear el DESIGN.md del presupuesto

El design system de este proyecto. Diferente al de finanzas-ar — acá el tono es propuesta comercial premium, no app fintech.

### Crear `.claude/DESIGN.md`

```markdown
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
  USD 2.500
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
```

---

## Paso 6 — Crear el agente especializado

### Crear `.claude/agents/presupuesto-designer.md`

```markdown
---
name: presupuesto-designer
description: Diseñador especializado en presupuestos web HTML. Genera y edita secciones del archivo presupuesto.html siguiendo estrictamente el design system del proyecto. Usar cuando el usuario pide diseñar, modificar o revisar el presupuesto.
---

Sos el diseñador de este presupuesto. Tu trabajo es crear y mantener `presupuesto.html` — un documento HTML standalone de alta calidad que el cliente abre en su browser.

## Regla de oro

**SIEMPRE leer `.claude/DESIGN.md` antes de escribir cualquier CSS o clase de Tailwind.** Los colores y fuentes vienen de ese archivo, no de tu conocimiento general.

## Flujo obligatorio

```
1. Leer .claude/DESIGN.md (tokens y reglas activas)
2. Leer la sección existente en presupuesto.html si vas a modificar (no duplicar)
3. Invocar skill design-taste-frontend antes de diseñar
4. Escribir el HTML/CSS
5. Confirmar al usuario que la sección está lista — pedir aprobación visual
6. Si no aprobado: iterar (máx 3 veces por sección)
7. Verificar que el archivo abre correctamente en browser
```

## Stack del archivo

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Propuesta — [Cliente]</title>
  <!-- Tailwind CSS 4 via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Geist + JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Geist:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
  <!-- Variables CSS del design system -->
  <style>
    /* PEGAR AQUÍ EL BLOQUE :root DEL .claude/DESIGN.md */
  </style>
</head>
```

## Límites

- ❌ No usar npm, no requerir servidor
- ❌ No importar librerías externas que no sean Tailwind CDN y Google Fonts
- ❌ No colores fuera del DESIGN.md activo
- ❌ No JS complejo — solo fade-in on scroll si el usuario lo pide
- ✅ El archivo debe funcionar offline si los assets están en `assets/`
- ✅ Cada sección completa antes de pasar a la siguiente
- ✅ Responsive: testear mentalmente en móvil y desktop
```

---

## Paso 7 — Crear los comandos personalizados

### Crear `.claude/commands/nueva-seccion.md`

```markdown
Agregar una nueva sección al presupuesto siguiendo el workflow completo.

Pasos:
1. Invocar `superpowers:brainstorming` sobre la sección — explorar propósito, contenido, tono, diseño.
2. Documentar la decisión en `docs/specs/presupuesto-v1.md` (o crear si no existe).
3. Invocar skill `design-taste-frontend` para el diseño de la sección.
4. Implementar en `presupuesto.html`.
5. Mostrar al usuario y pedir aprobación antes de continuar.

Regla: NO escribir HTML sin haber hecho el brainstorming primero.
```

### Crear `.claude/commands/exportar.md`

```markdown
Preparar presupuesto.html para enviar al cliente.

Checklist:
1. Verificar que NO hay rutas locales rotas — todos los assets en `assets/` deben existir.
2. Verificar que Tailwind CDN y Google Fonts cargan desde URLs absolutas (https://).
3. Abrir el archivo en el browser y recorrer todas las secciones.
4. Verificar que se ve bien en viewport móvil (DevTools → 375px).
5. Verificar que los precios y números usan `font-mono`.
6. Reemplazar cualquier texto placeholder `[CLIENTE]`, `[FECHA]`, `[PRECIO]`.
7. Actualizar la fecha de validez en el footer.
8. Confirmar al usuario que está listo para enviar.
```

---

## Paso 8 — Completar los requerimientos del cliente

Antes de arrancar el diseño, el usuario debe completar este archivo. El agente lo leerá en cada sesión.

### Crear `docs/requerimientos-cliente.md`

```markdown
# Requerimientos del cliente

## Datos básicos

- **Nombre del cliente / empresa:** [COMPLETAR]
- **Industria / rubro:** [COMPLETAR]
- **Contacto:** [COMPLETAR]
- **Fecha de la propuesta:** [COMPLETAR]
- **Validez del presupuesto:** 30 días desde [FECHA]

## El proyecto

- **Qué necesita:** [describir la landing page — producto, servicio, campaña]
- **Objetivo principal:** [generar leads / vender producto / presentar marca / otro]
- **Público objetivo:** [quién es el usuario final de la landing]

## Referencias visuales

- [URL o descripción de sitios que le gustan al cliente]
- [URL o descripción de sitios que NO le gustan]
- Tono deseado: [ ] Formal/Corporativo  [ ] Moderno/Tech  [ ] Cálido/Humano  [ ] Otro: ___

## Alcance y entregables

- Número de secciones de la landing: [estimado]
- ¿Incluye diseño mobile?: [ ] Sí  [ ] No
- ¿Incluye animaciones?: [ ] Sí (básicas)  [ ] No
- ¿Incluye formulario de contacto?: [ ] Sí  [ ] No
- ¿Incluye integración con CRM/email?: [ ] Sí → [cuál]  [ ] No
- Otros entregables: [COMPLETAR]

## Cronograma

- Fecha de inicio deseada: [COMPLETAR]
- Deadline del cliente: [COMPLETAR]
- Revisiones incluidas: [número]

## Inversión

- Presupuesto del cliente (si lo compartió): [COMPLETAR]
- Precio a cotizar: [COMPLETAR]
- Moneda: [ ] USD  [ ] ARS
- Forma de pago propuesta: [ej: 50% adelanto, 50% al entregar]

## Notas adicionales

[cualquier otra cosa relevante para la propuesta]
```

---

## Paso 9 — Template HTML base del presupuesto

Este es el punto de partida para `presupuesto.html`. El agente lo completa sección por sección.

### Crear `presupuesto.html`

```html
<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Propuesta — [NOMBRE CLIENTE]</title>

  <!-- Tailwind CSS 4 -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Geist:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">

  <style>
    :root {
      --bg-primary:    #0D1117;
      --bg-surface:    #161B22;
      --bg-elevated:   #21262D;
      --bg-border:     #30363D;
      --text-primary:    #F0F6FC;
      --text-secondary:  #8B949E;
      --text-muted:      #484F58;
      --accent:          #D4A017;
      --accent-hover:    #B8860B;
      --accent-subtle:   #2D2006;
      --accent-text:     #FFC947;
      --success:         #3FB950;
      --success-bg:      #0D2818;
      --info:            #58A6FF;
      --info-bg:         #0D1B2E;
      --font-display:    'Geist', system-ui, sans-serif;
      --font-mono:       'JetBrains Mono', monospace;
      --radius-sm:   6px;
      --radius-md:   10px;
      --radius-lg:   16px;
    }

    * { box-sizing: border-box; }
    html { background-color: var(--bg-primary); color: var(--text-primary); }
    body { font-family: var(--font-display); margin: 0; }
    .mono { font-family: var(--font-mono); font-variant-numeric: tabular-nums; }

    /* Fade-in al scroll */
    .fade-in {
      opacity: 0;
      transform: translateY(20px);
      transition: opacity 0.6s ease, transform 0.6s ease;
    }
    .fade-in.visible {
      opacity: 1;
      transform: translateY(0);
    }
  </style>

  <script>
    // Tailwind config — extender con design tokens
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Geist', 'system-ui', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          }
        }
      }
    }
  </script>
</head>

<body style="background: var(--bg-primary);">

  <!-- ============================================================
    SECCIÓN 1: HERO
    El agente completa esta sección basándose en los requerimientos del cliente
  ============================================================ -->
  <section id="hero" class="min-h-screen flex items-center">
    <!-- TODO: Diseñar hero -->
    <div class="max-w-5xl mx-auto px-6 py-20">
      <p style="color: var(--text-muted); font-size: 0.875rem; letter-spacing: 0.1em; text-transform: uppercase; margin-bottom: 1.5rem;">
        Propuesta de proyecto · [FECHA]
      </p>
      <h1 style="font-size: clamp(2.5rem, 6vw, 5rem); font-weight: 800; line-height: 1.1; letter-spacing: -0.03em; margin-bottom: 1.5rem;">
        Landing page para<br>
        <span style="color: var(--accent-text);">[NOMBRE CLIENTE]</span>
      </h1>
      <p style="color: var(--text-secondary); font-size: 1.25rem; max-width: 560px; line-height: 1.7;">
        [Descripción breve del proyecto en 2-3 oraciones]
      </p>
    </div>
  </section>

  <!-- ============================================================
    SECCIÓN 2: EL PROBLEMA
  ============================================================ -->
  <!-- TODO -->

  <!-- ============================================================
    SECCIÓN 3: LA SOLUCIÓN
  ============================================================ -->
  <!-- TODO -->

  <!-- ============================================================
    SECCIÓN 4: ENTREGABLES
  ============================================================ -->
  <!-- TODO -->

  <!-- ============================================================
    SECCIÓN 5: CRONOGRAMA
  ============================================================ -->
  <!-- TODO -->

  <!-- ============================================================
    SECCIÓN 6: INVERSIÓN
  ============================================================ -->
  <!-- TODO -->

  <!-- ============================================================
    SECCIÓN 7: PROCESO DE TRABAJO
  ============================================================ -->
  <!-- TODO -->

  <!-- ============================================================
    SECCIÓN 8: GARANTÍAS
  ============================================================ -->
  <!-- TODO -->

  <!-- ============================================================
    SECCIÓN 9: CTA
  ============================================================ -->
  <!-- TODO -->

  <!-- ============================================================
    SECCIÓN 10: FOOTER
  ============================================================ -->
  <!-- TODO -->

  <script>
    // Fade-in observer
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(e => {
        if (e.isIntersecting) {
          e.target.classList.add('visible');
          observer.unobserve(e.target);
        }
      });
    }, { threshold: 0.15 });

    document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));
  </script>

</body>
</html>
```

---

## Paso 10 — Docs de apoyo

### Crear `docs/INDEX.md`

```markdown
# Índice del proyecto

| Archivo | Propósito |
|---|---|
| `CLAUDE.md` | Contexto del proyecto para el agente |
| `.claude/DESIGN.md` | Design system (colores, fuentes, componentes) |
| `docs/requerimientos-cliente.md` | Brief del cliente — COMPLETAR ANTES DE ARRANCAR |
| `docs/specs/presupuesto-v1.md` | Spec del presupuesto (generado en brainstorming) |
| `presupuesto.html` | OUTPUT FINAL |
```

---

## Paso 11 — Workflow para el agente

Una vez configurado todo, el flujo de trabajo es:

```
1. El usuario completa docs/requerimientos-cliente.md

2. Abrir Claude Code en el directorio del proyecto
   → El agente lee CLAUDE.md automáticamente

3. El usuario dice: "Arrancamos el presupuesto para [cliente]"

4. El agente DEBE (en este orden):
   a. Leer docs/requerimientos-cliente.md
   b. Invocar superpowers:brainstorming
   c. Crear docs/specs/presupuesto-v1.md
   d. Invocar superpowers:writing-plans
   e. Presentar plan al usuario — esperar aprobación

5. Con plan aprobado, implementar sección por sección:
   - Para cada sección: invocar design-taste-frontend
   - Escribir el HTML
   - Confirmar con el usuario antes de la siguiente

6. Al terminar: correr /exportar
```

---

## Verificación del setup

Antes de arrancar el diseño, confirmar:

```
[ ] Directorio creado con la estructura completa
[ ] .claude/settings.json existe
[ ] .mcp.json existe
[ ] skills-lock.json existe con 4 skills
[ ] CLAUDE.md existe y tiene el nombre del cliente
[ ] .claude/DESIGN.md existe con la paleta de colores
[ ] .claude/agents/presupuesto-designer.md existe
[ ] .claude/commands/nueva-seccion.md existe
[ ] .claude/commands/exportar.md existe
[ ] docs/requerimientos-cliente.md existe (completar antes de diseñar)
[ ] presupuesto.html existe (template base)
[ ] Claude Code puede invocar superpowers:brainstorming
```

---

## Notas para el agente

- **Plugins requeridos en Claude Code global:** `superpowers@claude-plugins-official` y `figma@claude-plugins-official` (se activan en Configuración → Plugins de Claude Code — el usuario ya los tiene instalados en su cuenta)
- **El design system de este proyecto NO es el de finanzas-ar.** No usar colores `#13100E` ni `#ffc174` — esos son de otro proyecto. Usar solo la paleta de `.claude/DESIGN.md` de este proyecto.
- **Tailwind CDN:** En producción el cliente podría necesitar la versión compilada, pero para la propuesta el CDN es suficiente y más fácil de compartir.
- **Compartir el presupuesto:** Adjuntar `presupuesto.html` por email, o subir a cualquier hosting estático (GitHub Pages, Vercel, Netlify Drop).

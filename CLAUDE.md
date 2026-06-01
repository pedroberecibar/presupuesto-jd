# Proyecto: Presupuesto Landing Page — Javier Diaz

Propuesta comercial en formato web para el cliente Javier Diaz.
Output final: `presupuesto.html` — un archivo standalone que el cliente abre en su browser.

---

## Stack

| Capa | Tecnología |
|---|---|
| Markup | HTML5 semántico |
| Estilos | Tailwind CSS 4 via CDN (sin npm) |
| Fuentes | Google Fonts (Geist + JetBrains Mono) |
| JS | Vanilla JS mínimo (solo animaciones de scroll) |
| Assets | Imágenes en `assets/` — referenciar con rutas relativas |

**Abrir el resultado:** doble click en `presupuesto.html` o live server en VS Code.

---

## Contexto del cliente

- **Cliente:** Javier Diaz
- **Proyecto:** Sitio corporativo + portfolio de proyectos de inversión
- **Verticales:** Energía, Minería, Real Estate, Agro
- **Precio Etapa 1:** $550.000 ARS (desarrollo) + dominio y hosting aparte (recurrente anual)
- **Pago:** 50% adelanto, 50% contra entrega (sugerido)
- **Validez:** 30 días desde mayo 2026
- Ver `docs/requerimientos-cliente.md` para detalle completo

---

## Estructura del presupuesto

El HTML tiene estas secciones en orden:

1. **Hero** — nombre del proyecto, tagline centrado en el inversor, fecha
2. **El problema** — por qué Javier necesita esto ahora
3. **La solución** — enfoque por etapas + énfasis en que la Etapa 1 es base arquitectónica para integración 100% nativa con el sistema completo (roles, data room, dashboard)
4. **Entregables** — lista concreta de qué se entrega en Etapa 1
5. **Cronograma** — roadmap de las 4 etapas con estado visual
6. **Inversión** — $550.000 ARS + desglose hosting/dominio separado
7. **Proceso de trabajo** — cómo se trabaja juntos, iteraciones, comunicación
8. **Garantías** — revisiones incluidas, soporte post-entrega
9. **CTA** — próximo paso: cuestionario de relevamiento
10. **Footer** — firma Pedro, fecha, validez 30 días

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

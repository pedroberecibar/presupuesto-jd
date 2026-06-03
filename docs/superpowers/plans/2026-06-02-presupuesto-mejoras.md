# Presupuesto Javier Diaz — Plan de Mejoras

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Resolver los 10 problemas identificados en `docs/analisis_presupuesto_javier_diaz.md` para llevar el presupuesto a un nivel listo para enviar al cliente.

**Architecture:** Ediciones quirúrgicas sobre `presupuesto.html` — un archivo HTML standalone con Tailwind CDN, CSS custom con variables, y JS mínimo. Sin build step, sin framework. Cada tarea edita secciones específicas sin tocar el diseño visual.

**Tech Stack:** HTML5, Tailwind CSS 4 CDN, CSS variables, JS vanilla (IntersectionObserver). Archivo único en `presupuesto.html`.

---

## Mapa de archivos

| Archivo | Qué cambia |
|---|---|
| `presupuesto.html` | Todas las ediciones — secciones 1-10 y `<head>` |
| `docs/superpowers/plans/2026-06-02-presupuesto-mejoras.md` | Este plan |

---

## Task 1: Quick wins — título, precio, meta tags (10 min)

**Archivos:**
- Modificar: `presupuesto.html` líneas 6, 377, 901

**Contexto:** Tres cambios de 1 línea cada uno. Máximo impacto, mínimo riesgo.

- [ ] **Step 1.1: Cambiar el título de la pestaña**

Buscar en `presupuesto.html`:
```html
  <title>Propuesta — Javier Diaz</title>
```
Reemplazar por:
```html
  <title>Propuesta Pedro Berecibar Studio | Javier Diaz</title>
```

- [ ] **Step 1.2: Agregar meta description y og:title después del title**

Después de la línea del `<title>`, agregar:
```html
  <meta name="description" content="Propuesta comercial de Pedro Berecibar Studio para Javier Diaz — sitio corporativo con portfolio de proyectos de inversión en energía, minería, real estate y agro.">
  <meta property="og:title" content="Propuesta Pedro Berecibar Studio | Javier Diaz">
  <meta property="og:description" content="Sitio corporativo + portfolio de proyectos de inversión. Etapa 1 de 4 — base arquitectónica para data room, área inversores y dashboard.">
```

- [ ] **Step 1.3: Cambiar el precio de $530.000 a $750.000 ARS**

Buscar en la sección Inversión (línea ~901):
```html
        <div style="font-family: var(--font-mono); font-size: 2.75rem; font-weight: 600; color: var(--accent-text); letter-spacing: -0.02em; line-height: 1; margin-bottom: 1rem;">$530.000 ARS</div>
```
Reemplazar por:
```html
        <div style="font-family: var(--font-mono); font-size: 2.75rem; font-weight: 600; color: var(--accent-text); letter-spacing: -0.02em; line-height: 1; margin-bottom: 0.35rem;">$750.000 ARS</div>
        <div style="font-family: var(--font-mono); font-size: 0.9rem; color: var(--text-muted); margin-bottom: 1rem; letter-spacing: 0.02em;">≈ USD 600 al tipo de cambio actual</div>
```

- [ ] **Step 1.4: Verificar en browser**

Abrir `presupuesto.html` con doble click. Verificar:
- La pestaña del browser dice "Propuesta Pedro Berecibar Studio | Javier Diaz"
- En la sección Inversión el precio grande dice `$750.000 ARS` con la línea de USD debajo

- [ ] **Step 1.5: Commit**

```bash
git add presupuesto.html
git commit -m "fix: precio $750k ARS + USD equivalente, título de pestaña y meta tags"
```

---

## Task 2: Sección "El problema" — personalización para el perfil de Javier

**Archivos:**
- Modificar: `presupuesto.html` líneas 510–536

**Contexto:** Los tres puntos son genéricos. Hay que personalizar el punto 2 con la realidad de un holding multi-vertical y agregar un cuarto punto sobre el data room como argumento específico para este perfil inversor.

- [ ] **Step 2.1: Actualizar el punto 2 — hacerlo específico al cliente**

Buscar el bloque del punto 2 (líneas ~517–525):
```html
        <div class="fade-in" style="display: flex; gap: 2rem; align-items: flex-start; transition-delay: 0.1s;">
          <span class="friction-number">2</span>
          <div style="padding-top: 0.5rem;">
            <h3 style="font-size: 1.1rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.5rem 0;">Cuatro verticales, cero visibilidad unificada</h3>
            <p style="color: var(--text-secondary); margin: 0; font-size: 0.975rem;">Energía, minería, real estate y agro son negocios distintos con el mismo dueño. Hoy no hay un lugar donde eso se vea claro.</p>
          </div>
        </div>
```
Reemplazar por:
```html
        <div class="fade-in" style="display: flex; gap: 2rem; align-items: flex-start; transition-delay: 0.1s;">
          <span class="friction-number">2</span>
          <div style="padding-top: 0.5rem;">
            <h3 style="font-size: 1.1rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.5rem 0;">Un holding con cuatro verticales sin presencia unificada transmite fragmentación, no escala</h3>
            <p style="color: var(--text-secondary); margin: 0; font-size: 0.975rem;">Energía, minería, real estate y agro son negocios con el mismo dueño. Sin un punto de entrada único, cada vertical pierde la fuerza del conjunto.</p>
          </div>
        </div>
```

- [ ] **Step 2.2: Agregar el punto 4 después del separador del punto 3**

Después del último `<div style="height: 1px; background: var(--bg-border); opacity: 0.5;"></div>` y del bloque del punto 3, agregar un nuevo separador + punto 4. Encontrar el cierre del bloque del punto 3 (después de `</div>` del punto 3) y agregar:

```html
        <div style="height: 1px; background: var(--bg-border); opacity: 0.5;"></div>

        <div class="fade-in" style="display: flex; gap: 2rem; align-items: flex-start; transition-delay: 0.2s;">
          <span class="friction-number">4</span>
          <div style="padding-top: 0.5rem;">
            <h3 style="font-size: 1.1rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.5rem 0;">Los inversores necesitan un data room — y hoy no existe</h3>
            <p style="color: var(--text-secondary); margin: 0; font-size: 0.975rem;">A medida que el negocio crece, los socios y fondos van a pedir documentación, NDAs y acceso controlado. La Etapa 1 es donde se construye esa base.</p>
          </div>
        </div>
```

- [ ] **Step 2.3: Verificar en browser**

Abrir `presupuesto.html`. En la sección "El contexto" verificar:
- Aparecen 4 puntos numerados (antes había 3)
- El punto 2 menciona "fragmentación, no escala"
- El punto 4 menciona "data room"

- [ ] **Step 2.4: Commit**

```bash
git add presupuesto.html
git commit -m "copy: personalizar sección problema con holding multi-vertical y data room"
```

---

## Task 3: Entregables — especificar SEO, correos, stack y contar páginas correctamente

**Archivos:**
- Modificar: `presupuesto.html` líneas 715–718

**Contexto:** "SEO básico" es vago. "Correos corporativos configurados" no dice cuántas ni con qué proveedor. "8 páginas" es incorrecto (hay 9 en la lista). Hay que especificar y agregar el stack técnico como badge.

- [ ] **Step 3.1: Corregir la card de SEO + correos con detalle concreto**

Buscar la última card de entregables:
```html
        <div class="entregable-card">
          <h3 style="font-size: 0.95rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.4rem 0;">SEO básico + SSL + correos corporativos</h3>
          <p style="font-size: 0.85rem; color: var(--text-secondary); margin: 0; line-height: 1.6;">Configuración técnica inicial</p>
        </div>
```
Reemplazar por:
```html
        <div class="entregable-card">
          <h3 style="font-size: 0.95rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.4rem 0;">SEO técnico + SSL + correos corporativos</h3>
          <p style="font-size: 0.85rem; color: var(--text-secondary); margin: 0; line-height: 1.6;">Títulos, metas, Open Graph, sitemap XML, robots.txt y velocidad (PageSpeed 80+). Hasta 5 cuentas @dominio con Zoho Mail o Google Workspace.</p>
        </div>
```

- [ ] **Step 3.2: Agregar badge de stack técnico y nota de páginas**

Buscar al final de la sección de entregables, el bloque `<!-- Lo que viene -->` (líneas ~721–731), agregar antes de ese bloque:

```html
      <!-- Stack técnico -->
      <div class="fade-in" style="margin-top: 2rem; display: flex; align-items: center; gap: 0.75rem; flex-wrap: wrap; transition-delay: 0.15s;">
        <span style="font-size: 0.72rem; letter-spacing: 0.1em; text-transform: uppercase; color: var(--text-muted); font-weight: 500;">Stack:</span>
        <span style="font-size: 0.8rem; color: var(--text-secondary); background: var(--bg-surface); border: 1px solid var(--bg-border); padding: 0.25rem 0.7rem; border-radius: var(--radius-sm);">Laravel + Livewire</span>
        <span style="font-size: 0.8rem; color: var(--text-secondary); background: var(--bg-surface); border: 1px solid var(--bg-border); padding: 0.25rem 0.7rem; border-radius: var(--radius-sm);">MySQL</span>
        <span style="font-size: 0.8rem; color: var(--text-secondary); background: var(--bg-surface); border: 1px solid var(--bg-border); padding: 0.25rem 0.7rem; border-radius: var(--radius-sm);">Tailwind CSS</span>
        <span style="font-size: 0.8rem; color: var(--text-secondary); background: var(--bg-surface); border: 1px solid var(--bg-border); padding: 0.25rem 0.7rem; border-radius: var(--radius-sm);">VPS dedicado</span>
        <span style="font-size: 0.72rem; color: var(--text-muted); margin-left: 0.25rem;">— arquitectura nativa para Etapas 2–4</span>
      </div>
```

- [ ] **Step 3.3: Corregir "8 páginas" en la sección de Inversión**

Buscar en la sección de Inversión (checklist):
```html
            <span style="color: var(--text-primary); font-size: 0.975rem; font-weight: 500;">8 páginas funcionales listas para publicar</span>
```
Reemplazar por:
```html
            <span style="color: var(--text-primary); font-size: 0.975rem; font-weight: 500;">Hasta 9 páginas funcionales listas para publicar</span>
```

- [ ] **Step 3.4: Verificar en browser**

Abrir `presupuesto.html`. En la sección Entregables verificar:
- La última card dice "Títulos, metas, Open Graph, sitemap XML, robots.txt..." y menciona "Zoho Mail"
- Aparece el bloque de badges de stack justo antes de "En las próximas etapas"
- En la sección Inversión dice "Hasta 9 páginas"

- [ ] **Step 3.5: Commit**

```bash
git add presupuesto.html
git commit -m "copy: especificar SEO, correos corporativos, stack técnico y corregir conteo de páginas"
```

---

## Task 4: Garantías — agregar límites concretos + compatibilidad de browsers

**Archivos:**
- Modificar: `presupuesto.html` líneas 1029–1037

**Contexto:** "Las revisiones están incluidas" sin cantidad y "30 días de soporte" sin alcance son garantías vacías que pueden generar conflictos post-entrega.

- [ ] **Step 4.1: Especificar la card de revisiones**

Buscar la primera garantia-card (la grande con border-left accent):
```html
          <h3 style="font-size: 1.05rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.6rem 0;">El resultado final es el que acordamos</h3>
          <p style="font-size: 0.9rem; color: var(--text-secondary); margin: 0; line-height: 1.65;">Si hay algo que no representa el brief original, lo resolvemos. Las revisiones están incluidas para llegar a ese punto.</p>
```
Reemplazar por:
```html
          <h3 style="font-size: 1.05rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.6rem 0;">El resultado final es el que acordamos</h3>
          <p style="font-size: 0.9rem; color: var(--text-secondary); margin: 0; line-height: 1.65;">Incluye hasta 3 rondas de revisión en diseño y 1 ronda en desarrollo. Si algo no representa el brief original, lo resolvemos dentro de ese marco.</p>
```

- [ ] **Step 4.2: Especificar la card de soporte**

Buscar la card de soporte (30 días):
```html
          <h3 style="font-size: 1.05rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.6rem 0;">30 días de soporte post-entrega</h3>
          <p style="font-size: 0.9rem; color: var(--text-secondary); margin: 0; line-height: 1.65;">Dudas, ajustes menores o algo que no funcione bien — estamos disponibles el mes siguiente a la entrega.</p>
```
Reemplazar por:
```html
          <h3 style="font-size: 1.05rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.6rem 0;">30 días de soporte técnico post-entrega</h3>
          <p style="font-size: 0.9rem; color: var(--text-secondary); margin: 0; line-height: 1.65;">Corrección de bugs y ajustes menores de contenido. No incluye nuevas funcionalidades. Garantía de funcionamiento en Chrome, Safari, Firefox y Edge — desktop y mobile.</p>
```

- [ ] **Step 4.3: Verificar en browser**

En la sección Garantías verificar:
- La primera card grande dice "hasta 3 rondas de revisión en diseño y 1 ronda en desarrollo"
- La card de soporte dice "No incluye nuevas funcionalidades" y lista los browsers

- [ ] **Step 4.4: Commit**

```bash
git add presupuesto.html
git commit -m "copy: garantías con límites concretos — rondas de revisión, alcance de soporte y compatibilidad"
```

---

## Task 5: Cronograma — agregar fecha estimada de entrega

**Archivos:**
- Modificar: `presupuesto.html` líneas 740–806

**Contexto:** El cronograma suma 5–8 semanas pero sin fecha de entrega. Para un cliente que quiere arrancar, esto es ruido. Calculado desde el 2 de junio 2026: arranque esta semana → entre el 7 y el 28 de julio 2026.

- [ ] **Step 5.1: Cambiar el H2 del cronograma para incluir contexto de fecha**

Buscar:
```html
        ">Cómo llegamos al resultado</h2>
```
Reemplazar por:
```html
        ">De esta semana a julio</h2>
```

- [ ] **Step 5.2: Agregar nota de fecha estimada después del H2**

Después del H2 y antes del `</div>` que cierra el bloque `fade-in` del header (antes del `<div class="fade-in crono-track">`), agregar:

```html
      <div class="fade-in" style="margin-top: -2rem; margin-bottom: 3.5rem; transition-delay: 0.04s;">
        <p style="font-size: 0.975rem; color: var(--text-secondary); margin: 0; line-height: 1.7;">Si arrancamos esta semana, el sitio estaría <strong style="color: var(--text-primary);">listo entre el 7 y el 28 de julio</strong> — la diferencia depende de la velocidad de aprobación en diseño.</p>
      </div>
```

- [ ] **Step 5.3: Agregar milestone de feedback del cliente en fase de diseño**

Buscar la fase 2 del cronograma (la de "Diseño"):
```html
            <div style="font-size: 0.78rem; color: var(--text-secondary); margin-bottom: 0.5rem; line-height: 1.5;">Propuesta visual, mockups y ajustes hasta aprobación</div>
            <div style="font-size: 0.72rem; color: var(--text-muted); font-weight: 500;">1&ndash;2 semanas</div>
```
Reemplazar por:
```html
            <div style="font-size: 0.78rem; color: var(--text-secondary); margin-bottom: 0.5rem; line-height: 1.5;">Propuesta visual, mockups y aprobación del cliente</div>
            <div style="font-size: 0.72rem; color: var(--text-muted); font-weight: 500;">1&ndash;2 semanas <span style="color: var(--accent-text);">*</span></div>
```

Y después del `</div>` que cierra el crono-track, antes del `</div>` que cierra el max-width container, agregar:
```html
      <p class="fade-in" style="margin-top: 1.5rem; font-size: 0.78rem; color: var(--text-muted); line-height: 1.6; transition-delay: 0.15s;"><span style="color: var(--accent-text);">*</span> El plazo de diseño depende de la velocidad de feedback del cliente. Feedback en 48hs = diseño aprobado en una semana.</p>
```

- [ ] **Step 5.4: Verificar en browser**

En la sección Tiempos verificar:
- El título dice "De esta semana a julio"
- Aparece el párrafo "Si arrancamos esta semana, el sitio estaría listo entre el 7 y el 28 de julio"
- La fase 2 tiene el asterisco y la nota al pie explica la dependencia de aprobación

- [ ] **Step 5.5: Commit**

```bash
git add presupuesto.html
git commit -m "copy: cronograma con fecha estimada julio 2026 y dependencia de aprobación"
```

---

## Task 6: Sección Inversión — eliminar redundancia y agregar anclaje de valor

**Archivos:**
- Modificar: `presupuesto.html` líneas 828–887

**Contexto:** El checklist de la sección Inversión repite lo mismo que los Entregables. Hay que reemplazarlo por argumentos de valor únicos que justifiquen el precio y anclen la comparación.

- [ ] **Step 6.1: Cambiar el H2 de la sección Inversión**

Buscar en la sección Inversión:
```html
        ">Lo que incluye esta propuesta</h2>
```
Reemplazar por:
```html
        ">Por qué vale la inversión</h2>
```

- [ ] **Step 6.2: Reemplazar el checklist completo por argumentos de valor**

Buscar y reemplazar el bloque entero del checklist (desde `<div class="fade-in" style="display: flex; flex-direction: column; gap: 0.125rem; margin-bottom: 3.5rem;` hasta el `</div>` de cierre):

```html
      <div class="fade-in" style="display: flex; flex-direction: column; gap: 1.5rem; margin-bottom: 3.5rem; transition-delay: 0.06s;">

        <div style="display: flex; gap: 1.5rem; align-items: flex-start;">
          <div style="min-width: 2.5rem; height: 2.5rem; background: var(--accent-subtle); border: 1px solid var(--accent); border-radius: var(--radius-sm); display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
            <span style="color: var(--accent-text); font-size: 0.9rem; font-weight: 700;">01</span>
          </div>
          <div>
            <h3 style="font-size: 1rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.35rem 0;">Diseño artesanal, no un template</h3>
            <p style="font-size: 0.9rem; color: var(--text-secondary); margin: 0; line-height: 1.65;">Una agencia tradicional cobra el doble o el triple por entregar un WordPress con un tema comprado. Acá el diseño es a medida — y el código también.</p>
          </div>
        </div>

        <div style="display: flex; gap: 1.5rem; align-items: flex-start;">
          <div style="min-width: 2.5rem; height: 2.5rem; background: var(--accent-subtle); border: 1px solid var(--accent); border-radius: var(--radius-sm); display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
            <span style="color: var(--accent-text); font-size: 0.9rem; font-weight: 700;">02</span>
          </div>
          <div>
            <h3 style="font-size: 1rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.35rem 0;">Un activo digital que trabaja solo</h3>
            <p style="font-size: 0.9rem; color: var(--text-secondary); margin: 0; line-height: 1.65;">Un sitio bien hecho genera credibilidad las 24 horas. Cada inversión que se presente, cada socio que busque información — siempre encuentran un lugar profesional.</p>
          </div>
        </div>

        <div style="display: flex; gap: 1.5rem; align-items: flex-start;">
          <div style="min-width: 2.5rem; height: 2.5rem; background: var(--accent-subtle); border: 1px solid var(--accent); border-radius: var(--radius-sm); display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
            <span style="color: var(--accent-text); font-size: 0.9rem; font-weight: 700;">03</span>
          </div>
          <div>
            <h3 style="font-size: 1rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.35rem 0;">Base para el sistema completo — sin rehacer nada</h3>
            <p style="font-size: 0.9rem; color: var(--text-secondary); margin: 0; line-height: 1.65;">El stack (Laravel + Livewire) está elegido para que las Etapas 2, 3 y 4 se agreguen sin migrar ni reescribir. El costo de no hacerlo bien hoy es mayor en el futuro.</p>
          </div>
        </div>

      </div>
```

- [ ] **Step 6.3: Verificar en browser**

En la sección Inversión verificar:
- No aparece el checklist de items (ya no hay ticks)
- Aparecen los 3 bloques numerados 01, 02, 03
- Cada bloque tiene título + párrafo
- La card de precio sigue igual debajo

- [ ] **Step 6.4: Commit**

```bash
git add presupuesto.html
git commit -m "copy: inversión — reemplazar checklist redundante por 3 argumentos de valor con anclaje de precio"
```

---

## Task 7: Proceso de trabajo — diferenciar del cronograma con foco en comunicación

**Archivos:**
- Modificar: `presupuesto.html` líneas 933–958

**Contexto:** La sección "Proceso de trabajo" repite las mismas fases 1-2-3 del cronograma. Si se mantiene, debe aportar algo diferente: el canal y la frecuencia de comunicación durante el proyecto.

- [ ] **Step 7.1: Cambiar el H2 de la sección Proceso de trabajo**

Buscar:
```html
        ">Simple y directo</h2>
```
Reemplazar por:
```html
        ">Cómo nos comunicamos</h2>
```

- [ ] **Step 7.2: Reemplazar los 3 pasos repetidos por 3 compromisos de comunicación**

Buscar y reemplazar el bloque `<div style="display: flex; flex-direction: column; gap: 3.5rem;">` completo (los tres pasos 1-2-3 del proceso) hasta su cierre `</div>`:

```html
      <div style="display: flex; flex-direction: column; gap: 3.5rem;">

        <div class="fade-in" style="display: grid; grid-template-columns: auto 1fr; gap: 2rem; align-items: start; transition-delay: 0.05s;">
          <span class="proceso-step-number">→</span>
          <div style="padding-top: 0.75rem;">
            <h3 style="font-size: 1.15rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.6rem 0;">WhatsApp para lo rápido, email para lo formal</h3>
            <p style="color: var(--text-secondary); margin: 0; font-size: 0.975rem; line-height: 1.7; max-width: 600px;">El canal principal es WhatsApp. Comentarios de diseño, decisiones de contenido, dudas — todo por ahí. El contrato y las entregas formales van por email.</p>
          </div>
        </div>

        <div class="fade-in" style="display: grid; grid-template-columns: auto 1fr; gap: 2rem; align-items: start; transition-delay: 0.1s;">
          <span class="proceso-step-number">→</span>
          <div style="padding-top: 0.75rem;">
            <h3 style="font-size: 1.15rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.6rem 0;">Update semanal, sin que tengas que preguntar</h3>
            <p style="color: var(--text-secondary); margin: 0; font-size: 0.975rem; line-height: 1.7; max-width: 600px;">Cada viernes te mando un resumen breve: qué avanzó, qué sigue, si hay algo que necesito de tu lado. Nunca vas a estar en la oscuridad sobre el estado del proyecto.</p>
          </div>
        </div>

        <div class="fade-in" style="display: grid; grid-template-columns: auto 1fr; gap: 2rem; align-items: start; transition-delay: 0.15s;">
          <span class="proceso-step-number">→</span>
          <div style="padding-top: 0.75rem;">
            <h3 style="font-size: 1.15rem; font-weight: 600; color: var(--text-primary); margin: 0 0 0.6rem 0;">Decisiones rápidas, sin reuniones innecesarias</h3>
            <p style="color: var(--text-secondary); margin: 0; font-size: 0.975rem; line-height: 1.7; max-width: 600px;">Las preguntas de diseño te las mando con opciones concretas — A o B — para que puedas responder en 2 minutos. Si algo necesita una llamada, la coordinamos rápido.</p>
          </div>
        </div>

      </div>
```

- [ ] **Step 7.3: Verificar en browser**

En la sección "Cómo nos comunicamos" verificar:
- Los tres bloques usan "→" como número
- Los títulos son "WhatsApp para lo rápido...", "Update semanal..." y "Decisiones rápidas..."
- Ya no repite las fases Relevamiento/Diseño/Desarrollo

- [ ] **Step 7.4: Commit**

```bash
git add presupuesto.html
git commit -m "copy: proceso de trabajo — reemplazar fases repetidas por compromisos de comunicación"
```

---

## Task 8: CTA — mejorar el copy de cierre

**Archivos:**
- Modificar: `presupuesto.html` líneas 1092–1100

**Contexto:** "Sin costo, sin compromiso — solo para entender si somos el fit correcto" suena a que el proveedor está evaluando al cliente. Para alguien que todavía no contrató nada, genera distancia.

- [ ] **Step 8.1: Reemplazar el párrafo debajo del H2 del CTA**

Buscar:
```html
      <p style="color: var(--text-secondary); font-size: 1.05rem; line-height: 1.7; margin: 0 0 2.75rem 0;">El primer paso es simple: escribime por WhatsApp. Sin costo, sin compromiso — solo para entender si somos el fit correcto.</p>
```
Reemplazar por:
```html
      <p style="color: var(--text-secondary); font-size: 1.05rem; line-height: 1.7; margin: 0 0 2.75rem 0;">El primer paso es simple: escribime por WhatsApp. En menos de 24 horas te cuento cómo arrancaríamos y qué necesito de tu lado para empezar.</p>
```

- [ ] **Step 8.2: Agregar micro-garantía debajo del botón CTA**

Buscar la línea del botón de CTA:
```html
      <a
        href="https://wa.me/543512482981?text=Hola%20Pedro%2C%20vi%20tu%20propuesta%20y%20quiero%20hablar%20del%20proyecto"
        class="cta-btn"
        target="_blank"
        rel="noopener noreferrer"
        style="margin-bottom: 2.5rem; font-size: 1.05rem;"
      >Escribime por WhatsApp &rarr;</a>
```
Reemplazar por:
```html
      <div style="display: flex; flex-direction: column; align-items: center; gap: 0.75rem; margin-bottom: 2.5rem;">
        <a
          href="https://wa.me/543512482981?text=Hola%20Pedro%2C%20vi%20tu%20propuesta%20y%20quiero%20hablar%20del%20proyecto"
          class="cta-btn"
          target="_blank"
          rel="noopener noreferrer"
          style="font-size: 1.05rem;"
        >Escribime por WhatsApp &rarr;</a>
        <span style="font-size: 0.82rem; color: var(--text-muted);">Sin formularios largos ni reuniones innecesarias.</span>
      </div>
```

- [ ] **Step 8.3: Verificar en browser**

En la sección CTA verificar:
- El párrafo dice "En menos de 24 horas te cuento cómo arrancaríamos"
- Debajo del botón aparece "Sin formularios largos ni reuniones innecesarias."

- [ ] **Step 8.4: Commit**

```bash
git add presupuesto.html
git commit -m "copy: CTA — párrafo de cierre orientado al cliente y micro-garantía bajo el botón"
```

---

## Task 9: Nueva sección — Sobre Pedro / credenciales (entre Garantías y CTA)

**Archivos:**
- Modificar: `presupuesto.html` — agregar sección nueva entre `<hr class="section-sep">` post-garantías y la sección CTA

**Contexto:** No hay prueba social ni credenciales. Para un cliente inversor, esto es una objeción no resuelta. La sección debe ser breve: quién sos, formación, enfoque, qué tipo de proyectos hacés. Si hay un portfolio real, se puede agregar el link.

- [ ] **Step 9.1: Agregar la sección "Sobre el estudio" entre Garantías y CTA**

Buscar el `<hr class="section-sep">` que está entre las secciones de Garantías y CTA (línea ~1059). Después de ese `<hr>`, insertar la nueva sección completa:

```html
  <!-- ============================================================ -->
  <!-- SECCIÓN 8.5: SOBRE EL ESTUDIO                                -->
  <!-- ============================================================ -->
  <section style="padding: 7rem 2rem; background: var(--bg-surface);">
    <div style="max-width: 900px; margin: 0 auto;">

      <div class="fade-in" style="margin-bottom: 3rem;">
        <p class="section-label">Quién lo hace</p>
        <h2 style="
          font-size: clamp(1.75rem, 4vw, 3rem);
          font-weight: 600;
          letter-spacing: -0.025em;
          line-height: 1.15;
          color: var(--text-primary);
          margin: 0;
        ">Pedro Berecibar Studio</h2>
      </div>

      <div class="fade-in" style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; transition-delay: 0.06s;">

        <div style="
          background: var(--bg-primary);
          border: 1px solid var(--bg-border);
          border-radius: var(--radius-lg);
          padding: 2rem;
        ">
          <p style="font-size: 0.72rem; letter-spacing: 0.1em; text-transform: uppercase; color: var(--text-muted); font-weight: 500; margin: 0 0 1rem 0;">Enfoque</p>
          <p style="font-size: 0.975rem; color: var(--text-secondary); margin: 0; line-height: 1.75;">Diseño y desarrollo de sitios web para empresas que necesitan presencia profesional y escalable. Trabajo directo sin intermediarios — desde el diseño hasta el deploy.</p>
        </div>

        <div style="
          background: var(--bg-primary);
          border: 1px solid var(--bg-border);
          border-radius: var(--radius-lg);
          padding: 2rem;
        ">
          <p style="font-size: 0.72rem; letter-spacing: 0.1em; text-transform: uppercase; color: var(--text-muted); font-weight: 500; margin: 0 0 1rem 0;">Stack y experiencia</p>
          <p style="font-size: 0.975rem; color: var(--text-secondary); margin: 0; line-height: 1.75;">Especialización en Laravel, Livewire y diseño de interfaces. Proyectos en sectores de finanzas, real estate y servicios profesionales.</p>
        </div>

      </div>

      <!-- Nota sobre portfolio — Pedro puede actualizar esto -->
      <div class="fade-in" style="
        margin-top: 1.5rem;
        padding: 1.25rem 1.5rem;
        background: var(--bg-primary);
        border: 1px solid var(--bg-border);
        border-radius: var(--radius-md);
        display: flex; align-items: center; justify-content: space-between; gap: 1rem; flex-wrap: wrap;
        transition-delay: 0.1s;
      ">
        <p style="font-size: 0.875rem; color: var(--text-secondary); margin: 0; line-height: 1.65;">Trabajos anteriores disponibles bajo solicitud.</p>
        <a href="mailto:berecibarpedro23@gmail.com" style="
          font-size: 0.82rem; color: var(--accent-text); text-decoration: none;
          border: 1px solid var(--accent); padding: 0.35rem 0.9rem; border-radius: var(--radius-sm);
          transition: background 0.15s;
        " onmouseover="this.style.background='var(--accent-subtle)'" onmouseout="this.style.background='transparent'">Solicitar portfolio →</a>
      </div>

    </div>
  </section>

  <hr class="section-sep">
```

- [ ] **Step 9.2: Verificar en browser**

Scrollear entre Garantías y el CTA. Verificar:
- Aparece la sección "Quién lo hace / Pedro Berecibar Studio"
- Hay dos cards en grilla: "Enfoque" y "Stack y experiencia"
- Aparece la barra de "Solicitar portfolio"
- El layout no rompe en mobile (las cards deben apilarse)

- [ ] **Step 9.3: Agregar responsive al grid de la sección nueva**

En el bloque `<style>` del `<head>`, antes del cierre `</style>`, agregar:
```css
    /* Sobre el estudio — grid responsive */
    @media (max-width: 640px) {
      .sobre-grid { grid-template-columns: 1fr !important; }
    }
```

Y en el `<div class="fade-in" style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem;...">` de la sección nueva, agregar la clase `sobre-grid`:
```html
      <div class="fade-in sobre-grid" style="display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; transition-delay: 0.06s;">
```

- [ ] **Step 9.4: Commit**

```bash
git add presupuesto.html
git commit -m "feat: agregar sección 'Sobre el estudio' con credenciales y link a portfolio"
```

---

## Task 10: Detalles técnicos — nota de imágenes y email

**Archivos:**
- Modificar: `presupuesto.html` — ningún cambio de código, solo decisiones a documentar

**Contexto:** Las imágenes tienen rutas relativas `./docs/images/` que no funcionan si el HTML se abre desde otra carpeta. El email `berecibarpedro23@gmail.com` en el footer rompe la credibilidad. Estas son decisiones que el usuario (Pedro) debe tomar antes de enviar.

- [ ] **Step 10.1: Decidir sobre el email profesional**

**Opciones (elegir una antes de enviar):**
- **Opción A:** Registrar `pedroberecibar.com` o usar subdominio, configurar `hola@pedroberecibar.com` con Zoho Mail (gratis) y reemplazar todas las menciones de `berecibarpedro23@gmail.com` en el HTML.
- **Opción B (provisional):** Mantener el gmail pero asegurarse de que el cliente ya te conoce previamente y no es el primer punto de contacto.

Si se elige Opción A, hacer una búsqueda y reemplazo global de `berecibarpedro23@gmail.com` → el nuevo email.

- [ ] **Step 10.2: Decidir sobre las imágenes**

**Opciones (elegir una antes de enviar):**
- **Opción A — Hostear online:** Subir el `presupuesto.html` a Netlify Drop (drag & drop, gratis, sin cuenta) junto con la carpeta `docs/images/`. Compartir la URL al cliente. Las rutas relativas funcionan bien.
- **Opción B — Embeber en base64:** Ejecutar el script de abajo para convertir las imágenes a base64 e incrustarlas en el HTML. El archivo resultante es pesado (~2-4MB) pero funciona en cualquier contexto.
- **Opción C (no recomendada):** Enviar el HTML junto con la carpeta `docs/images/` como ZIP. El cliente tiene que descomprimir y abrir desde la carpeta correcta.

Script para Opción B (PowerShell):
```powershell
# Ejecutar desde el directorio del proyecto
$html = Get-Content "presupuesto.html" -Raw
Get-ChildItem ".\docs\images\*" -Include "*.png","*.jpg","*.webp" | ForEach-Object {
    $b64 = [Convert]::ToBase64String([IO.File]::ReadAllBytes($_.FullName))
    $mime = if ($_.Extension -eq ".png") { "image/png" } elseif ($_.Extension -eq ".jpg") { "image/jpeg" } else { "image/webp" }
    $dataUri = "data:$mime;base64,$b64"
    $relativePath = "./" + $_.FullName.Replace((Get-Location).Path + "\", "").Replace("\", "/")
    $html = $html.Replace($relativePath, $dataUri)
}
$html | Set-Content "presupuesto-standalone.html" -Encoding UTF8
Write-Host "Generado: presupuesto-standalone.html"
```

- [ ] **Step 10.3: Commit final con el archivo standalone (si se usa Opción B de imágenes)**

```bash
git add presupuesto-standalone.html
git commit -m "build: generar versión standalone con imágenes embebidas en base64"
```

---

## Resumen de tareas

| Task | Problema resuelto | Tiempo estimado |
|------|-------------------|-----------------|
| 1 | Precio + título + meta | 10 min |
| 2 | Problema genérico | 10 min |
| 3 | Entregables vagos + página count | 15 min |
| 4 | Garantías sin límites | 10 min |
| 5 | Plazos difusos | 10 min |
| 6 | Redundancia + anclaje de valor | 15 min |
| 7 | Proceso = cronograma repetido | 15 min |
| 8 | CTA copy débil | 5 min |
| 9 | Sin prueba social | 15 min |
| 10 | Email + imágenes (decisión) | Variable |

**Total:** ~1h45 de implementación + decisión sobre email/imágenes antes de enviar.

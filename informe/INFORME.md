# UD5 · Auditoría y corrección de accesibilidad y SEO

- **Alumno:** José Ángel Alejo Sillero
- **Código de control:** UD5-071F
- **Repositorio:** https://github.com/joseangelalejomachado/ud5-071f
- **Web publicada:** https://joseangelalejomachado.github.io/ud5-071f/
- **Web original publicada:** https://joseangelalejomachado.github.io/ud5-071f/original/

> **Uso de IA** (una línea, según el enunciado): _[COMPLETAR con lo que de verdad hayas hecho con la IA: por ejemplo, "He usado una IA como tutor para que me explique criterios WCAG y para preparar la estructura del repositorio; los hallazgos, mediciones, correcciones y el vídeo son míos."]_

> Todas las capturas están en `capturas/` y en ellas se ve el pie con el código `UD5-071F` o la URL de la web.

---

## Fase 1 · Auditoría inicial

### 1.1 Análisis automático

| Herramienta | Captura | Errores / alertas | Qué detecta | Qué no detecta |
|---|---|---|---|---|
| WAVE | `capturas/wave-antes.png` | | | |
| axe DevTools | `capturas/axe-antes.png` | | | |
| Lighthouse (Accesibilidad) | `capturas/lighthouse-antes.png` | | | |

Barreras que **no detectó ninguna** de las tres: _[completar]_

### 1.2 Revisión manual (protocolo de 10 pruebas)

| # | Prueba | Qué hice | Resultado | Hallazgos |
|---|---|---|---|---|
| 1 | Teclado (Tab, Mayús+Tab, Enter, Espacio, Esc) | | | |
| 2 | Foco (visible, en orden, nunca tapado) | | | |
| 3 | Lector de pantalla (encabezados, enlaces, campos) | | | |
| 4 | Zoom 200 %, 400 % y 320 px | | | |
| 5 | Espaciado de texto (bookmarklet Text Spacing) | | | |
| 6 | Contraste (textos, hover, foco, bordes e iconos) | | | |
| 7 | Formularios (enviar vacío, etiquetas, errores) | | | |
| 8 | Movimiento y tiempo (2 minutos sin tocar nada) | | | |
| 9 | Imágenes (el `alt` dice lo que se ve) | | | |
| 10 | Código (`lang`, `title`, meta, encabezados, ARIA, árbol de accesibilidad) | | | |

### 1.3 Registro de hallazgos

Prioridad: 1 = nivel A (bloquea el acceso), 2 = nivel AA, 3 = mejora recomendable.

| ID | Ubicación | Descripción | Criterio WCAG (nº y nombre) | Nivel | Principio | Detectado por | Evidencia | Quién se ve afectado | Prioridad |
|---|---|---|---|---|---|---|---|---|---|
| H01 | | | | | | | `capturas/h01.png` | | |

### 1.4 Reflexión (10 líneas máx.)

_[¿Qué porcentaje de tus hallazgos detectaron las herramientas automáticas? ¿Qué tipo de barreras se les escaparon y por qué?]_

---

## Fase 2 · Corrección hasta nivel AA

| ID | Commit | Rama | Criterio |
|---|---|---|---|
| H01 | `fix(H01): ...` | | |

### Las 3 correcciones más importantes

#### Corrección 1 · H__

**Antes**

```html

```

**Después**

```html

```

**Por qué esta solución:** _[...]_

#### Corrección 2 · H__

**Antes / Después / Por qué:** _[...]_

#### Corrección 3 · H__

**Antes / Después / Por qué:** _[...]_

---

## Fase 3 · Verificación

### 3.1 Test externos sobre la web publicada

| Herramienta | Captura | Resultado | Alertas restantes y por qué no son un fallo |
|---|---|---|---|
| WAVE | `capturas/wave-despues.png` | | |
| axe DevTools | `capturas/axe-despues.png` | | |
| Lighthouse (Accesibilidad) | `capturas/lighthouse-despues.png` | | |
| Validador HTML del W3C | `capturas/w3c.png` | | |
| PageSpeed Insights | `capturas/pagespeed.png` | | |

Protocolo manual repetido: _[resumen de las 10 pruebas tras las correcciones]_

### 3.2 Matriz de compatibilidad

| Navegador / tecnología | Dispositivo | Teclado | Lector de pantalla | Zoom 200 % | Observaciones |
|---|---|---|---|---|---|
| Chrome | Escritorio | | NVDA u Orca | | |
| Firefox | Escritorio | | NVDA u Orca | | |
| Edge o Safari | Escritorio | | — | | |
| Navegador móvil o emulación | Móvil 360 px | — | TalkBack o VoiceOver (si puedes) | | |

---

## Fase 4 · Visibilidad en buscadores

### 4.1 Problemas SEO encontrados y corregidos

| ID | Problema | Corrección | Commit |
|---|---|---|---|
| | | | |

Lighthouse SEO: `capturas/lighthouse-seo.png` → _[puntuación]_

### 4.2 Búsqueda local elegida

- **Búsqueda:** _[por ejemplo, "veterinario en Triana"]_
- **`title`:** _[...]_
- **`meta description`:** _[...]_
- **`h1`:** _[...]_
- **Justificación:** _[...]_

### 4.3 Datos estructurados (JSON-LD, schema.org)

- **Tipo:** _[LocalBusiness o subtipo]_
- **Validación:** `capturas/schema.png` (prueba de resultados enriquecidos de Google o validator.schema.org)

### 4.4 `robots.txt`, `sitemap.xml` y Open Graph

_[Qué has creado y qué contienen. Nota del enunciado: en GitHub Pages como proyecto, el `robots.txt` no tiene efecto real porque los buscadores solo lo leen en la raíz del dominio.]_

### 4.5 Tabla de solapamiento accesibilidad ↔ SEO

| # | Cambio | Efecto en accesibilidad | Efecto en SEO |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |

---

## Fase 5 · Vídeo

Enlace en `video.txt`.

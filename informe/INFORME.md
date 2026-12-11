# UD5 · Auditoría y corrección de accesibilidad y SEO

|                               |                                                                   |
| ----------------------------- | ----------------------------------------------------------------- |
| **Alumno**                    | José Ángel Alejo Sillero                                          |
| **Código de control**         | UD5-071F                                                          |
| **Repositorio**               | <https://github.com/joseangelalejomachado/ud5-071f>               |
| **Web corregida (publicada)** | <https://joseangelalejomachado.github.io/ud5-071f/>               |
| **Web original (publicada)**  | <https://joseangelalejomachado.github.io/ud5-071f/original/>      |
| **Negocio**                   | Respira Estudio, centro de yoga y pilates (San Bernardo, Sevilla) |

> **Uso de IA** (una línea, según el enunciado): _[COMPLETAR con lo que de verdad hayas hecho con la IA. Ejemplo: "He usado una IA como tutor para que me explique criterios WCAG, preparar la estructura del repositorio y revisar las capturas; los hallazgos, mediciones, correcciones y el vídeo son míos."]_
>
> Todas las capturas están en `capturas/` y en ellas se ve la URL de la web o el pie con el código `UD5-071F`.

---

## Fase 1 · Auditoría inicial

Auditoría hecha el **11/12/2026** sobre la web tal como se recibió (primer commit), publicada en GitHub Pages.

### 1.1 Análisis automático

| Herramienta                                      | Versión                     | Captura                                                                                                                                                | Resultado                                                                                                                 | Qué detecta                                                                                                                                                                                                    |
| ------------------------------------------------ | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| WAVE (extensión de Firefox)                      | _[versión]_                 | `capturas/wave-antes.png`, `capturas/wave-antes-detalle.png`, `capturas/wave-contraste1.png` a `capturas/wave-contraste4.png`                          | 2 errores, 4 errores de contraste, 12 alertas. AIM Score 7,4 / 10                                                         | 1 imagen sin texto alternativo, 1 botón vacío, 4 contrastes muy bajos (3,84:1). Alertas: 3 `alt` redundante, 1 sin `h1`, 1 posible encabezado, 1 posible lista, 6 enlaces redundantes                          |
| axe DevTools (axe-core 4.13.0, versión gratuita) | _[versión de la extensión]_ | `capturas/axe-antes-general1.png`, `capturas/axe-antes-general2.png`, `capturas/axe-antes-general3.png`                                                | **6 incidencias**: 2 críticas y 4 graves (análisis automático, WCAG 2.1 AA, mejores prácticas apagadas, 11/12/2026 20:43) | Botón sin texto discernible (crítica), 4 contrastes insuficientes de 3,84:1 (grave), 1 imagen sin texto alternativo (crítica). La versión gratuita no ofrece pruebas guiadas ni reglas avanzadas (son de pago) |
| Lighthouse 13.5.0 (axe-core 4.13.0)              | 13.5.0                      | `capturas/lighthouse-antes-resumido.pdf`, `capturas/lighthouse-antes-completo.pdf`, `capturas/lighthouse-antes.json`, `capturas/lighthouse-antes.html` | **Accesibilidad 84**, **SEO 82** (escritorio, modo navegación, 11/12/2026 20:32)                                          | Botón sin nombre accesible, imagen sin `alt`, contraste insuficiente (4 párrafos), áreas táctiles pequeñas (3 iconos de redes). SEO: 6 enlaces no rastreables (`javascript:void(0)`)                           |

#### Capturas de WAVE

En todas se ve la URL `joseangelalejomachado.github.io/ud5-071f/` o el contenido de la web publicada.

**Resumen y vista general de la página** (2 errores, 4 errores de contraste, 12 alertas):

![WAVE: resumen y vista de la página](capturas/wave-antes.png)

**Detalle de errores, alertas y características:**

![WAVE: detalle de alertas y características](capturas/wave-antes-detalle.png)

**Errores de contraste**, uno por tarjeta de Servicios, todos con ratio 3,84:1 (`#787978` sobre `#eff1ed`):

![WAVE: contraste en la tarjeta Clases para mayores](capturas/wave-contraste1.png)

![WAVE: contraste en la tarjeta Meditación](capturas/wave-contraste2.png)

![WAVE: contraste en la tarjeta Yoga para embarazadas](capturas/wave-contraste3.png)

![WAVE: contraste en la tarjeta Pilates máquina](capturas/wave-contraste4.png)

#### Capturas de axe DevTools

Análisis automático con la versión gratuita (axe-core 4.13.0) sobre la URL publicada, con el perfil WCAG 2.1 AA. Con esa versión solo se pueden ver las incidencias automáticas: las pruebas guiadas y las reglas avanzadas piden el plan de pago, y no se han usado.

**Resumen:** 6 incidencias (2 críticas y 4 graves) y primera incidencia, el botón sin texto discernible:

![axe DevTools: resumen y botón sin texto discernible](capturas/axe-antes-general1.png)

**Contraste (4 incidencias) e imagen sin texto alternativo:**

![axe DevTools: contraste e imagen sin alt](capturas/axe-antes-general2.png)

**Detalle de la imagen sin texto alternativo** (`img/IMG_1037.png`):

![axe DevTools: detalle de la imagen sin alt](capturas/axe-antes-general3.png)

#### Informes de Lighthouse

Generados el 11/12/2026 a las 20:32 sobre la URL publicada (escritorio, modo navegación, Lighthouse 13.5.0, categorías Accesibilidad y SEO).

| Archivo                                                                            | Contenido                                                                      |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [`capturas/lighthouse-antes-resumido.pdf`](capturas/lighthouse-antes-resumido.pdf) | Versión resumida: puntuaciones 84 y 82 y auditorías suspensas                  |
| [`capturas/lighthouse-antes-completo.pdf`](capturas/lighthouse-antes-completo.pdf) | Versión ampliada con todas las auditorías desplegadas                          |
| [`capturas/lighthouse-antes.json`](capturas/lighthouse-antes.json)                 | Informe en bruto (JSON), con selectores, fragmentos de código y ratios medidos |
| [`capturas/lighthouse-antes.html`](capturas/lighthouse-antes.html)                 | Informe HTML de Lighthouse                                                     |

**Barreras que no detectó ninguna de las tres herramientas:** _[completar tras la revisión manual: foco visible, orden de lectura, enlaces repetidos, idioma, etc. Solo las que hayas confirmado tú]_

### 1.2 Revisión manual (protocolo de 10 pruebas)

| #   | Prueba                                                                   | Qué hice | Resultado | Hallazgos |
| --- | ------------------------------------------------------------------------ | -------- | --------- | --------- |
| 1   | Teclado: Tab, Mayús+Tab, Enter, Espacio, Esc                             |          |           |           |
| 2   | Foco: visible, en orden lógico, nunca tapado                             |          |           |           |
| 3   | Lector de pantalla (NVDA): encabezados, enlaces, campos                  |          |           |           |
| 4   | Zoom 200 %, 400 % y 320 px de ancho                                      |          |           |           |
| 5   | Espaciado de texto (bookmarklet Text Spacing)                            |          |           |           |
| 6   | Contraste: textos, estados hover y foco, bordes e iconos                 |          |           |           |
| 7   | Formularios: enviar vacío, etiquetas, mensajes de error                  |          |           |           |
| 8   | Movimiento y tiempo: 2 minutos sin tocar nada                            |          |           |           |
| 9   | Imágenes: el `alt` dice lo que se ve                                     |          |           |           |
| 10  | Código: `lang`, `title`, meta, encabezados, ARIA, árbol de accesibilidad |          |           |           |

### 1.3 Registro de hallazgos

Prioridad: **1** = nivel A (bloquea el acceso), **2** = nivel AA, **3** = mejora recomendable.

Los hallazgos de esta tabla están confirmados por herramienta. Añade los que confirmes en la revisión manual.

| ID  | Ubicación                                                                          | Descripción                                                                                      | Criterio WCAG                      | Nivel | Principio   | Detectado por                                           | Evidencia                                                                                                                                    | Quién se ve afectado                                                      | Prioridad |
| --- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------- | ----- | ----------- | ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | --------- |
| H01 | `index.html` l. 23, `button.btn-icono` (lupa de la cabecera)                       | El botón no tiene nombre accesible: el icono SVG es `aria-hidden` y no hay texto ni `aria-label` | 4.1.2 Nombre, función, valor       | A     | Robusto     | WAVE (botón vacío), Lighthouse, axe DevTools            | `capturas/wave-antes-detalle.png`, `capturas/lighthouse-antes-resumido.pdf`, `capturas/axe-antes-general1.png`                               | Usuarios de lector de pantalla y de control por voz                       | 1         |
| H02 | `index.html` l. 50, tabla de precios, `img/IMG_1037.png` (fila "Clase suelta")     | La imagen no tiene atributo `alt`                                                                | 1.1.1 Contenido no textual         | A     | Perceptible | WAVE (alt ausente), Lighthouse, axe DevTools            | `capturas/wave-antes-detalle.png`, `capturas/lighthouse-antes-resumido.pdf`, `capturas/axe-antes-general3.png`                               | Usuarios de lector de pantalla                                            | 1         |
| H03 | `css/estilos.css` l. 86, `.tarjeta p` en `section#servicios` (4 tarjetas)          | Texto `#787978` sobre fondo `#eff1ed`: contraste **3,84:1**, el mínimo es 4,5:1                  | 1.4.3 Contraste (mínimo)           | AA    | Perceptible | WAVE (4 errores de contraste), Lighthouse, axe DevTools | `capturas/wave-contraste1.png` a `capturas/wave-contraste4.png`, `capturas/lighthouse-antes-resumido.pdf`, `capturas/axe-antes-general2.png` | Personas con baja visión o daltonismo, lectura con sol o pantalla pequeña | 2         |
| H04 | `css/estilos.css` l. 71, `footer.pie .redes a.red` (Instagram, Facebook, WhatsApp) | Las áreas táctiles miden 16×16 px, con 2 px de separación. El mínimo es 24×24 px                 | 2.5.8 Tamaño del objetivo (mínimo) | AA    | Operable    | Lighthouse (axe-core)                                   | `capturas/lighthouse-antes-resumido.pdf`                                                                                                     | Personas con temblor o movilidad reducida, usuarios de móvil              | 2         |

<!--
CANDIDATOS SIN CONFIRMAR (revisar a mano; borrar este bloque al terminar):
- l. 2: <html lang="en"> con contenido en español (3.1.1). Ojo: lang="en" en el eslogan (l. 29) es correcto.
- CSS l. 85: *:focus{outline:none!important} (2.4.7). Comprobar con Tab.
- l. 27: el título de portada es un div, no hay h1 (WAVE: "Missing first level heading").
- l. 35: cuatro enlaces "Leer más" iguales (2.4.4).
- l. 58: pasos con style="order:..." (orden visual distinto del DOM, 1.3.2).
- l. 60 y 62: campos de nombre y correo sin autocomplete (1.3.5).
- l. 17-20: enlaces con javascript:void(0). SEO: Lighthouse "enlaces no rastreables".
- CSS l. 88: borde de campos #dbdbdb sobre blanco (1.4.11).
- td-has-header en el JSON de Lighthouse, tabla de precios: no sale en el PDF. Verificar.
- NO TOCAR (parecen trampas): alt="" del separador, lang="en" del eslogan, aviso "se abre en pestaña nueva", carrusel con botón de pausa, tabla con role=region y tabindex.
-->

### 1.4 Reflexión (10 líneas máx.)

_[¿Qué porcentaje de tus hallazgos detectaron las herramientas automáticas? ¿Qué tipo de barreras se les escaparon y por qué? Escríbelo con tus palabras tras la revisión manual.]_

---

## Fase 2 · Corrección hasta nivel AA

Un commit por barrera, con mensajes del tipo `fix(H01): nombre accesible en el botón de búsqueda (4.1.2)`.

| ID  | Rama                          | Commit          | Criterio | Estado        |
| --- | ----------------------------- | --------------- | -------- | ------------- |
| H01 | `fix/H01-boton-buscador`      | `fix(H01): ...` | 4.1.2    | _[pendiente]_ |
| H02 | `fix/H02-alt-imagen-tabla`    | `fix(H02): ...` | 1.1.1    | _[pendiente]_ |
| H03 | `fix/H03-contraste-tarjetas`  | `fix(H03): ...` | 1.4.3    | _[pendiente]_ |
| H04 | `fix/H04-tamano-iconos-redes` | `fix(H04): ...` | 2.5.8    | _[pendiente]_ |

### Las 3 correcciones más importantes

#### Corrección 1 · H__

##### Antes

```html

```

##### Después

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

| Herramienta                | Captura                           | Resultado | Alertas restantes y por qué no son un fallo |
| -------------------------- | --------------------------------- | --------- | ------------------------------------------- |
| WAVE                       | `capturas/wave-despues.png`       |           |                                             |
| axe DevTools               | `capturas/axe-despues.png`        |           |                                             |
| Lighthouse (Accesibilidad) | `capturas/lighthouse-despues.pdf` |           |                                             |
| Validador HTML del W3C     | `capturas/w3c.png`                |           |                                             |
| PageSpeed Insights         | `capturas/pagespeed.png`          |           |                                             |

Protocolo manual repetido: _[resumen de las 10 pruebas tras las correcciones]_

### 3.2 Matriz de compatibilidad

| Navegador / tecnología      | Dispositivo  | Teclado | Lector de pantalla               | Zoom 200 % | Observaciones |
| --------------------------- | ------------ | ------- | -------------------------------- | ---------- | ------------- |
| Chrome                      | Escritorio   |         | NVDA                             |            |               |
| Firefox                     | Escritorio   |         | NVDA                             |            |               |
| Edge o Safari               | Escritorio   |         | —                                |            |               |
| Navegador móvil o emulación | Móvil 360 px | —       | TalkBack o VoiceOver (si puedes) |            |               |

---

## Fase 4 · Visibilidad en buscadores

### 4.1 Problemas SEO encontrados y corregidos

Lighthouse SEO antes: **82** (`capturas/lighthouse-antes-resumido.pdf`).

| ID  | Problema                                                                              | Corrección    | Commit |
| --- | ------------------------------------------------------------------------------------- | ------------- | ------ |
| S01 | 6 enlaces del menú con `javascript:void(0)`: Lighthouse los marca como no rastreables | _[pendiente]_ |        |
| S02 | Imagen sin `alt` (mismo caso que H02)                                                 | _[pendiente]_ |        |
| S03 | Faltan `robots.txt`, `sitemap.xml`, Open Graph y JSON-LD                              | _[pendiente]_ |        |

Lighthouse SEO después: `capturas/lighthouse-seo-despues.pdf` → _[puntuación, objetivo 100]_

### 4.2 Búsqueda local elegida

- **Búsqueda:** _[por ejemplo, "yoga y pilates en San Bernardo Sevilla"]_
- **`title`:** _[...]_
- **`meta description`:** _[...]_
- **`h1`:** _[...]_
- **Justificación:** _[...]_

### 4.3 Datos estructurados (JSON-LD, schema.org)

- **Tipo:** _[LocalBusiness o un subtipo]_
- **Validación:** `capturas/schema.png`

### 4.4 `robots.txt`, `sitemap.xml` y Open Graph

_[Qué has creado y qué contienen. Nota del enunciado: en GitHub Pages como proyecto, el `robots.txt` no tiene efecto real porque los buscadores solo lo leen en la raíz del dominio.]_

### 4.5 Cambios que mejoran a la vez accesibilidad y SEO

| #   | Cambio | Efecto en accesibilidad | Efecto en SEO |
| --- | ------ | ----------------------- | ------------- |
| 1   |        |                         |               |
| 2   |        |                         |               |
| 3   |        |                         |               |
| 4   |        |                         |               |
| 5   |        |                         |               |

---

## Fase 5 · Vídeo

Enlace en `video.txt` (Drive, compartido con el profesorado).

# UD5 · Auditoría y corrección de accesibilidad y SEO

|                               |                                                                   |
| ----------------------------- | ----------------------------------------------------------------- |
| **Alumno**                    | José Ángel Alejo Sillero                                          |
| **Código de control**         | UD5-071F                                                          |
| **Repositorio**               | <https://github.com/joseangelalejomachado/ud5-071f>               |
| **Web corregida (publicada)** | <https://joseangelalejomachado.github.io/ud5-071f/>               |
| **Web original (publicada)**  | <https://joseangelalejomachado.github.io/ud5-071f/original/>      |
| **Negocio**                   | Respira Estudio, centro de yoga y pilates (San Bernardo, Sevilla) |

> **Uso de IA:** he usado Claude como tutor y ayudante: me explicó criterios WCAG, me señaló posibles fallos que parecía haber dejado atrás y me ayudó a estructurar este informe, incluida la reflexión. También hizo las capturas `h05` a `h08`. El resto de pruebas y capturas y la revisión final son mías.
>
> Las capturas están en `capturas/`. En las que sirven de evidencia se ve la URL de la web o el código `UD5-071F`; las demás son detalles que las acompañan.

---
<div style="page-break-after: always;"></div>

> **Tabla de contenidos**

- [UD5 · Auditoría y corrección de accesibilidad y SEO](#ud5--auditoría-y-corrección-de-accesibilidad-y-seo)
  - [Fase 1 · Auditoría inicial](#fase-1--auditoría-inicial)
    - [1.1 Análisis automático](#11-análisis-automático)
      - [Capturas de WAVE](#capturas-de-wave)
      - [Capturas de axe DevTools](#capturas-de-axe-devtools)
      - [Informes de Lighthouse](#informes-de-lighthouse)
    - [1.2 Revisión manual (protocolo de 10 pruebas)](#12-revisión-manual-protocolo-de-10-pruebas)
    - [1.3 Registro de hallazgos](#13-registro-de-hallazgos)
    - [1.4 Reflexión (10 líneas máx.)](#14-reflexión-10-líneas-máx)
  - [Fase 2 · Corrección hasta nivel AA](#fase-2--corrección-hasta-nivel-aa)
    - [Las 3 correcciones más importantes](#las-3-correcciones-más-importantes)
      - [Corrección 1 · H05, foco visible](#corrección-1--h05-foco-visible)
        - [Antes de H05](#antes-de-h05)
        - [Después de H05](#después-de-h05)
      - [Corrección 2 · H09, orden de los pasos](#corrección-2--h09-orden-de-los-pasos)
        - [Antes de H09](#antes-de-h09)
        - [Después de H09](#después-de-h09)
      - [Corrección 3 · H01, botón de búsqueda](#corrección-3--h01-botón-de-búsqueda)
        - [Antes de H01](#antes-de-h01)
        - [Después de H01](#después-de-h01)
  - [Fase 3 · Verificación](#fase-3--verificación)
    - [3.1 Test externos sobre la web publicada](#31-test-externos-sobre-la-web-publicada)
    - [3.2 Matriz de compatibilidad](#32-matriz-de-compatibilidad)
  - [Fase 4 · Visibilidad en buscadores](#fase-4--visibilidad-en-buscadores)
    - [4.1 Problemas SEO encontrados y corregidos](#41-problemas-seo-encontrados-y-corregidos)
    - [4.2 Búsqueda local elegida](#42-búsqueda-local-elegida)
    - [4.3 Datos estructurados (JSON-LD, schema.org)](#43-datos-estructurados-json-ld-schemaorg)
    - [4.4 `robots.txt`, `sitemap.xml` y Open Graph](#44-robotstxt-sitemapxml-y-open-graph)
    - [4.5 Cambios que mejoran a la vez accesibilidad y SEO](#45-cambios-que-mejoran-a-la-vez-accesibilidad-y-seo)
  - [Fase 5 · Vídeo](#fase-5--vídeo)

---
<div style="page-break-after: always;"></div>

## Fase 1 · Auditoría inicial

Auditoría hecha el **11/12/2026** sobre la web tal como se recibió (primer commit), publicada en GitHub Pages. Las pruebas manuales son del **29/12/2026**, antes de corregir nada.

### 1.1 Análisis automático

| Herramienta                                      | Versión         | Captura                                                                                                                                                | Resultado                                                                                                                 | Qué detecta                                                                                                                                                                                                    |
| ------------------------------------------------ | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| WAVE (extensión de Firefox)                      | 3.3.4.0         | `capturas/wave-antes.png`, `capturas/wave-antes-detalle.png`, `capturas/wave-contraste1.png` a `capturas/wave-contraste4.png`                          | 2 errores, 4 errores de contraste, 12 alertas. AIM Score 7,4 / 10                                                         | 1 imagen sin texto alternativo, 1 botón vacío, 4 contrastes muy bajos (3,84:1). Alertas: 3 `alt` redundante, 1 sin `h1`, 1 posible encabezado, 1 posible lista, 6 enlaces redundantes                          |
| axe DevTools (axe-core 4.13.0, versión gratuita) | axe-core 4.13.0 | `capturas/axe-antes-general1.png`, `capturas/axe-antes-general2.png`, `capturas/axe-antes-general3.png`                                                | **6 incidencias**: 2 críticas y 4 graves (análisis automático, WCAG 2.1 AA, mejores prácticas apagadas, 11/12/2026 20:43) | Botón sin texto discernible (crítica), 4 contrastes insuficientes de 3,84:1 (grave), 1 imagen sin texto alternativo (crítica). La versión gratuita no ofrece pruebas guiadas ni reglas avanzadas (son de pago) |
| Lighthouse 13.5.0 (axe-core 4.13.0)              | 13.5.0          | `capturas/lighthouse-antes-resumido.pdf`, `capturas/lighthouse-antes-completo.pdf`, `capturas/lighthouse-antes.json`, `capturas/lighthouse-antes.html` | **Accesibilidad 84**, **SEO 82** (escritorio, modo navegación, 11/12/2026 20:32)                                          | Botón sin nombre accesible, imagen sin `alt`, contraste insuficiente (4 párrafos), áreas táctiles pequeñas (3 iconos de redes). SEO: 7 enlaces no rastreables (`javascript:void(0)`)                           |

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

**Barreras que no detectó ninguna de las tres herramientas:** el foco invisible (H05), el idioma mal declarado (H06), los campos sin `autocomplete` (H08), los pasos desordenados en el código (H09) y el borde poco visible de los campos (H10). La falta de `h1` (H07) tampoco salió como error: WAVE solo dio una alerta.

### 1.2 Revisión manual (protocolo de 10 pruebas)

| #   | Prueba                                                                   | Qué hice                                                                                                                                                                                           | Resultado                                                                                                                                                                                                                                                                                                                                                                                                       | Hallazgos          |
| --- | ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| 1   | Teclado: Tab, Mayús+Tab, Enter, Espacio, Esc                             | Recorrí la página con Tab y Mayús + Tab, sin ratón                                                                                                                                                 | Tab pasa por el logo, el menú, la lupa, los enlaces y el formulario. Prueba automática en Chromium y Firefox: 34 paradas con Tab; el menú Servicios y la ventana del boletín se abren con Enter, se cierran con Esc y el foco vuelve a su botón. Correcto                                                                                                                                                       |                    |
| 2   | Foco: visible, en orden lógico, nunca tapado                             | Recorrí la página con Tab, primero tal cual y luego con un borde rojo añadido desde la consola. A 320×256 miré si la cabecera lo tapaba                                                            | No se ve dónde está el foco. La cabecera no lo tapa del todo                                                                                                                                                                                                                                                                                                                                                    | H05                |
| 3   | Lector de pantalla (NVDA): encabezados, enlaces, campos                  | Hice una primera prueba con el Narrador de Windows en Firefox. Después, la IA pasó Orca en Chromium por una copia idéntica de la web original, saltando por encabezados, botones, enlaces y campos | Con Orca. Encabezados: lee el nivel de cada uno, pero el primero es «Servicios», de nivel 2; el título de la portada no sale. Botones: en la lupa solo dice «botón». Enlaces: los de las tarjetas suenan igual, «Leer más», pero van justo después del título de su tarjeta. Campos: nombre, correo, teléfono y fecha dicen su etiqueta y si son obligatorios. Pasos de la reserva: los lee en el orden 3, 1, 2 | H01, H07, H09      |
| 4   | Zoom 200 %, 400 % y 320 px de ancho                                      | Zoom al 200 % y al 400 %, y tamaños de 1280×720, 320×256, 390×844, 768×1024 y 1024×768                                                                                                             | Sin barra horizontal en la página ni pérdida de contenido. La tabla de precios tiene su propia barra en móvil, y es correcto                                                                                                                                                                                                                                                                                    |                    |
| 5   | Espaciado de texto (bookmarklet Text Spacing)                            | Prueba automática: en lugar del bookmarklet, un script aplicó los valores de WCAG 1.4.12 a 1280 y 360 px de ancho                                                                                  | No se corta ni se solapa ningún texto. Correcto                                                                                                                                                                                                                                                                                                                                                                 |                    |
| 6   | Contraste: textos, estados hover y foco, bordes e iconos                 | Pasé el ratón por el menú y los botones, y medí con el inspector de Firefox                                                                                                                        | El texto de las tarjetas da 3,84:1, por debajo de 4,5:1. El borde de los campos da 1,38:1, por debajo de 3:1                                                                                                                                                                                                                                                                                                    | H03, H10           |
| 7   | Formularios: enviar vacío, etiquetas, mensajes de error                  | Envié el formulario vacío y luego relleno                                                                                                                                                          | Cada campo obligatorio vacío muestra su error por escrito, no solo con color. Todos tienen etiqueta, pero faltan `autocomplete`                                                                                                                                                                                                                                                                                 | H08                |
| 8   | Movimiento y tiempo: 2 minutos sin tocar nada                            | Esperé 2 minutos con un cronómetro                                                                                                                                                                 | Solo cambian las opiniones, y hay un botón que las pausa. Correcto                                                                                                                                                                                                                                                                                                                                              |                    |
| 9   | Imágenes: el `alt` dice lo que se ve                                     | Comparación, hecha con la IA, de cada imagen con su `alt`                                                                                                                                          | Falta el `alt` en la imagen de Clase suelta. El logo y las otras tres imágenes de la tabla lo tienen bien. El separador es decorativo y su `alt` vacío es correcto                                                                                                                                                                                                                                              | H02                |
| 10  | Código: `lang`, `title`, meta, encabezados, ARIA, árbol de accesibilidad | Miré el código fuente y busqué los encabezados, `lang`, `autocomplete` y el orden de los pasos                                                                                                     | `lang="en"` con la página en español, sin `h1`, formulario sin `autocomplete` y pasos en otro orden. `title` y descripción, correctos                                                                                                                                                                                                                                                                           | H06, H07, H08, H09 |

Las pruebas hechas a mano están grabadas en el [vídeo de las pruebas](https://youtu.be/fAqsMRJavp8), de 26 minutos. Las pruebas automáticas y la 9 se hicieron después y no salen en él.

### 1.3 Registro de hallazgos

Prioridad: **1** = nivel A (bloquea el acceso), **2** = nivel AA, **3** = mejora recomendable.

H01 a H04 están confirmados por herramienta. H05 a H10 los confirmé en la revisión manual: ninguna de las tres herramientas los marcó como error (WAVE solo dio una alerta por la falta de `h1`).

| ID  | Ubicación                                                                          | Descripción                                                                                      | Criterio WCAG                                | Nivel | Principio    | Detectado por                                                            | Evidencia                                                                                                                                    | Quién se ve afectado                                                      | Prioridad |
| --- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | -------------------------------------------- | ----- | ------------ | ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | --------- |
| H01 | `index.html` l. 23, `button.btn-icono` (lupa de la cabecera)                       | El botón no tiene nombre accesible: el icono SVG es `aria-hidden` y no hay texto ni `aria-label` | 4.1.2 Nombre, función, valor                 | A     | Robusto      | WAVE (botón vacío), Lighthouse, axe DevTools                             | `capturas/wave-antes-detalle.png`, `capturas/lighthouse-antes-resumido.pdf`, `capturas/axe-antes-general1.png`                               | Usuarios de lector de pantalla y de control por voz                       | 1         |
| H02 | `index.html` l. 50, tabla de precios, `img/IMG_1037.png` (fila "Clase suelta")     | La imagen no tiene atributo `alt`                                                                | 1.1.1 Contenido no textual                   | A     | Perceptible  | WAVE (alt ausente), Lighthouse, axe DevTools                             | `capturas/wave-antes-detalle.png`, `capturas/lighthouse-antes-resumido.pdf`, `capturas/axe-antes-general3.png`                               | Usuarios de lector de pantalla                                            | 1         |
| H03 | `css/estilos.css` l. 86, `.tarjeta p` en `section#servicios` (4 tarjetas)          | Texto `#787978` sobre fondo `#eff1ed`: contraste **3,84:1**, el mínimo es 4,5:1                  | 1.4.3 Contraste (mínimo)                     | AA    | Perceptible  | WAVE (4 errores de contraste), Lighthouse, axe DevTools                  | `capturas/wave-contraste1.png` a `capturas/wave-contraste4.png`, `capturas/lighthouse-antes-resumido.pdf`, `capturas/axe-antes-general2.png` | Personas con baja visión o daltonismo, lectura con sol o pantalla pequeña | 2         |
| H04 | `css/estilos.css` l. 71, `footer.pie .redes a.red` (Instagram, Facebook, WhatsApp) | Las áreas táctiles miden 16×16 px, con 2 px de separación. El mínimo es 24×24 px                 | 2.5.8 Tamaño del objetivo (mínimo)           | AA    | Operable     | Lighthouse (axe-core)                                                    | `capturas/lighthouse-antes-resumido.pdf`                                                                                                     | Personas con temblor o movilidad reducida, usuarios de móvil              | 2         |
| H05 | `css/estilos.css` l. 85, toda la web                                               | Al moverse con Tab no se ve dónde está el foco: `outline:none!important` lo quita                | 2.4.7 Foco visible                           | AA    | Operable     | Manual, teclado                                                          | [vídeo de las pruebas](https://youtu.be/fAqsMRJavp8), min. 1:24. `capturas/h05-foco.png`                                                     | Personas que navegan con teclado                                          | 2         |
| H06 | `index.html` l. 2                                                                  | La página está en español, pero declara `lang="en"`                                              | 3.1.1 Idioma de la página                    | A     | Comprensible | Manual, código                                                           | [vídeo de las pruebas](https://youtu.be/fAqsMRJavp8), min. 13:26. `capturas/h06-lang.png`                                                    | Usuarios de lector de pantalla: puede leer con pronunciación inglesa      | 1         |
| H07 | `index.html` l. 27, título de la portada                                           | El título principal es un `div`. No hay ningún `h1`                                              | 1.3.1 Información y relaciones               | A     | Perceptible  | Manual, código. WAVE dio una alerta                                      | [vídeo de las pruebas](https://youtu.be/fAqsMRJavp8), min. 13:35. `capturas/h07-h1.png`                                                      | Usuarios de lector que saltan por encabezados                             | 1         |
| H08 | `index.html` l. 60, formulario de reserva                                          | Nombre, correo y teléfono no tienen `autocomplete`                                               | 1.3.5 Identificar el propósito de la entrada | AA    | Perceptible  | Manual, código                                                           | [vídeo de las pruebas](https://youtu.be/fAqsMRJavp8), min. 13:52. `capturas/h08-autocomplete.png`                                            | Personas con dificultades cognitivas o motoras                            | 2         |
| H09 | `index.html` l. 58, pasos de «Reserva tu clase»                                    | En el código van 3, 1, 2 y se recolocan con `order`. El lector los lee desordenados              | 1.3.2 Secuencia significativa                | A     | Perceptible  | Manual, código                                                           | `capturas/h09-pasos.png`                                                                                                                     | Usuarios de lector de pantalla                                            | 1         |
| H10 | `css/estilos.css` l. 88, campos del formulario                                     | Borde `#dbdbdb` sobre blanco: contraste **1,38:1**, el mínimo es 3:1                             | 1.4.11 Contraste no textual                  | AA    | Perceptible  | Manual, inspector de Firefox. Contraste calculado con la fórmula de WCAG | `capturas/h10-bordes.png`                                                                                                                    | Personas con baja visión                                                  | 2         |

### 1.4 Reflexión (10 líneas máx.)

Las herramientas automáticas detectaron 4 de las 10 barreras, el 40 %. Las otras 6 salieron en mi revisión manual en Firefox + Chrome.

Lo que detectan bien es lo que se puede revisar en código: un botón sin nombre, una imagen sin `alt`, un contraste bajo o un botón muy pequeño. Lo que se les escapa es lo que hay que entender o usar. Un programa ve que la página tiene `lang`, pero no se fijó en que el texto está en español, eso requiere revisión humana manual. Tampoco nota que al pulsar Tab no se ve dónde estás, ni que los pasos se leen como 3, 1, 2, ni que el título principal es un `div` y no un `h1`. Esas barreras bloquean el acceso a la web, y no detectarlas es un fallo grave.

Las herramientas tampoco coinciden entre ellas: los iconos pequeños solo los marcó Lighthouse. Por eso un 100 en Lighthouse no significa que la web sea accesible, considero importante probar la web con teclado y con lector de pantalla.

---
<div style="page-break-after: always;"></div>

## Fase 2 · Corrección hasta nivel AA

Un commit por barrera, con mensajes del tipo `fix(H01): nombre accesible en el botón de búsqueda (4.1.2)`.

Todas las correcciones están en la rama `fase-2-correccion`, con un commit por barrera, y después se unieron a `main`. La carpeta `original/` no se ha tocado.

| ID  | Criterio | Corrección                                                     | Commit    | Mensaje                                                            | Estado    |
| --- | -------- | -------------------------------------------------------------- | --------- | ------------------------------------------------------------------ | --------- |
| H01 | 4.1.2    | `aria-label="Buscar"` en el botón                              | `e87cf6f` | `fix(H01): nombre accesible en el botón de búsqueda (4.1.2)`       | Corregido |
| H02 | 1.1.1    | `alt="Clase suelta"`, como las otras tres imágenes de la tabla | `5bcada4` | `fix(H02): texto alternativo en la imagen de Clase suelta (1.1.1)` | Corregido |
| H03 | 1.4.3    | Color `#5c5d5c`                                                | `50e40f7` | `fix(H03): contraste del texto de las tarjetas (1.4.3)`            | Corregido |
| H04 | 2.5.8    | Iconos de 32×32 px con 8 px de separación                      | `6df88f7` | `fix(H04): área táctil de los iconos de redes a 32 px (2.5.8)`     | Corregido |
| H05 | 2.4.7    | Eliminada la regla que quitaba el foco                         | `01ac22a` | `fix(H05): foco visible al navegar con teclado (2.4.7)`            | Corregido |
| H06 | 3.1.1    | `lang="es"` en la etiqueta `html`                              | `ff052da` | `fix(H06): idioma de la página en español (3.1.1)`                 | Corregido |
| H07 | 1.3.1    | El `div` pasa a ser un `h1`                                    | `5387080` | `fix(H07): título principal como h1 (1.3.1)`                       | Corregido |
| H08 | 1.3.5    | `autocomplete` con `name`, `email` y `tel`                     | `d335d46` | `fix(H08): autocomplete en nombre, correo y teléfono (1.3.5)`      | Corregido |
| H09 | 1.3.2    | Pasos 1, 2, 3 en el HTML, sin `order`                          | `6d79a81` | `fix(H09): pasos en el orden de lectura correcto (1.3.2)`          | Corregido |
| H10 | 1.4.11   | Borde `#6b6b6b`: 5,33:1                                        | `a0bb179` | `fix(H10): contraste del borde de los campos (1.4.11)`             | Corregido |

### Las 3 correcciones más importantes

#### Corrección 1 · H05, foco visible

##### Antes de H05

```css
:focus-visible {
  outline: 3px solid #ffbf47;
  outline-offset: 2px;
  box-shadow: 0 0 0 6px #1a1a1a;
}
*:focus,
*:focus-visible {
  outline: none !important;
  box-shadow: none !important;
}
```

##### Después de H05

```css
:focus-visible {
  outline: 3px solid #ffbf47;
  outline-offset: 2px;
  box-shadow: 0 0 0 6px #1a1a1a;
}
```

**Por qué esta solución:** la web ya tenía un estilo de foco bien hecho, con dos colores que se ven sobre fondo claro y oscuro. La segunda regla lo anulaba en toda la página. Basta con borrarla sin inventar estilos nuevos.

#### Corrección 2 · H09, orden de los pasos

##### Antes de H09

```html
<p class="paso" style="order:3">
  <strong>3.</strong> Te confirmamos por teléfono en 24 h
</p>
<p class="paso" style="order:1">
  <strong>1.</strong> Elige el servicio que necesitas
</p>
<p class="paso" style="order:2">
  <strong>2.</strong> Rellena el formulario de contacto
</p>
```

##### Después de H09

```html
<p class="paso"><strong>1.</strong> Elige el servicio que necesitas</p>
<p class="paso"><strong>2.</strong> Rellena el formulario de contacto</p>
<p class="paso"><strong>3.</strong> Te confirmamos por teléfono en 24 h</p>
```

**Por qué esta solución:** `order` solo cambia lo que se ve. El lector de pantalla sigue el orden del HTML y leía primero el paso 3. Con el orden correcto en el HTML, el CSS sobra y siempre se recibe la secuencia correcta.

#### Corrección 3 · H01, botón de búsqueda

##### Antes de H01

```html
<button
  type="button"
  class="btn-icono"
  onclick="alert('Buscador en construcción')"
></button>
```

##### Después de H01

```html
<button
  type="button"
  class="btn-icono"
  aria-label="Buscar"
  onclick="alert('Buscador en construcción')"
></button>
```

**Por qué esta solución:** ya era un `<button>` nativo, así que funciona con teclado. Solo le faltaba el nombre, porque el icono está oculto para los lectores. `aria-label` se lo da sin cambiar el diseño.

---
<div style="page-break-after: always;"></div>

## Fase 3 · Verificación

### 3.1 Test externos sobre la web publicada

Pasados el 29/12/2026 sobre <https://joseangelalejomachado.github.io/ud5-071f/>.

| Herramienta                                           | Captura                             | Antes                                          | Después                                                             | Alertas restantes y por qué no son un fallo |
| ----------------------------------------------------- | ----------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------- |
| WAVE                                                  | `capturas/wave-publicada.png`       | 2 errores, 4 de contraste, 12 alertas. AIM 7,4 | **0 errores, 0 de contraste**, 6 alertas. AIM 9,9                   | Ver la lista de abajo                       |
| axe DevTools (axe-core 4.14.1, WCAG 2.1 AA)           | `capturas/axe-publicada.png`        | 6 incidencias                                  | **0 incidencias**                                                   | Ninguna                                     |
| Lighthouse 13.6.0 (escritorio)                        | `capturas/lighthouse-publicada.png` | Accesibilidad 84, SEO 82                       | **Accesibilidad 100, SEO 100**                                      | Ninguna                                     |
| Validador HTML del W3C (motor Nu, `vnu-jar` 26.12.22) | `capturas/w3c-npx-powershell.png`   | 1 error, antes del commit `0e2a1b3`            | **0 errores**                                                       | Ninguna                                     |
| PageSpeed Insights (móvil)                            | `capturas/pagespeed.png`            | No se midió                                    | **100** en rendimiento, accesibilidad, prácticas recomendadas y SEO | Ninguna                                     |

**Alertas que quedan en WAVE (6):**

- **4 textos alternativos redundantes:** en la tabla de precios, el `alt` de cada imagen coincide con el nombre del producto de su fila. No falta información, solo se repite.
- **1 posible encabezado:** es el eslogan «Breathe in, slow down». Es una frase destacada, no el título de una sección.
- **1 posible lista:** son los pasos 1, 2 y 3. Están en párrafos, pero el número está escrito en el texto y se leen en orden.

**Sobre el validador del W3C:** la web oficial estaba apagada por una [intrusión en sus sistemas](https://status.w3.org/incidents/rldclvrkyfxb) (`capturas/w3c-error.png`). Por eso ejecuté el mismo motor en mi ordenador con `npx vnu-jar@26.12.22`. En la web ya corregida detectó un error de HTML que venía de la original, el `<output>` del presupuesto dentro de su `<label>`. Se corrigió en el commit `0e2a1b3` y ahora no da errores.

Hay también capturas intermedias hechas en local antes de publicar: `capturas/axe-despues.png`, `capturas/wave-despues.png` y `capturas/lighthouse-despues-1.png`.

**Protocolo repetido sobre la web corregida:**

- **A mano:** el foco se ve al navegar con Tab, también a 320×256, y los enlaces del menú llevan a su sección.
- **Pruebas automáticas** en Chromium, Edge y Firefox: el foco se ve en todas las paradas, el menú y la ventana se abren con Enter y se cierran con Esc, el formulario vacío muestra sus 4 errores por escrito, no hay barra horizontal al 200 % y el texto espaciado no se corta. En Chromium y Edge tampoco hay barra horizontal al 400 %.
- **Lector de pantalla:** _[pendiente: repetir con NVDA u Orca]_

### 3.2 Matriz de compatibilidad

| Navegador / tecnología         | Dispositivo  | Teclado  | Lector de pantalla         | Zoom 200 % | Observaciones                                                             |
| ------------------------------ | ------------ | -------- | -------------------------- | ---------- | ------------------------------------------------------------------------- |
| Chromium 159 (motor de Chrome) | Escritorio   | Correcto | _[pendiente: NVDA u Orca]_ | Correcto   | El campo de fecha tiene varias paradas de Tab: día, mes, año y calendario |
| Firefox 153 ESR                | Escritorio   | Correcto | _[pendiente: NVDA u Orca]_ | Correcto   | Mismo orden de Tab que en Chromium                                        |
| Edge 155                       | Escritorio   | Correcto | —                          | Correcto   | Se comporta igual que Chromium                                            |
| Emulación móvil en Chromium    | Móvil 360 px | —        | No probado                 | No aplica  | Sin barra horizontal. Todos los botones e iconos miden 24 px o más        |

El teclado, el zoom y el móvil de esta tabla se comprobaron con pruebas automáticas en Linux. El zoom al 200 % equivale a una ventana de 1280 px reducida a 640 px útiles.

---
<div style="page-break-after: always;"></div>

## Fase 4 · Visibilidad en buscadores

### 4.1 Problemas SEO encontrados y corregidos

Lighthouse SEO antes: **82** (`capturas/lighthouse-antes-resumido.pdf`).

| ID  | Problema                                                                              | Corrección                                              | Commit                |
| --- | ------------------------------------------------------------------------------------- | ------------------------------------------------------- | --------------------- |
| S01 | 7 enlaces del menú con `javascript:void(0)`: Lighthouse los marca como no rastreables | Enlaces normales a cada sección, como `href="#precios"` | `faf1a79`             |
| S02 | Imagen sin `alt` (mismo caso que H02)                                                 | `alt="Clase suelta"`                                    | `5bcada4`             |
| S03 | Faltaban `robots.txt`, `sitemap.xml`, Open Graph y JSON-LD                            | Creados y añadidos                                      | `fe919d6` y `79046ed` |

Lighthouse SEO después: **100** (`capturas/lighthouse-publicada.png`).

### 4.2 Búsqueda local elegida

- **Búsqueda:** «yoga y pilates en San Bernardo, Sevilla»
- **`title`:** Respira Estudio | Centro de yoga y pilates en San Bernardo, Sevilla
- **`meta description`:** Centro de yoga y pilates en San Bernardo (Sevilla). Grupos reducidos para todos los niveles. Reserva tu clase.
- **`h1`:** Respira Estudio: centro de yoga y pilates en San Bernardo
- **Justificación:** es lo que buscaría una persona del barrio: la actividad y la zona. El `title` y la descripción originales ya incluían las dos cosas, así que se han mantenido. El cambio está en el título de la portada, que ahora es un `h1` de verdad (H07).

### 4.3 Datos estructurados (JSON-LD, schema.org)

- **Tipo:** `SportsActivityLocation`, un subtipo de `LocalBusiness` que encaja con un centro de yoga y pilates
- **Datos:** nombre, dirección, teléfono y horario, los mismos que aparecen en el pie de la web
- **Validación:** validator.schema.org, 0 errores y 0 advertencias (`capturas/schema.png`)

### 4.4 `robots.txt`, `sitemap.xml` y Open Graph

- **`robots.txt`:** permite rastrear toda la web e indica dónde está el sitemap. En GitHub Pages como proyecto no tiene efecto real, porque los buscadores solo lo leen en la raíz del dominio.
- **`sitemap.xml`:** contiene la única página de la web corregida.
- **Open Graph:** título, descripción, URL, imagen e idioma para cuando alguien comparte el enlace. La imagen es el logo, de 96×96 px, y algunas redes podrían no mostrarla por ser pequeña.

### 4.5 Cambios que mejoran a la vez accesibilidad y SEO

| #   | Cambio                                      | Efecto en accesibilidad                                                       | Efecto en SEO                                                                            |
| --- | ------------------------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 1   | Título de la portada como `h1` (H07)        | El lector de pantalla encuentra el título principal al saltar por encabezados | El buscador identifica el tema principal de la página                                    |
| 2   | `alt` en la imagen de Clase suelta (H02)    | Quien no ve la imagen sabe qué muestra                                        | El buscador puede entender la imagen e indexarla                                         |
| 3   | Enlaces reales en el menú (S01)             | Se comportan como enlaces normales y funcionan sin JavaScript                 | Los buscadores pueden seguirlos                                                          |
| 4   | Pasos en el orden correcto en el HTML (H09) | El lector los lee como 1, 2, 3                                                | El buscador lee el contenido en un orden con sentido                                     |
| 5   | `lang="es"` (H06)                           | El lector usa la pronunciación española                                       | Ayuda a algunos buscadores, como Bing, a reconocer el idioma. Google lo deduce del texto |

---

## Fase 5 · Vídeo

Enlace en `video.txt` (Drive, compartido con el profesorado).

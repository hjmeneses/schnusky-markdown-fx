# Schnusky MDFX Editor for OBS (versión HTML)

Editor visual para diseñar overlays de **Markdown animado** en OBS Studio: capas de texto que se
arrastran sobre un lienzo transparente, con títulos que ondulan, cambian de color o brillan. El
resultado se dibuja en una fuente **Markdown** del plugin de Exeldro.

*[English below](#english)*

![El editor sin conexión con las tres plantillas: título animado con ola, arcoíris y brillo, tercio inferior y tabla de estado](images/editor.png)

Es la primera versión del proyecto MDFX: la versión HTML, que usa el plugin
[obs-markdown](https://github.com/exeldro/obs-markdown) de Exeldro para mostrar el resultado. La
versión nativa, sin navegador, es [Markdown FX](https://github.com/hjmeneses/markdown-fx).

## Requisitos

- OBS Studio 30 o más nuevo, con el servidor WebSocket activo (**Herramientas → Configuración del servidor WebSocket**).
- El plugin [Markdown Source](https://obsproject.com/forum/resources/markdown-source.1764/) de Exeldro.

## Instalación

1. Clona o descarga este repo.
2. En OBS: **Docks → Docks de navegador personalizados**. Nombre `MDFX` y URL
   `file:///C:/ruta/a/schnusky-markdown-fx/index.html`.
3. En el dock presiona **⚙**, escribe la contraseña del WebSocket si tiene, y **Conectar**.
   Con *Recordar en este equipo* queda guardada en el almacenamiento local del dock.

El dock es angosto por defecto; despégalo y agrándalo para trabajar cómodo. En un dock estrecho
los paneles se apilan debajo del lienzo.

También funciona en cualquier navegador abriendo `index.html`. Sin conexión trabaja como
borrador local.

## Uso

1. Elige una fuente Markdown en la lista, o **+ Fuente** para crear una en la escena actual con
   el tamaño del lienzo de OBS.
2. Agrega capas (**Título**, **Texto**, **Tabla**) o una **plantilla**: título animado, tercio
   inferior, tabla de estado.
3. Arrastra y redimensiona en el lienzo. Se ajusta a orillas y centros; **Alt** desactiva el
   ajuste. Doble clic en una capa abre su Markdown.
4. En el panel derecho: posición, tamaño, fuente, color, alineación y los **efectos de cada título**.
5. **Aplicar** (o **Ctrl+Enter**) manda el diseño a la fuente. Con **En vivo**, cada cambio se
   aplica solo.

**Descartar** regresa a lo que tiene OBS. Si la fuente cambia fuera del editor mientras tienes
cambios sin aplicar, el editor te pregunta qué conservar; nunca sobrescribe sin avisar. Los
cambios sin aplicar se guardan como borrador y se ofrecen al volver a abrir el dock.

| Atajo | Acción |
|---|---|
| Ctrl+Z / Ctrl+Y | Deshacer / rehacer (un arrastre o un slider cuenta como un solo paso) |
| Ctrl+D | Duplicar |
| Supr | Borrar |
| Flechas (Shift = 10 px) | Mover la selección |
| Ctrl/Shift + clic | Selección múltiple |
| Esc | Quitar la selección |

## Efectos

Los efectos van en los títulos de Markdown, con una anotación al final:

```markdown
# Bienvenidos al directo {fx=wavy+rainbow+glow amplitude=12 speed=0.5 glow=0.3}
```

El inspector escribe esa anotación por ti y no toca el resto del Markdown.

| Efecto | Qué hace | Parámetros |
|---|---|---|
| `wavy` (Ola) | Cada letra sube y baja en una onda seno | `amplitude` 0–64 px (8), `frequency` 0–4 ondas por ancho (2), `speed` 0–10 ciclos/s (0.33), `phase` 0–1 (0) |
| `rainbow` (Arcoíris) | Degradado continuo que recorre el título, también dentro de cada letra | `speed` |
| `aurora` | Igual con verdes, azules y rosas | `speed` |
| `pulse` (Pulso) | Late suavemente | `speed` |
| `glow` (Brillo) | Resplandor que sigue a las letras aunque se muevan | `glow` 0–1 (0.25) |

Orden de la cadena: ola → color → pulso → brillo. Un efecto desconocido, fuera de orden o con un
valor fuera de rango se ignora o usa su valor por defecto, y el editor lo avisa.
`speed=0` congela la animación.

## Cómo funciona

- El editor convierte el Markdown a HTML con su propio parser (`md.js`) y le manda a la fuente
  el HTML ya armado; el plugin de Exeldro lo deja pasar tal cual. Así la vista previa y OBS usan
  el mismo HTML, el mismo CSS y el mismo Chromium, y se ven igual.
- El plugin solo deja inyectar CSS, no JavaScript. Por eso el editor mide la posición de cada
  letra en su vista previa y la deja escrita en el HTML como variables CSS; en OBS solo corren
  animaciones CSS. La ola usa 24 tramos de seno: el error es menor a 0.1 px con 8 px de amplitud.
- El diseño completo (capas, posiciones, estilos, Markdown) se guarda como JSON dentro de la
  configuración de la propia fuente (`mdfx_composition`), así que viaja con la colección de
  escenas. Una fuente Markdown que nunca se editó con MDFX se abre como una sola capa con su texto.
- Los enlaces se muestran como texto y el HTML escrito en el Markdown se muestra literal: nunca
  se ejecuta.

| Archivo | Qué hace |
|---|---|
| `index.html` | Interfaz y estilos del editor |
| `editor.js` | Lienzo, capas, inspector, historial y conexión con OBS |
| `compose.js` | Modelo de la composición, validación, dibujo y salida para OBS |
| `md.js` | Markdown → HTML, anotaciones `{fx=...}` |
| `fx.js` | Registro de efectos, validación y animaciones CSS |
| `obsws.js` | Cliente mínimo de obs-websocket 5 |

## Límites conocidos

- Cada fuente Markdown es un navegador (CEF) dentro de OBS: usa más memoria que una fuente de
  texto. La versión nativa, [Markdown FX](https://github.com/hjmeneses/markdown-fx), no tiene esa dependencia.
- La vista previa reinicia las animaciones al editar; en OBS arrancan cuando se aplica.
- La ola separa cada letra, así que las ligaduras de la fuente (fi, fl) se dibujan separadas.
- Fuentes: el campo sugiere las de Windows más comunes y unas 50 de Google Fonts (marcadas así en la lista);
  puedes escribir el nombre de cualquier fuente instalada. Las de Google Fonts se descargan solas, solo las
  que usa alguna capa, así que OBS necesita internet para mostrarlas; sin red usa la fuente de respaldo.

## Licencia

MIT

---

## English

A visual editor to design **animated Markdown** overlays in OBS Studio: text layers you drag over a transparent canvas, with headings that wave, change colour or glow. The result is drawn in a **Markdown** source from Exeldro's plugin.

It is the first version of the MDFX project: the HTML version, which uses Exeldro's [obs-markdown](https://github.com/exeldro/obs-markdown) plugin to show the result. The native version, with no browser, is [Markdown FX](https://github.com/hjmeneses/markdown-fx).

![The editor offline with the three templates: an animated title with wave, rainbow and glow, a lower third and a status table](images/editor.png)

### Requirements

- OBS Studio 30 or newer, with the WebSocket server on (**Tools → WebSocket Server Settings**).
- Exeldro's [Markdown Source](https://obsproject.com/forum/resources/markdown-source.1764/) plugin.

### Installation

1. Clone or download this repo.
2. In OBS: **Docks → Custom Browser Docks**. Name `MDFX` and URL `file:///C:/path/to/schnusky-markdown-fx/index.html`.
3. In the dock press **⚙**, type the WebSocket password if it has one, and **Connect** (*Conectar*). With *Remember on this computer* (*Recordar en este equipo*) it is saved in the dock's local storage.

The dock is narrow by default; undock it and make it bigger to work comfortably. In a narrow dock the panels stack below the canvas.

It also works in any browser by opening `index.html`. Without a connection it works as a local draft.

### Usage

1. Pick a Markdown source from the list, or **+ Source** (*+ Fuente*) to create one in the current scene at the size of the OBS canvas.
2. Add layers (**Title**, **Text**, **Table**: *Título*, *Texto*, *Tabla*) or a **template**: animated title, lower third, status table.
3. Drag and resize on the canvas. It snaps to edges and centres; **Alt** turns snapping off. Double-click a layer to open its Markdown.
4. In the right panel: position, size, font, colour, alignment and the **effects of each heading**.
5. **Apply** (*Aplicar*, or **Ctrl+Enter**) sends the design to the source. With **Live** (*En vivo*), every change is applied by itself.

**Discard** (*Descartar*) goes back to what OBS has. If the source changes outside the editor while you have unapplied changes, the editor asks you what to keep; it never overwrites without warning. Unapplied changes are saved as a draft and offered when you open the dock again.

| Shortcut | Action |
|---|---|
| Ctrl+Z / Ctrl+Y | Undo / redo (a drag or a slider counts as a single step) |
| Ctrl+D | Duplicate |
| Del | Delete |
| Arrows (Shift = 10 px) | Move the selection |
| Ctrl/Shift + click | Multiple selection |
| Esc | Clear the selection |

The editor's interface is in Spanish; the labels in parentheses are the ones you will see.

### Effects

Effects go on Markdown headings, with an annotation at the end:

```markdown
# Welcome to the stream {fx=wavy+rainbow+glow amplitude=12 speed=0.5 glow=0.3}
```

The inspector writes that annotation for you and does not touch the rest of the Markdown.

| Effect | What it does | Parameters |
|---|---|---|
| `wavy` (Ola) | Each letter rises and falls on a sine wave | `amplitude` 0–64 px (8), `frequency` 0–4 waves per width (2), `speed` 0–10 cycles/s (0.33), `phase` 0–1 (0) |
| `rainbow` (Arcoíris) | Continuous gradient running through the heading, also inside each letter | `speed` |
| `aurora` | The same with greens, blues and pinks | `speed` |
| `pulse` (Pulso) | Gentle heartbeat | `speed` |
| `glow` (Brillo) | A glow that follows the letters even when they move | `glow` 0–1 (0.25) |

Chain order: wave → colour → pulse → glow. An unknown effect, one out of order or a value out of range is ignored or uses its default, and the editor warns about it. `speed=0` freezes the animation.

### How it works

- The editor converts the Markdown to HTML with its own parser (`md.js`) and sends the source the finished HTML; Exeldro's plugin passes it through as is. That way the preview and OBS use the same HTML, the same CSS and the same Chromium, and look the same.
- The plugin only lets you inject CSS, not JavaScript. That is why the editor measures the position of each letter in its preview and writes it into the HTML as CSS variables; in OBS only CSS animations run. The wave uses 24 sine segments: the error is under 0.1 px with 8 px of amplitude.
- The whole design (layers, positions, styles, Markdown) is saved as JSON inside the source's own settings (`mdfx_composition`), so it travels with the scene collection. A Markdown source never edited with MDFX opens as a single layer with its text.
- Links are shown as text and HTML written in the Markdown is shown literally: it is never run.

| File | What it does |
|---|---|
| `index.html` | Editor interface and styles |
| `editor.js` | Canvas, layers, inspector, history and connection to OBS |
| `compose.js` | Composition model, validation, drawing and output for OBS |
| `md.js` | Markdown → HTML, `{fx=...}` annotations |
| `fx.js` | Effect registry, validation and CSS animations |
| `obsws.js` | Minimal obs-websocket 5 client |

### Known limits

- Each Markdown source is a browser (CEF) inside OBS: it uses more memory than a text source. The native version, [Markdown FX](https://github.com/hjmeneses/markdown-fx), does not have that dependency.
- The preview restarts the animations when you edit; in OBS they start when you apply.
- The wave splits each letter, so the font's ligatures (fi, fl) are drawn separately.
- Fonts: the field suggests the most common Windows fonts and about 50 Google Fonts (marked as such in the list); you can type the name of any installed font. Google Fonts download by themselves, only those some layer uses, so OBS needs internet to show them; offline it uses the fallback font.

### License

MIT

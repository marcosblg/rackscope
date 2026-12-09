***Español** · English below*

# Novedades de RackScope

## v2.7 — 9 de diciembre de 2026

- Lista para InfraScope, la versión de escritorio: dentro de ella los datos se guardan en un archivo de tu equipo. En la web todo sigue igual.

## v2.6 — 27 de noviembre de 2026

- **Switches solo SFP** ([#14](https://github.com/marcosblg/rackscope/issues/14)): un equipo puede tener 0 bocas normales y hasta 96 SFP; antes había un máximo de 16 SFP y al menos una boca normal. Pon *0* en *Número de bocas* y las SFP que tenga. Compatibilidad: una versión anterior abre ese equipo con 16 SFP y el resto como bocas normales.

## v2.5 — 27 de noviembre de 2026

- **Cable trasero**: además del latiguillo de delante, una boca de patch panel puede tener su cable fijo de detrás, hacia otro patch panel (del mismo rack, de otro o de otra sala). Se crea con *Por detrás…* en la ficha de la boca, o marcando *Cable trasero* al editar un cable ya hecho. Se dibuja en discontinua y la boca lleva una marca en la esquina. La roseta sigue siendo la etiqueta de la boca.
- **Recorrido de extremo a extremo**: botón *Recorrido* en la ficha de cualquier boca. Muestra la lista de tramos desde la roseta hasta el puerto de la electrónica, con cada patch panel por el que pasa, la cara (delante / detrás), el tipo de cable, la etiqueta y la nota. Se puede copiar como texto o exportar a CSV, y pulsando un tramo vas a esa boca. Avisa si encuentra un bucle o varios cables en la misma cara.
- El CSV y la tabla del PDF llevan una columna *Cara*.
- Compatibilidad: los archivos anteriores abren igual (todos sus cables son de delante). Si abres un archivo con cables traseros en una versión anterior, los cables traseros de una sala se ven como cables normales, y los traseros entre salas pierden la marca al guardar.

## v2.4 — 16 de octubre de 2026

- **Inglés**: la aplicación sale en inglés si el navegador está en inglés, y con el botón EN / ES se cambia cuando quieras. Los datos que escribes no se tocan; los de ejemplo, sí.

## v2.3 — 15 de octubre de 2026

- **Etiqueta propia para cada boca** ([#11](https://github.com/marcosblg/rackscope/issues/11)): pulsa una boca y escribe su nombre en *Etiqueta de esta boca*. Normalmente una boca de patch panel es el cable que va a una roseta, así que ahora puedes llamarla igual que la etiqueta de la roseta. La etiqueta sale en la ficha de la boca, en el aviso al pasar el ratón, en el buscador y en el CSV y el PDF. Las bocas con etiqueta llevan una marca dorada debajo.
- **Color de fondo por equipo** ([#12](https://github.com/marcosblg/rackscope/issues/12)): en la ficha del equipo ✎ eliges su color de fondo, o *Sin color* para que use el del tema. El color se respeta al exportar a PNG, SVG y PDF.
- **Decir en qué U empieza un equipo** ([#13](https://github.com/marcosblg/rackscope/issues/13)): al crear un equipo, el campo *Empieza en la U* viene con la primera U libre. Si eliges una más abajo, el espacio intermedio queda como hueco libre; si eliges una U que cae dentro de un hueco reservado, el hueco se parte y el equipo entra en su sitio. Si la U ya está ocupada, el equipo se coloca justo encima y se avisa.
- **Licencia**: pasa de MIT a AGPL-3.0. Las versiones anteriores siguen bajo MIT.

## v2.2 — 14 de octubre de 2026

- **Borrar sin descolocar** ([#10](https://github.com/marcosblg/rackscope/issues/10)): al borrar un equipo, su sitio queda como *hueco libre* de las mismas U y los de abajo no se mueven. Si prefieres que suban, eliges *Borrar y subir los de abajo*. Si es el último del rack, se borra sin preguntar.

## v2.1 — 14 de octubre de 2026

Arreglos y mejoras pedidos en las *issues* [#7](https://github.com/marcosblg/rackscope/issues/7) y [#8](https://github.com/marcosblg/rackscope/issues/8).

- **Deshacer y rehacer** con Ctrl+Z / Ctrl+Y, o con ↶ ↷ en la barra.
- **Colocar bocas**: *Juntar*, *Repartir*, *Alinear* y *Ordenar* ya no dejan bocas encima de otras. Si no caben en una fila pasan a la siguiente (y la caja crece en U si hace falta); *Ordenar por columnas* las deja de dos en dos, como en un switch.
- **Ancho de los racks**: arrastra el borde derecho de un rack para cambiarlo (doble clic vuelve al automático), o ponlo igual para todos desde ✎. Además, los racks ya no se ensanchan solos por el nombre de una caja de media anchura.
- **Qué cables salen al exportar**: en *Exportar* eliges si el PNG, el SVG y el PDF llevan todos los cables, ninguno, solo los que van entre racks, solo los que van a otras salas, solo fibra o solo cobre. Así no tienes que enseñar todo el conexionado. El listado de cables del PDF sigue el mismo filtro; el CSV y el JSON siguen llevándolo todo.
- **PDF legible**: el plano general se ajusta a la página y cada rack sale además en su propia página, en vertical.
- **Zoom** escribiendo el porcentaje, y *Ajustar a la ventana* ya no baja un punto cada vez que lo pulsas.
- Las ventanas con muchos botones ya no se salen por los lados.

## v2.0 — 9 de octubre de 2026

Todo lo que habéis pedido en las *issues* de GitHub. Gracias.

- **Cables entre salas** ([#5](https://github.com/marcosblg/rackscope/issues/5)): pulsa *Conectar esta boca…*, cambia de sala en el desplegable y elige el destino. La boca lleva la marca ↗, su ficha te lleva a la otra sala y los cables salen en el CSV y el PDF con la sala de cada extremo.
- **Trabajo en equipo** ([#1](https://github.com/marcosblg/rackscope/issues/1)): con un `.json` compartido en una carpeta de red, cada persona ve los cambios de las demás en unos segundos y, si dos guardan a la vez, se avisa en vez de pisar nada. Y hay un **modo servidor** opcional para Apache con PHP (`rackscope.php`): todo el equipo trabaja sobre el mismo plano desde su navegador. Ver [SERVIDOR.md](SERVIDOR.md).
- **Bocas SFP aparte** ([#6](https://github.com/marcosblg/rackscope/issues/6)) con su propia numeración (S1, S2…), a la derecha o a la izquierda, y numeración invertida: impares abajo y pares arriba. Si pasas un switch de "24 + 4" a 24 bocas + 4 SFP, los cables de las bocas 25-28 se quedan en S1-S4.
- **Tipos de equipo propios** ([#3](https://github.com/marcosblg/rackscope/issues/3)) con su nombre y su color: *＋ Nuevo tipo…* en la ficha del equipo, o *Sala ⋯ › Tipos de equipo*.
- **Copiar un rack** ([#2](https://github.com/marcosblg/rackscope/issues/2)) al crear uno nuevo, de esta sala o de otra, con sus cables internos si quieres.
- Los **huecos libres** reservados ya no cuentan como U ocupadas ([#4](https://github.com/marcosblg/rackscope/issues/4)): *"13 / 42 U · quedan 29 U libres (3 en huecos reservados)"*.
- El CSV lleva ahora la sala de origen y la de destino de cada cable.

Los datos de versiones anteriores se cargan tal cual, sin hacer nada.

## v1.2 — 2 de octubre de 2026

Actualización de seguridad. Se recomienda a todo el mundo.

- Los archivos JSON que importas o abres se revisan a fondo antes de usarlos: números, opciones, identificadores y cables a bocas que no existen. Un archivo manipulado ya no puede ejecutar nada en la página.
- La página tiene bloqueada cualquier conexión a Internet (política de seguridad del navegador): que tus datos no salen de tu equipo ya no es solo una promesa, lo garantiza el navegador.
- Al exportar a Excel (CSV), los textos que empiezan por `=`, `+`, `-` o `@` ya no se interpretan como fórmulas.

## v1.1 — 2 de octubre de 2026

- La ventana de la boca se arrastra por su cabecera y se queda donde la dejas. *(Sugerencia de la comunidad: gracias.)*
- Al pulsar **Conectar esta boca…** la ventana se reduce a la cabecera y un aviso, para que no tape la boca de destino.
- El número de versión aparece junto al nombre; al pulsarlo se ven las novedades. Quien ya usaba RackScope ve un aviso con lo nuevo la primera vez que abre la versión actualizada.

## v1.0 — 30 de septiembre de 2026

Primera versión pública.

- Salas, racks y equipos con su número real de bocas, de 1 a 96.
- Cables con tipo, etiqueta y nota; clic en una boca para saber a dónde va.
- Regla de U con el espacio libre y colocación de bocas a mano.
- Exportación a PNG, SVG, PDF, CSV y JSON, y guardado automático en un archivo vinculado.
- Demo guiada de 30 segundos.

---

# What's new in RackScope

## v2.7 — December 9, 2026

- Ready for InfraScope, the desktop version: inside it your data is saved to a file on your computer. On the web nothing changes.

## v2.6 — November 27, 2026

- **SFP-only switches** ([#14](https://github.com/marcosblg/rackscope/issues/14)): a device can have 0 regular ports and up to 96 SFP; before, 16 SFP at most and at least one regular port. Set *Número de bocas* to *0* and enter its SFP count. Compatibility: an older version opens such a device with 16 SFP and the rest as regular ports.

## v2.5 — November 27, 2026

- **Rear cable**: besides the front patch cord, a patch panel port can now have its fixed rear cable, to another patch panel (in the same rack, another rack or another room). Create it with *Rear…* in the port card, or tick *Rear cable* when editing an existing cable. It is drawn dashed and the port gets a corner mark. The wall outlet is still the port label.
- **End-to-end path**: *Path* button in any port card. It lists every hop from the wall outlet to the network gear port, with each patch panel on the way, the side (front / rear), cable type, label and note. Copy it as text or export it to CSV, and click a hop to go to that port. It warns about loops or several cables on the same side.
- The CSV and the PDF table have a new *Side* column.
- Compatibility: older files open as before (all their cables are front cables). If you open a file with rear cables in an older version, in-room rear cables show as normal cables and rear cables between rooms lose their mark when saved.

## v2.4 — October 16, 2026

- **English**: the app shows in English if your browser is in English, and the EN / ES button switches language whenever you like. Your own data is never touched; the sample data is translated.

## v2.3 — October 15, 2026

- **Custom label for every port** ([#11](https://github.com/marcosblg/rackscope/issues/11)): click a port and name it under *Etiqueta de esta boca*. A patch panel port is usually the cable running to a wall socket, so now you can give it the same label as the socket. It shows in the port card, in the hover hint, in the search box and in the CSV and PDF exports. Labelled ports carry a gold mark underneath.
- **Per-device background colour** ([#12](https://github.com/marcosblg/rackscope/issues/12)): pick it in the device card ✎, or *Sin color* to follow the theme. The colour is kept in the PNG, SVG and PDF exports.
- **Choose the starting U** ([#13](https://github.com/marcosblg/rackscope/issues/13)): when creating a device, *Empieza en la U* defaults to the first free U. Pick a lower one and the space in between becomes a free gap; pick a U inside a reserved gap and the gap is split so the device fits in place. If the U is taken, the device goes right above it and you are told.
- **License**: changes from MIT to AGPL-3.0. Earlier versions remain under MIT.

## v2.2 — October 14, 2026

- **Delete without shifting** ([#10](https://github.com/marcosblg/rackscope/issues/10)): when you delete a device its place becomes a free gap of the same U, so nothing below moves. If you want them to move up, pick *Borrar y subir los de abajo*. The last device in a rack is deleted without asking.

## v2.1 — October 14, 2026

Fixes and improvements requested in issues [#7](https://github.com/marcosblg/rackscope/issues/7) and [#8](https://github.com/marcosblg/rackscope/issues/8).

- **Undo and redo** with Ctrl+Z / Ctrl+Y, or with ↶ ↷ in the toolbar.
- **Port placement**: *Juntar*, *Repartir*, *Alinear* and *Ordenar* no longer stack ports on top of each other. When they do not fit in one row they wrap to the next one (and the box grows in U if needed); ordering *by columns* lays them out in pairs, like a switch.
- **Rack width**: drag a rack's right edge to change it (double click goes back to automatic), or make all racks the same width from ✎. Racks no longer widen on their own because of the name of a half-width box.
- **Which cables are exported**: in *Exportar* choose whether PNG, SVG and PDF show all cables, none, only between racks, only to other rooms, only fiber or only copper, so you do not have to reveal all your cabling. The PDF cable list follows the same filter; CSV and JSON still carry everything.
- **Readable PDF**: the overview fits the page and every rack also gets its own portrait page.
- **Zoom** by typing the percentage, and *fit to window* no longer drops one point every time you press it.
- Dialogs with many buttons no longer overflow sideways.

## v2.0 — October 9, 2026

Everything you asked for in the GitHub issues. Thank you.

- **Cables between rooms** (#5): hit *Conectar esta boca…*, switch rooms in the selector and pick the destination. The port shows a ↗ mark, its card takes you to the other room, and these cables appear in the CSV and PDF with each end's room.
- **Teamwork** (#1): with a `.json` shared in a network folder, everyone sees the others' changes within seconds, and if two people save at once the app warns instead of overwriting. Plus an optional **server mode** for Apache with PHP (`rackscope.php`) so the whole team works on the same plan from their browsers. See [SERVIDOR.md](SERVIDOR.md).
- **Separate SFP ports** (#6) with their own numbering (S1, S2…), right or left, and inverted numbering: odd ports at the bottom, even at the top. Turning a "24 + 4" switch into 24 ports + 4 SFP keeps the cables of ports 25-28 on S1-S4.
- **Custom device types** (#3) with their own name and color.
- **Copy a rack** (#2) when creating a new one, from this room or another, optionally with its internal cables.
- Reserved **blank panels** no longer count as used U (#4).
- The CSV now includes the source and destination room of each cable.

Data from previous versions loads as is.

## v1.2 — October 2, 2026

Security update. Recommended for everyone.

- JSON files you import or open are thoroughly validated before use: numbers, options, identifiers and cables pointing to ports that do not exist. A tampered file can no longer run anything on the page.
- The page blocks every connection to the Internet (browser security policy): your data staying on your machine is no longer just a promise, the browser enforces it.
- When exporting to Excel (CSV), text starting with `=`, `+`, `-` or `@` is no longer treated as a formula.

## v1.1 — October 2, 2026

- The port window can be dragged by its header and stays where you leave it. *(Community suggestion: thank you.)*
- When you hit **Conectar esta boca…** (connect this port) the window shrinks to its header and a hint, so it never covers the destination port.
- The version number is shown next to the name; click it to see what's new. Existing users get a one-time notice the first time they open the updated version.

## v1.0 — September 30, 2026

First public release.

- Rooms, racks and devices with their real port count, from 1 to 96.
- Cables with type, label and note; click a port to see where it goes.
- U ruler with free space, and ports placed by hand.
- Export to PNG, SVG, PDF, CSV and JSON, plus automatic saving to a linked file.
- 30-second guided demo.

# Listado de cumpleaños (v1.9): HECHO

Estado al 2026-11-30: **implementado en la v1.9 y probado en local; falta publicarlo.** Este archivo queda como registro de las decisiones.

## Decisiones del usuario
- **Panel:** aprobado tal como en `bocetos/cumple-panel.png`. El bloqueo de la foto aplica solo cuando la vista es **anual**.
  - Grupo «Cumpleaños» con la casilla «Agregar listado de cumpleaños» y un cuadro de texto, uno por línea.
  - Al activarlo, el grupo «Foto decorativa» queda gris y bloqueado, con aviso naranjo. Al desactivarlo se libera.
- **Anual:** opción A (`bocetos/cumple-A-arriba.png`).
  - Caja «Cumpleaños» en el espacio de la foto, por mes en 4 columnas.
  - Círculo rosado en los días de cumpleaños dentro de los meses.
  - Lista de feriados al pie, igual que hoy.
- **Mensual:** nombre dentro de la celda con ícono de torta (`bocetos/cumple-mensual.png`). **La foto sigue disponible**: el bloqueo es solo para el anual (respuesta del 30-11-2026).
- **Planilla nueva:** botón para **descargar una planilla modelo** que el usuario completa y vuelve a cargar.
  - Columnas: **Nombre, Apellido, Día, Mes**.
  - El usuario puede **arrastrar** el archivo completado al panel (o elegirlo) y la app carga los cumpleaños en el cuadro de texto.

- **Colores (30-11-2026):** el cuadro cambia según la paleta. Ver `bocetos/cumple-colores.png`. Valores en `COL_CUM` de `bocetos/cumpleanos-boceto.js`, en el orden texto y círculos / fondo / borde:
  - Azul y rojo → **celeste** (`#0277bd` / `#e1f5fe` / `#81d4fa`), pedido por el usuario.
  - Morado y rosado → **rosado** (`#ad1457` / `#fce4ec` / `#f48fb1`), pedido por el usuario.
  - Cobre y turquesa → **verde claro** (`#2e7d32` / `#e8f5e9` / `#a5d6a7`), pedido por el usuario.
  - Verde y naranja → **lavanda** (`#5e35b1` / `#ede7f6` / `#b39ddb`), aprobada por el usuario el 30-11-2026.
- **Planilla en Excel (.xlsx)**, decidido el 30-11-2026.

## Preguntas sin responder
Ninguna.

## Plan técnico de la planilla Excel
- Librería **SheetJS**, versión actual desde cdn.sheetjs.com (0.20.x), copiada a `lib/`. **No usar la 0.18.5 de npm**: tiene una vulnerabilidad conocida al leer archivos que no son de confianza.
- «Descargar planilla»: se genera en el navegador `cumpleanos.xlsx`, con los encabezados Nombre, Apellido, Día, Mes y una fila de ejemplo.
- Cargar: zona de arrastre más «Elegir archivo» en el grupo Cumpleaños. Se lee la primera hoja y se validan día (1–31) y mes (1–12, o el nombre del mes).
- Las filas se pasan al cuadro de texto («DD-MM Nombre Apellido»), avisando cuántas se cargaron y cuáles se omitieron.
- Todo ocurre en el navegador: el archivo no se sube a ningún lado.

## Notas técnicas
- El script del boceto `bocetos/cumpleanos-boceto.js` sirve de base para el CSS: `.cum-caja`, `.cum-grid` y `.mini .d.cum`.
- Los nombres del boceto son ficticios.
- La lista se queda solo en el navegador del usuario (localStorage), igual que los demás ajustes. Nunca se envía a ningún servidor.
- Al implementar hay que actualizar el README, el manual (nueva sección y captura), el handoff y la versión.
- `bocetos/` **no se publica.**

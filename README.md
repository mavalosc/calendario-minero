# Calendario imprimible

Última actualización: versión 1.9 del 2026-nov-30

Página (`index.html`) que se abre con doble clic en cualquier navegador, sin internet ni instalación. Necesita a su lado `logos.js`, la carpeta `lib/` y la carpeta `manual/`. Para publicarla en el sitio se suben esos elementos juntos.

## Qué permite
- Elegir el año.
- **Cumpleaños** (v1.9): casilla «Agregar listado de cumpleaños», planilla Excel descargable (Nombre, Apellido, Día, Mes) que se completa y se arrastra al panel, o lista escrita a mano («DD-MM Nombre»).
  - Anual: cuadro por mes en el lugar de la foto (4 columnas en vertical, 6 en horizontal) y un círculo en cada día de cumpleaños. **En el anual la foto se desactiva**.
  - Mensual: el nombre va en la celda con una torta, y la foto sigue disponible.
  - El color depende de la paleta (`COL_CUM`): celeste, rosado, verde claro y lavanda.
  - Un 29 de febrero se muestra el 28 en los años no bisiestos.
  - La planilla se lee y se crea en el navegador con `lib/xlsx.mini.min.js` (SheetJS 0.20.3, Apache 2.0; no usar la 0.18.5 de npm). La lista se guarda solo en el `localStorage` del usuario.
- **Manual de uso** con capturas en `manual/index.html`, enlazado bajo el subtítulo del panel. La foto de ejemplo (Mina La Escondida) es de Bachelot Pierre J-P, Wikimedia Commons, CC BY-SA 3.0: hay que mantener el crédito. El manual lleva los logos de ambos sindicatos arriba y al pie (`manual/img/logo-ccmc.png` y `logo-lmc.png`).
- **Otros turnos**: 7x7, 10x10, 14x14, 8x6 y 10x5, diurnos o de día y noche (en día y noche se alterna un ciclo de día y uno de noche: N días, M descanso, N noches, M descanso).
- Créditos al final del panel: logos de ambos sindicatos (CCMC y LMC), «Esta app es de www.supervisorescandelarialmc.cl» y «desarrollada por Manuel Ávalos C.». Los mismos datos van en los metadatos de la página (`<meta>`), del PDF descargado (título, autor, asunto, palabras clave, creador) y en la cabecera de `logos.js` y `lib/`.
- **Anual**: los 12 meses en una hoja, con la lista de feriados al pie.
- **Mensual**: un solo mes, el que elija el usuario, con celdas grandes para escribir y el mes anterior y el siguiente en miniatura.
- Papel **Carta** (8,5×11 in) o **Doble carta** (11×17 in), en vertical u horizontal.
- Foto decorativa. Se puede regular el alto (o el ancho en horizontal), acercarla y moverla en ambos ejes con controles o arrastrándola. Las fotos no se suben a ningún lado.
- Logo del sindicato en la esquina inferior derecha: CCMC (por defecto), LMC o sin logo. Junto al logo va siempre el sitio www.supervisorescandelarialmc.cl (desde la v1.9 no se puede quitar).
- Turnos: sin turno, 4x3 (solo diurno, fijo de lunes a jueves) o 4x4 (diurno o día y noche). En el 4x4 se indica el primer día de un turno de día; el calendario colorea todo el año: día (amarillo), noche (azul) y descanso (verde). En el mensual cada celda dice además «Día», «Noche» o «Descanso».
- 4 paletas de colores: azul y rojo, morado y rosado, cobre y turquesa, verde y naranja.
- Título, subtítulo y semana desde el lunes o desde el domingo.
- Feriados adicionales escritos a mano (elecciones, etc.).

## Feriados (nacionales; válidos para Atacama)
Se calculan para cualquier año:
- Fijos: 1 ene, 1 may, 21 may, 16 jul, 15 ago, 18 y 19 sep, 1 nov, 8 dic y 25 dic.
- Semana Santa: viernes, sábado y domingo según la fecha de Pascua.
- Pueblos Indígenas (Ley 21.357): el día del solsticio de invierno, en hora de Chile (20 o 21 de junio).
- San Pedro y San Pablo, y Encuentro de Dos Mundos (Ley 19.668): si caen martes, miércoles o jueves pasan al lunes anterior; si caen viernes, al lunes siguiente.
- Iglesias Evangélicas (Ley 20.299): si el 31 de octubre cae martes pasa al viernes 27; si cae miércoles, al viernes 2 de noviembre.
- 17 de septiembre si cae lunes y 20 de septiembre si cae viernes (Ley 20.215). 2 de enero si cae lunes (Ley 20.983).

No incluye feriados regionales de otras zonas (Arica el 7 de junio, Chillán el 20 de agosto). Las elecciones se agregan en «Feriados adicionales».

## Descargar PDF o imprimir
- **Descargar PDF** (recomendado): arma el PDF dentro del navegador, en el tamaño exacto elegido y sin encabezados ni pies con fecha o ruta. No usa servidor, claves de API ni conexión a internet (usa `lib/html-to-image.js` 1.11.11 y `lib/jspdf.umd.min.js` 2.5.1). Resolución aproximada: 300 ppp en carta y 210 ppp en doble carta.
- **Imprimir directo**: si se cambian los márgenes o se activan encabezados, la hoja se ajusta al área imprimible y no se corta. Para que no salgan la fecha ni la ruta, hay que desmarcar «Encabezado y pie de página» en el cuadro de impresión (una página web no puede quitarlos).

## Logos
`logos/` tiene las versiones preparadas para imprimir; `logos.js` las lleva incrustadas (es lo que usa la página, así también salen en el PDF). Los originales (`LMC.png`, `CCMC.png`) no se tocaron.
- `ccmc.png`: se quitó el cuadriculado gris que venía dibujado como fondo y se dejó transparente.
- `lmc.png`: el texto venía en blanco (pensado para fondo oscuro); se pasó a gris oscuro para que se lea sobre papel blanco.

## Turnos
Ciclos (D = día, N = noche, X = descanso; todos los descansos tienen el mismo color), tomados de la planilla «JEFES DE TURNO CCMC.2.xlsx»:
- 4x4 diurno: DDDD XXXX (8 días).
- 4x4 día y noche: DDDD XXXX NNNN XXXX (16 días).
- 4x3 diurno: turno de lunes a jueves y descanso de viernes a domingo, todas las semanas (no pide fecha de inicio).

## Dentro del sitio (desde la versión 1.8)
La página https://supervisorescandelarialmc.cl/home/apps/calendario/ muestra la app en un recuadro (iframe). Cuando la app detecta que está en un recuadro, agrega la clase `en-sitio` (el panel deja de tener barra propia) y le envía su alto al sitio con `postMessage({ tipo: "ssup-app-alto", alto })`, para que el recuadro se estire y haya una sola barra de desplazamiento. Abierta directo en el subdominio funciona igual que antes.

## Caché del navegador
`htaccess-agregar.txt` trae un bloque para pegar al final del `.htaccess` del servidor (`public_html/apps/calendario`). Hace que el navegador revise si `index.html` y los `.js` cambiaron cada vez que se abre la página, para que una versión nueva se vea sin Ctrl+F5. Las imágenes siguen guardándose normalmente.

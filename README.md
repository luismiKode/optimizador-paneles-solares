# ⚡ Optimizador de Paneles Solares

Web single-file para **dibujar cubiertas sobre mapa satélite, optimizar la colocación de paneles fotovoltaicos y generar los planos de la Memoria Técnica** para legalizar una instalación de autoconsumo ≤10 kW en España (ITC-BT-04).

Todo el código está en un único `index.html`. No hay build, no hay backend. Abre el archivo en un navegador y funciona.

## Captura rápida de lo que hace

1. Buscas una dirección → carga mapa satélite de la zona (Esri World Imagery).
2. Arrastras/zoomeas libremente el mapa para encontrar tu tejado.
3. "➕ Nueva cubierta" → dibujas el perímetro con clicks (con snap a horizontal/vertical/paralelo/perpendicular).
4. "⚡ Calcular óptimo" → optimizador probando múltiples rotaciones con prioridad al sur para máximo rendimiento.
5. Edición tipo CAD: click para seleccionar, shift+click para multi-selección, box-select, mover, rotar, paneles inválidos marcados en rojo.
6. "📋 Memoria técnica" → rellenas promotor / instalador / referencia catastral.
7. "📄 PDF" → descarga PDF A3 con **6 planos** listos para la memoria.

## Planos que genera el PDF final

| Nº | Plano | Fuente de los datos |
|----|-------|---------------------|
| 1 | Situación (1:10.000) | Esri World Street Map a zoom 15 |
| 2 | Emplazamiento (1:500) | Esri World Imagery satélite a zoom 19 |
| 3 | Emplazamiento catastral (1:500) | WMS público del Catastro español (OVC) |
| 4 | Esquema unifilar | SVG paramétrico según datos de la instalación |
| 5 | Planta de cubierta (1:100) | Canvas offscreen con cotas, numeración y leyenda |
| 8 | Alzado / sección (1:50) | SVG con pendiente, canto de panel y material |

Cada plano lleva cajetín (promotor, obra, instalador, nº IBTE, técnico, fecha, escala, nº plano, título).

## Features

### Dibujo y edición
- Dibujo con snap automático a horizontal / vertical / paralelo / perpendicular a cualquier arista existente
- Esc pausa el trazo y permite continuar desde el otro extremo
- Click en una cota para editar la longitud exacta (arrastra el vértice correspondiente)
- Undo ilimitado con Ctrl+Z
- Rotación del conjunto + brújula arrastrable para marcar el norte cuando no hay mapa

### Optimización de paneles
- Dos estrategias: "Priorizar orientación sur" (barre rotaciones dentro de una tolerancia configurable) o "Máximo paneles"
- Respeta separación entre paneles y margen al borde de la cubierta
- Recalcular solo la cubierta seleccionada (si tienes varias)

### Manipulación tipo CAD
- Selección múltiple (Shift+click, Alt+click para quitar, box-select con Shift+drag)
- Mover paneles individualmente o en grupo (snap magnético al vecino)
- Rotar paneles individualmente (handle azul) o grupo
- Panel preview antes de colocar (ghost verde válido / rojo inválido)
- Paneles inválidos permitidos pero marcados para ajuste posterior

### Mapa
- Mapa satélite siempre interactivo: zoom con rueda, pan con drag
- Las cubiertas dibujadas se anclan a lat/lng y se mantienen sobre su ubicación real al pan/zoom
- Capa Catastro (WMS) integrada en el plano 3

### Memoria técnica
- Formulario completo: proyecto, promotor, obra, instalador, técnico, instalación eléctrica, cubierta
- Persistencia en localStorage entre sesiones
- Vista previa navegable por los 6 planos antes de exportar
- Botón "Auto" rellena campos técnicos a partir del dibujo (nº paneles, potencia, etc.)

## Uso

**Sin servidor (más rápido, funciona casi todo):**

```bash
open index.html
```

**Con servidor local (recomendado — los planos con mapa funcionan mejor con CORS):**

```bash
# Requiere Node.js
node .claude/server.js
# Luego abre http://localhost:8765
```

O con Python:

```bash
python3 -m http.server 8765 --directory .
```

## Stack técnico

- Vanilla HTML/CSS/JS, un solo fichero
- [Leaflet 1.9.4](https://leafletjs.com/) vía CDN para el mapa interactivo
- [Esri ArcGIS Online](https://www.arcgis.com/index.html) para tiles satélite y callejero (gratis, sin API key)
- [Nominatim / OpenStreetMap](https://nominatim.org/) para geocoding (gratis)
- [WMS del Catastro español (OVC)](https://www.catastro.hacienda.gob.es/) para parcelas
- [jsPDF](https://github.com/parallax/jsPDF) + [html2canvas](https://html2canvas.hertzen.com/) para exportar a PDF

Todo vía CDN, sin build step.

## Estructura

```
.
├── index.html       ← toda la app
├── README.md        ← este archivo
└── .claude/
    ├── launch.json  ← config para preview dev-server
    └── server.js    ← mini static server Node.js
```

## Atajos de teclado

| Tecla | Acción |
|-------|--------|
| `V` | Herramienta seleccionar |
| `P` | Herramienta añadir panel |
| `Del` / `Backspace` | Borrar selección |
| `Ctrl/Cmd + A` | Seleccionar todo |
| `Ctrl/Cmd + Z` | Deshacer |
| `Esc` | Salir del modo actual / cerrar modal / cancelar drag |
| `+` / `-` | Zoom in / out |
| `F` | Ajustar vista al contenido |
| `0` | Resetear vista |
| `Shift` (durante drag) | Desactiva snap |

## Licencia

MIT.

## Limitaciones conocidas

- Esri World Imagery tiene zoom nativo máximo 19; más allá se escalan los tiles.
- El WMS del Catastro solo cubre España (no aplica para instalaciones fuera).
- El PDF puede salir grande (~40 MB) por las capturas de mapa en PNG a 1684×1190 px.
- Para cubiertas con pendientes complejas o formas muy no convexas, el optimizador puede dejar huecos.

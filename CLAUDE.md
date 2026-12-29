# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Tetris en JavaScript vanilla + Canvas. Sin dependencias, `package.json`, build, linter ni tests. Documentación y textos de UI en español (etiquetas del panel en inglés).

## Comandos

```powershell
start index.html               # abrir directamente
python -m http.server 8000     # o `npx serve .`
node --check game.js           # única verificación automática (sintaxis)
```

Comportamiento: verificar jugando en el navegador.

## Arquitectura

`index.html` (DOM) + `style.css` + `game.js` (toda la lógica; script clásico, estado global, `init()` al final del archivo).

- **Índice de tipo 1–7**: el mismo número indexa `PIECES` y `COLORS` y es el valor de las celdas en `board` y en la matriz de la pieza (`0` = vacío). Añadir o reordenar piezas obliga a cambiar ambos arrays, los números dentro de las matrices y el `7` fijo de `randomPiece`.
- **Ciclo de pieza**: `loop` / `softDrop` / `hardDrop` → `lockPiece` → `merge` → `clearLines` → `spawn`. Game over se detecta solo en `spawn`, así que `endGame` puede ejecutarse en mitad de `loop` o del handler de teclado.
- **HUD y render**: `updateHUD` es manual (cualquier cambio de `score`/`lines`/`level` debe llamarlo). `draw` redibuja el tablero cada frame; `drawNext` solo al hacer `spawn`.
- **Overlay** (`#overlay`) compartido entre pausa y game over.

## Acoplamientos

- Cambiar `COLS`, `ROWS` o `BLOCK` exige ajustar `width`/`height` de `<canvas id="board">` en `index.html`.
- `drawNext` usa su propio tamaño de celda (30) sobre una rejilla 4×4 (canvas 120×120).
- Controles documentados en tres sitios: handler `keydown`, panel de `index.html`, tabla del `README.md`.

# Solitario

Juego de Solitario Klondike implementado en un único archivo HTML, sin dependencias ni servidor — se abre directamente en el navegador.

## Cómo jugar

Abre `index.html` en cualquier navegador moderno. No requiere instalación ni conexión a internet (excepto para cargar la fuente Roboto desde Google Fonts en el primer uso).

## Reglas (Klondike)

- **Tablero:** 7 columnas con 1 a 7 cartas; solo la carta superior de cada columna está boca arriba.
- **Mazo/Descarte:** Haz clic en el mazo para voltear una carta al descarte. Al agotarlo puedes reciclarlo.
- **Fundaciones:** Coloca las cartas en orden ascendente (A → K) agrupadas por palo. Ganar requiere completar las cuatro fundaciones.
- **Movimientos en el tablero:** Las cartas se apilan en orden descendente alternando colores. Solo un Rey puede ocupar una columna vacía.

## Controles

| Acción | Ratón / Táctil | Teclado |
|---|---|---|
| Mover carta | Click o arrastrar | — |
| Deshacer | Botón **↩ Deshacer** | `Ctrl+Z` |
| Pista | Botón **? Pista** | — |
| Nueva partida | Botón **Nueva partida** | — |

## Características

- Arrastrar y soltar con ratón y pantalla táctil (ghost card visible sobre el dedo).
- Click inteligente: intenta primero enviar la carta a la fundación y luego a la mejor columna disponible.
- **Sistema de pistas:** resalta la carta a mover (borde amarillo animado) y su destino (borde verde punteado) durante 2,5 segundos. La pista sigue esta prioridad: mover a fundación → revelar carta boca abajo → mover del descarte → cualquier movimiento válido → sacar del mazo.
- Autocompletado cuando todas las cartas están boca arriba y el mazo está vacío.
- Historial de deshacer de hasta 50 jugadas.
- Contador de movimientos y cronómetro en tiempo real.
- Diseño responsive para escritorio, tablet y móvil (desde 360 px de ancho).

## Estructura

```
index.html   # Todo el juego: HTML + CSS + JavaScript (~920 líneas)
```

No hay build steps, bundlers ni frameworks. El archivo es completamente autónomo.

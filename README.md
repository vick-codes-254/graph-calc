# Graphing Calculator v2

An interactive graphing calculator with pan, zoom, coordinate tracing, and presets.

## Features
- Real-time expression plotting
- Pan by dragging and zoom by scroll or buttons
- Double-click to reset view
- Live coordinate display and f(x) value on hover
- One-click expression presets
- Grid lines, axis labels, and smooth curve rendering
- Safe parser via `Function` constructor with isolated Math scope
- Error feedback for invalid syntax

## How to Use
- Type a math expression using `x`
- Click **Plot** or press Enter
- Scroll to zoom, drag to pan
- Hover to see coordinates
- Try presets: x², sin(x), 1/x, log|x|

## Supported
- Basic arithmetic: `+ - * / ^`
- Functions: `sin(x), cos(x), tan(x), log(x), sqrt(x), abs(x)`
- Constants: `PI`
- Other: `pow(x,2), exp(x)`

## Tech
- HTML5 Canvas
- Vanilla JavaScript
- No dependencies

## Local
```
http://localhost/graph-calc
```

## License
MIT
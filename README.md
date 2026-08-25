# Pomodoro Web

Aplicación Pomodoro con **HTML5**, **CSS3** y **JavaScript Vanilla** (sin frameworks ni librerías).

## Cómo abrir

Abre `index.html` en el navegador, o sirve la carpeta con un servidor estático:

```bash
npx serve .
```

Luego visita la URL que indique el servidor (por ejemplo `http://localhost:3000`).

## Estructura

```text
/
├── PLAN.md          # Arquitectura
├── spec.md          # Especificación (fuente de verdad)
├── index.html
├── css/styles.css
├── js/app.js
└── README.md
```

## Funcionalidades

- Work 25:00 / Short Break 05:00
- Start, Pause, Reset y cambio manual de modo
- Contador de Pomodoros (sesión en memoria)
- Notificación visual y sonora al finalizar un ciclo

Detalles de comportamiento: ver [`spec.md`](spec.md) y [`PLAN.md`](PLAN.md).

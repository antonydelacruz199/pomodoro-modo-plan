# Plan de arquitectura — Pomodoro Web (SDD)

Fuente de verdad: [`spec.md`](spec.md). No se implementará nada fuera de ese contrato.

## Alcance (según spec)

- Modos: Work (1500 s) y Short Break (300 s)
- Estados: `idle` | `running` | `paused`
- Controles: Start, Pause, Reset + selector manual de modo
- Contador en memoria: `pomodorosCompletados` (solo al completar Work de forma natural)
- Notificación visual + intento de sonido (Web Audio API)
- Responsive, semántico, accesible; sin frameworks ni librerías

## Estructura de archivos

```text
/
├── PLAN.md
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── app.js
├── spec.md
└── README.md
```

Un solo módulo de entrada: [`js/app.js`](js/app.js) con `type="module"` en el HTML (organización modular interna en un archivo, sin dependencias externas ni carpetas extra no previstas).

## Modelo de estado

Un único objeto de estado en memoria (no `localStorage`):

```js
{
  mode: 'work' | 'shortBreak',
  status: 'idle' | 'running' | 'paused',
  remainingSeconds: number, // 1500 | 300 al reset/cambio de modo
  pomodorosCompletados: number, // inicia en 0
  endsAt: number | null,       // timestamp ms cuando status === 'running'
  intervalId: number | null
}
```

Estado inicial al cargar (§3): Work, `25:00`, contador `0`, `idle`, sin auto-start.

## Motor del temporizador (anti-drift)

Para cumplir §9 y el caso “pestaña en segundo plano”:

1. Al **Start**: calcular `endsAt = Date.now() + remainingSeconds * 1000` y arrancar un `setInterval` (~250 ms) que recalcula `remainingSeconds = max(0, ceil((endsAt - Date.now()) / 1000))`.
2. Al **Pause**: limpiar intervalo, fijar `remainingSeconds` actual, `endsAt = null`, `status = 'paused'`.
3. Al **Reset**: limpiar intervalo; restaurar duración del modo actual; `status = 'idle'`; **no** tocar `pomodorosCompletados`.
4. Guard contra Start múltiple: si `status === 'running'`, no crear otro intervalo.
5. Al llegar a `0`: una sola transición de fin de ciclo (flag/guard para no incrementar dos veces el mismo Pomodoro).

```mermaid
stateDiagram-v2
  [*] --> idle
  idle --> running: Start
  running --> paused: Pause
  paused --> running: Start
  running --> idle: Reset
  paused --> idle: Reset
  running --> idle: TickToZero
```

## Reglas de finalización (§7)

| Evento | Contador | Sonido/UI | Siguiente modo | Auto-start |
|--------|----------|-----------|----------------|------------|
| Work → 00:00 | +1 | sí | Short Break `05:00` | no |
| Short Break → 00:00 | sin cambio | sí | Work `25:00` | no |

Cambio manual de modo (§6): detener, cambiar modo, resetear tiempo del modo, mantener contador, quedar en `idle`.

## Capas en `app.js`

1. **Constants** — `WORK_SECONDS = 1500`, `BREAK_SECONDS = 300`, etiquetas de modo.
2. **State** — mutaciones puras respecto a las reglas anteriores.
3. **Timer** — start/pause/reset/tick + guard de intervalo único.
4. **Format** — `formatTime(seconds)` → `MM:SS` (nunca negativo).
5. **Notify** — texto en área de notificación + intento de beep con `AudioContext`/`OscillatorNode` (sin archivos de audio externos; fallo silencioso si el navegador bloquea audio — §14).
6. **Render** — sincronizar DOM: tiempo, modo activo, contador, estado de botones, `document.title` con tiempo restante para feedback visual en pestaña.
7. **Events** — listeners en Start/Pause/Reset/selector; teclado nativo vía `<button>`.
8. **Init** — estado inicial + primer render.

## Interfaz (`index.html`)

Semántica mínima (§10–11):

- `<header>` con título de la app
- Grupo de modo: dos `<button>` (Work / Short Break) con `aria-pressed`
- Contenedor con `role="timer"` y `aria-live="polite"` para `MM:SS`
- Controles: Start, Pause, Reset (`<button type="button">`)
- Contador de Pomodoros
- Región de notificación (`role="status"` / `aria-live="polite"`)

Sin dependencias CDN. CSS en [`css/styles.css`](css/styles.css).

## Estilos (`styles.css`)

- Variables CSS propias (paleta calmada)
- Layout centrado, tipografía legible, foco visible (`:focus-visible`)
- Responsive: tipografía/controles más grandes en móvil; botones con área táctil adecuada
- Estados de modo distinguibles por texto + estilo (no solo color)
- Deshabilitar Pause cuando `idle` (Pause sin haber iniciado no debe romper estado)

## Notificaciones

- **Visual**: mensaje en el área dedicada (“Pomodoro completado” / “Descanso terminado”) + cambio de modo en UI; actualizar `document.title` durante `running` y restaurar al idle tras fin de ciclo.
- **Sonora**: beep corto vía Web Audio API al completar ciclo; capturar/ignorar rechazo por autoplay policy.

## README

[`README.md`](README.md) mínimo: cómo abrir `index.html`, stack Vanilla, referencia a `spec.md` / `PLAN.md`.

## Fuera de alcance (explícito en §13)

Long Break, tiempos configurables, persistencia, tareas, backend, frameworks/CSS libs, TypeScript.

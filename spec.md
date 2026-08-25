# SPEC — Pomodoro Web

## 1. Objetivo

Desarrollar una aplicación Web tipo Pomodoro usando únicamente:

* HTML5
* CSS3
* JavaScript Vanilla

No se permiten frameworks ni librerías externas.

Este archivo será la fuente principal de requisitos para la implementación SDD.

---

## 2. Funcionalidades

La aplicación debe incluir:

* Temporizador Work de 25 minutos.
* Temporizador Short Break de 5 minutos.
* Botón Start.
* Botón Pause.
* Botón Reset.
* Cambio manual entre Work y Short Break.
* Cambio automático de Work a Short Break al finalizar.
* Cambio automático de Short Break a Work al finalizar.
* Contador de Pomodoros completados.
* Notificación visual y sonora al finalizar un ciclo.
* Diseño responsive para móvil y escritorio.

---

## 3. Estado inicial

Al cargar la aplicación:

```text
Modo: Work
Tiempo: 25:00
Pomodoros completados: 0
Estado: detenido
```

El temporizador no debe iniciar automáticamente.

---

## 4. Modos

### Work

```text
Duración: 25 minutos
Valor interno: 1500 segundos
```

### Short Break

```text
Duración: 5 minutos
Valor interno: 300 segundos
```

---

## 5. Estados del temporizador

El temporizador tendrá tres estados principales:

```text
idle
running
paused
```

### idle

Temporizador detenido y listo para iniciar.

### running

Temporizador ejecutándose.

### paused

Temporizador pausado conservando el tiempo restante.

---

## 6. Reglas de funcionamiento

### Start

* Inicia el temporizador.
* Si está pausado, continúa desde el tiempo restante.
* No debe crear múltiples intervalos si se presiona varias veces.

### Pause

* Detiene temporalmente la cuenta regresiva.
* Conserva el tiempo restante.

### Reset

* Detiene el temporizador.
* Reinicia el tiempo según el modo actual.
* No modifica el contador de Pomodoros.

### Cambio de modo

Al seleccionar Work o Short Break:

* Detener cualquier temporizador activo.
* Cambiar al modo seleccionado.
* Reiniciar el tiempo del nuevo modo.
* Mantener el contador de Pomodoros.
* No iniciar automáticamente.

---

## 7. Finalización de ciclos

### Al finalizar Work

Debe:

1. Incrementar en 1 el contador de Pomodoros.
2. Mostrar una notificación.
3. Intentar reproducir un sonido.
4. Cambiar automáticamente a Short Break.
5. Mostrar `05:00`.
6. Permanecer detenido hasta que el usuario presione Start.

### Al finalizar Short Break

Debe:

1. Mostrar una notificación.
2. Intentar reproducir un sonido.
3. Cambiar automáticamente a Work.
4. Mostrar `25:00`.
5. No incrementar el contador.
6. Permanecer detenido.

---

## 8. Contador de Pomodoros

El contador:

```text
pomodorosCompletados
```

debe comenzar en:

```text
0
```

Solo aumenta cuando un ciclo Work llega naturalmente a `00:00`.

No aumenta por:

* Reset.
* Pause.
* Cambio manual de modo.
* Finalización de Short Break.

No se requiere guardar información después de recargar la página.

---

## 9. Temporizador

El tiempo debe mostrarse en formato:

```text
MM:SS
```

Ejemplos:

```text
25:00
05:00
04:09
00:01
00:00
```

Nunca debe mostrarse un valor negativo.

El temporizador debe evitar errores importantes de tiempo cuando la pestaña se encuentre en segundo plano.

---

## 10. Interfaz

La interfaz debe contener como mínimo:

* Título de la aplicación.
* Selector Work / Short Break.
* Temporizador.
* Botones Start, Pause y Reset.
* Contador de Pomodoros.
* Área de notificación.

El diseño debe ser:

* Limpio.
* Responsive.
* Legible.
* Compatible con móvil y escritorio.

---

## 11. Accesibilidad

Se debe utilizar:

* HTML semántico.
* Elementos `<button>` para acciones.
* Navegación mediante teclado.
* Estados de foco visibles.
* Contraste adecuado.
* Mensajes que no dependan únicamente del color.

---

## 12. Estructura esperada

```text
/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── app.js
├── spec.md
└── README.md
```

---

## 13. Restricciones

No implementar:

* React.
* Vue.
* Angular.
* Bootstrap.
* Tailwind.
* jQuery.
* TypeScript.
* Backend.
* Base de datos.
* Login.
* Registro.
* Gestión de tareas.
* Long Break.
* Configuración personalizada de tiempos.
* Estadísticas avanzadas.

No agregar funcionalidades que no estén definidas en este documento.

---

## 14. Casos importantes

La implementación debe manejar correctamente:

* Start presionado varias veces.
* Pause sin haber iniciado.
* Reset durante ejecución.
* Cambio de modo durante ejecución.
* Cambio de modo durante pausa.
* Finalización exacta en `00:00`.
* Audio bloqueado por el navegador.
* Pestaña enviada a segundo plano.
* Evitar incrementar dos veces el mismo Pomodoro.

---

## 15. Criterios de aceptación

La aplicación se considera correcta si:

1. Inicia mostrando Work y `25:00`.
2. Start inicia la cuenta regresiva.
3. Pause conserva el tiempo restante.
4. Start después de Pause reanuda el ciclo.
5. Reset restaura el tiempo inicial.
6. Completar Work incrementa el contador.
7. Completar Work cambia a Short Break.
8. Completar Short Break cambia a Work.
9. El siguiente ciclo no inicia automáticamente.
10. No existen múltiples temporizadores activos.
11. Nunca se muestran tiempos negativos.
12. Funciona correctamente en móvil y escritorio.
13. Utiliza únicamente HTML, CSS y JavaScript Vanilla.

---

## 16. Regla SDD

La IA debe implementar únicamente lo definido en este documento.

Si es necesario cambiar un comportamiento funcional, primero debe modificarse:

```text
spec.md
```

y luego actualizar el código.

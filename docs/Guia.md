# Guía de not_taskbar

## Instalación

Copia `not_taskbar.inc` en la ruta de includes del compilador.

```pawn
#include <a_samp>
#include <progress2>

#define MAX_TASKBAR 3 // Opcional (default: 3)
#include <not_taskbar>
```

## Ciclo de una tarea

Guarda un ID por tarea y jugador. Si `ShowTaskBar` devuelve `INVALID_TASKBAR_ID`, comprueba `GetActiveTaskBarsCount` y el límite `MAX_TASKBAR`. La etiqueta de tiempo se actualiza desde tu script.

```pawn
new tarea = ShowTaskBar(playerid, "Entrega", "Recoge la caja", "02:00", 4);
if (tarea != INVALID_TASKBAR_ID)
{
    UpdateTaskBarProgress(playerid, tarea, 1);
    UpdateTaskBarDescription(playerid, tarea, "Lleva la caja al muelle");
    UpdateTaskBarTime(playerid, tarea, "01:30");
}
```

En este ejemplo una unidad equivale a un cuarto del total. Antes de actualizar desde un temporizador, comprueba `IsTaskBarActive`. Cuando termine la tarea, detén el temporizador y llama a `HideTaskBar(playerid, tarea)` con una variable.

## Recursos

[Ejemplo completo](https://github.com/by-not/not_taskbar/blob/main/test.pwn) · [Referencia y configuración](https://github.com/by-not/not_taskbar/blob/main/README.es.md)

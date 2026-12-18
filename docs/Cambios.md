# Cambios en not_taskbar

Versión anterior [da67d50](https://github.com/by-not/not_taskbar/tree/da67d50767674f27b608b3bccb5590f12802079a). [Comparar con main](https://github.com/by-not/not_taskbar/compare/da67d50767674f27b608b3bccb5590f12802079a...main).

- La actualización de la descripción omite los textos idénticos. Si se conserva la altura se cambia únicamente la cadena.
- Cuando cambia el número de líneas se reconstruyen la barra afectada y las anteriores que necesitan moverse.
- Se reutiliza `progress2` si el proyecto ya lo incluye.

## Migración y prueba

Mantén una sola copia del include en la ruta del compilador y conserva `progress2`. Abre tres tareas, cambia dos veces la descripción central por el mismo texto y después amplíala a varias líneas. Comprueba la separación, los tiempos y el progreso de las tres antes de ocultar la central.

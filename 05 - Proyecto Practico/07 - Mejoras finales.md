# Mejoras finales

## Objetivo de aprendizaje

Agregar detalles de calidad a la aplicacion de tareas.

## Tiempo estimado

10 minutos

## Lectura

Una aplicacion no termina cuando funciona una vez. Debe ser clara, facil de usar y facil de mantener. Las mejoras finales pueden incluir estados vacios, validaciones, filtros, estilos, separacion de componentes y limpieza de codigo.

## Lista de mejoras sugeridas

- Mostrar mensaje cuando no hay tareas.
- Agregar filtros: todas, pendientes y completadas.
- Validar longitud minima de tarea.
- Separar componentes visuales.
- Agregar estilos con CSS Modules.
- Crear un hook `useTareas`.
- Agregar persistencia con `localStorage`.

## Ejemplo de filtro

```jsx
function filtrarTareas(tareas, filtro) {
  if (filtro === "pendientes") {
    return tareas.filter((tarea) => !tarea.completada);
  }

  if (filtro === "completadas") {
    return tareas.filter((tarea) => tarea.completada);
  }

  return tareas;
}
```

## Mini ejercicio final

Entrega una version de la app con:

- Componentes separados.
- Agregar, completar y eliminar tareas.
- Filtros.
- Persistencia en `localStorage`.
- Estilos basicos.

## Siguiente tema

[[../99 - Glosario React|Glosario React]]

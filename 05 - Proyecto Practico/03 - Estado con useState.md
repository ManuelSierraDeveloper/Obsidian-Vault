# Estado con useState

## Objetivo de aprendizaje

Agregar acciones de completar y eliminar tareas usando `useState`.

## Tiempo estimado

10 minutos

## Lectura

La lista de tareas es un array en estado. Para modificarla, no usamos `push`, `splice` ni mutaciones directas. Creamos nuevos arrays con `map` y `filter`.

## Codigo

```jsx
import { useState } from "react";

function App() {
  const [tareas, setTareas] = useState([]);

  function agregar(texto) {
    setTareas([...tareas, { id: Date.now(), texto, completada: false }]);
  }

  function alternar(id) {
    setTareas(
      tareas.map((tarea) =>
        tarea.id === id ? { ...tarea, completada: !tarea.completada } : tarea
      )
    );
  }

  function eliminar(id) {
    setTareas(tareas.filter((tarea) => tarea.id !== id));
  }

  return (
    <main>
      <button onClick={() => agregar("Nueva tarea")}>Agregar ejemplo</button>
      <ul>
        {tareas.map((tarea) => (
          <li key={tarea.id}>
            <span onClick={() => alternar(tarea.id)}>
              {tarea.completada ? "[x]" : "[ ]"} {tarea.texto}
            </span>
            <button onClick={() => eliminar(tarea.id)}>Eliminar</button>
          </li>
        ))}
      </ul>
    </main>
  );
}

export default App;
```

## Mini ejercicio

Muestra cuantas tareas estan completadas.

## Siguiente tema

[[04 - Refactor con useReducer]]

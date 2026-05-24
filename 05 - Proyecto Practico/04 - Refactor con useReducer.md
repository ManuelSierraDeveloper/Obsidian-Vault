# Refactor con useReducer

## Objetivo de aprendizaje

Reemplazar varias actualizaciones de estado por un reducer con acciones claras.

## Tiempo estimado

10 minutos

## Lectura

Cuando una lista tiene varias operaciones, `useReducer` puede hacer que el codigo sea mas expresivo. En vez de tener varias funciones modificando estado directamente, enviamos acciones: `agregar`, `alternar`, `eliminar`.

## Codigo

```jsx
import { useReducer } from "react";

function reducer(tareas, action) {
  if (action.type === "agregar") {
    return [...tareas, { id: Date.now(), texto: action.texto, completada: false }];
  }

  if (action.type === "alternar") {
    return tareas.map((tarea) =>
      tarea.id === action.id ? { ...tarea, completada: !tarea.completada } : tarea
    );
  }

  if (action.type === "eliminar") {
    return tareas.filter((tarea) => tarea.id !== action.id);
  }

  return tareas;
}

function App() {
  const [tareas, dispatch] = useReducer(reducer, []);

  return (
    <main>
      <button onClick={() => dispatch({ type: "agregar", texto: "Estudiar hooks" })}>
        Agregar
      </button>
      <ul>
        {tareas.map((tarea) => (
          <li key={tarea.id}>
            <span onClick={() => dispatch({ type: "alternar", id: tarea.id })}>
              {tarea.completada ? "[x]" : "[ ]"} {tarea.texto}
            </span>
            <button onClick={() => dispatch({ type: "eliminar", id: tarea.id })}>
              Eliminar
            </button>
          </li>
        ))}
      </ul>
    </main>
  );
}

export default App;
```

## Mini ejercicio

Agrega la accion `limpiar` para borrar todas las tareas.

## Siguiente tema

[[05 - Contexto global con useContext]]

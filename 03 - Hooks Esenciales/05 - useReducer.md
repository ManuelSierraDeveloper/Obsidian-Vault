# useReducer

## Objetivo de aprendizaje

Usar `useReducer` para manejar estado con multiples acciones y reglas de actualizacion mas claras.

## Tiempo estimado

10 minutos

## Lectura

`useReducer` es una alternativa a `useState` cuando el estado es mas complejo o cuando las actualizaciones tienen varias acciones posibles. En vez de llamar directamente a una funcion `set`, enviamos acciones a un reducer.

Un reducer es una funcion que recibe el estado actual y una accion, y devuelve el nuevo estado. Esta idea ayuda a centralizar la logica de cambios.

Conviene usar `useReducer` cuando tienes estados relacionados, muchas transiciones o acciones con nombres claros como `agregar`, `eliminar`, `completar`, `reiniciar`.

## Ejemplo practico en React + Vite

```jsx
import { useReducer, useState } from "react";

const estadoInicial = [];

function tareasReducer(state, action) {
  if (action.type === "agregar") {
    return [...state, { id: Date.now(), texto: action.texto, completada: false }];
  }

  if (action.type === "alternar") {
    return state.map((tarea) =>
      tarea.id === action.id ? { ...tarea, completada: !tarea.completada } : tarea
    );
  }

  if (action.type === "eliminar") {
    return state.filter((tarea) => tarea.id !== action.id);
  }

  return state;
}

function App() {
  const [tareas, dispatch] = useReducer(tareasReducer, estadoInicial);
  const [texto, setTexto] = useState("");

  function agregarTarea(event) {
    event.preventDefault();
    if (texto.trim() === "") return;
    dispatch({ type: "agregar", texto });
    setTexto("");
  }

  return (
    <main>
      <form onSubmit={agregarTarea}>
        <input value={texto} onChange={(event) => setTexto(event.target.value)} />
        <button>Agregar</button>
      </form>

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

## Errores comunes

- Mutar el estado dentro del reducer.
- Hacer efectos secundarios dentro del reducer.
- Usar `useReducer` para casos muy simples donde `useState` seria mas claro.

## Mini ejercicio

Agrega una accion `limpiarCompletadas` para eliminar todas las tareas completadas.

## Siguiente tema

[[06 - useMemo]]

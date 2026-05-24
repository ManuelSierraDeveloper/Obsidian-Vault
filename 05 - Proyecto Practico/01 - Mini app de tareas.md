# Mini app de tareas

## Objetivo de aprendizaje

Construir una primera aplicacion completa de tareas con React y Vite.

## Tiempo estimado

10 minutos

## Lectura

El proyecto practico conecta los conceptos del curso: componentes, eventos, estado, formularios, listas y hooks. Empezaremos con una version simple en `App.jsx` y luego la iremos mejorando.

La aplicacion permitira agregar tareas, mostrarlas en una lista y, mas adelante, marcarlas como completadas, eliminarlas y guardarlas en `localStorage`.

## Codigo inicial

Archivo: `src/App.jsx`

```jsx
import { useState } from "react";

function App() {
  const [texto, setTexto] = useState("");
  const [tareas, setTareas] = useState([]);

  function agregarTarea(event) {
    event.preventDefault();
    if (texto.trim() === "") return;

    const nuevaTarea = {
      id: Date.now(),
      texto,
      completada: false,
    };

    setTareas([...tareas, nuevaTarea]);
    setTexto("");
  }

  return (
    <main>
      <h1>Mis tareas</h1>
      <form onSubmit={agregarTarea}>
        <input value={texto} onChange={(event) => setTexto(event.target.value)} />
        <button>Agregar</button>
      </form>
      <ul>
        {tareas.map((tarea) => (
          <li key={tarea.id}>{tarea.texto}</li>
        ))}
      </ul>
    </main>
  );
}

export default App;
```

## Mini ejercicio

Agrega un mensaje que diga cuantas tareas hay en total.

## Siguiente tema

[[02 - Componentizar la app]]

# Formularios controlados

## Objetivo de aprendizaje

Crear formularios donde React controla el valor de los campos.

## Tiempo estimado

10 minutos

## Lectura

Un formulario controlado es aquel donde el valor del input vive en el estado de React. El input muestra `value={estado}` y actualiza el estado con `onChange`.

Este patron facilita validaciones, limpieza del formulario, mensajes de error y envio de datos. La idea es que React sea la fuente de verdad del formulario.

## Ejemplo practico en React + Vite

```jsx
import { useState } from "react";

function App() {
  const [titulo, setTitulo] = useState("");
  const [tareas, setTareas] = useState([]);

  function agregarTarea(event) {
    event.preventDefault();
    if (titulo.trim() === "") return;
    setTareas([...tareas, { id: Date.now(), titulo }]);
    setTitulo("");
  }

  return (
    <main>
      <form onSubmit={agregarTarea}>
        <input value={titulo} onChange={(event) => setTitulo(event.target.value)} />
        <button>Agregar</button>
      </form>
      <ul>{tareas.map((tarea) => <li key={tarea.id}>{tarea.titulo}</li>)}</ul>
    </main>
  );
}

export default App;
```

## Errores comunes

- Usar `value` sin `onChange`.
- No limpiar el input despues de enviar.
- No validar espacios en blanco.

## Mini ejercicio

Agrega un campo `descripcion` y muestralo junto a cada tarea.

## Siguiente tema

[[05 - Formularios con multiples campos]]

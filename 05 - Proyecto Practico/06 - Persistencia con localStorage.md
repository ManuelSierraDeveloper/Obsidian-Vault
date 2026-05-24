# Persistencia con localStorage

## Objetivo de aprendizaje

Guardar tareas en el navegador para que no se pierdan al recargar.

## Tiempo estimado

10 minutos

## Lectura

`localStorage` permite guardar strings en el navegador. Como nuestras tareas son arrays de objetos, usamos `JSON.stringify` para guardar y `JSON.parse` para leer.

La carga inicial puede hacerse con una funcion dentro de `useState` o con inicializacion del reducer. El guardado se hace con `useEffect` cuando cambian las tareas.

## Codigo

```jsx
import { useEffect, useReducer } from "react";

function cargarTareas() {
  const guardadas = localStorage.getItem("tareas");
  return guardadas ? JSON.parse(guardadas) : [];
}

function reducer(tareas, action) {
  if (action.type === "agregar") {
    return [...tareas, { id: Date.now(), texto: action.texto, completada: false }];
  }
  return tareas;
}

function App() {
  const [tareas, dispatch] = useReducer(reducer, [], cargarTareas);

  useEffect(() => {
    localStorage.setItem("tareas", JSON.stringify(tareas));
  }, [tareas]);

  return (
    <main>
      <button onClick={() => dispatch({ type: "agregar", texto: "Persistir datos" })}>
        Agregar
      </button>
      <pre>{JSON.stringify(tareas, null, 2)}</pre>
    </main>
  );
}

export default App;
```

## Errores comunes

- Guardar objetos sin `JSON.stringify`.
- No manejar el caso donde no hay datos guardados.
- Guardar en cada render sin usar `useEffect`.

## Mini ejercicio

Agrega un boton para borrar `localStorage` y reiniciar la lista.

## Siguiente tema

[[07 - Mejoras finales]]

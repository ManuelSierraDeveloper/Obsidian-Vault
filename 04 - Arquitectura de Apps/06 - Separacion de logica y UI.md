# Separacion de logica y UI

## Objetivo de aprendizaje

Separar la logica de datos de los componentes visuales.

## Tiempo estimado

10 minutos

## Lectura

Un componente dificil de mantener suele mezclar demasiadas responsabilidades: consulta datos, transforma arrays, valida formularios, maneja eventos y define toda la interfaz.

Separar logica y UI ayuda a que los componentes visuales sean mas simples. La logica puede vivir en hooks personalizados, funciones auxiliares o componentes contenedores.

## Ejemplo practico

Archivo: `src/hooks/useTareas.jsx`

```jsx
import { useState } from "react";

export function useTareas() {
  const [tareas, setTareas] = useState([]);

  function agregar(texto) {
    setTareas([...tareas, { id: Date.now(), texto }]);
  }

  return { tareas, agregar };
}
```

Archivo: `src/App.jsx`

```jsx
import { useTareas } from "./hooks/useTareas";

function App() {
  const { tareas, agregar } = useTareas();

  return (
    <main>
      <button onClick={() => agregar("Estudiar React")}>Agregar</button>
      <ul>{tareas.map((tarea) => <li key={tarea.id}>{tarea.texto}</li>)}</ul>
    </main>
  );
}

export default App;
```

## Errores comunes

- Separar demasiado pronto sin necesidad.
- Crear abstracciones con nombres poco claros.
- Poner logica visual dentro de hooks que deberian ser reutilizables.

## Mini ejercicio

Extrae la logica de un contador a un hook `useContador`.

## Siguiente tema

[[07 - Organizacion de componentes reutilizables]]

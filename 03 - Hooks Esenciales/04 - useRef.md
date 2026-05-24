# useRef

## Objetivo de aprendizaje

Usar `useRef` para guardar referencias a elementos del DOM o valores mutables que no deben provocar render.

## Tiempo estimado

10 minutos

## Lectura

`useRef` devuelve un objeto con una propiedad `.current`. Ese objeto se conserva entre renderizados. A diferencia de `useState`, cambiar `.current` no provoca un nuevo render.

Hay dos usos comunes: acceder a un elemento del DOM y guardar valores internos que no necesitan aparecer inmediatamente en pantalla.

Se debe usar con cuidado. Si un valor afecta la interfaz visual, normalmente debe estar en estado. Si solo necesitas recordar algo internamente, `useRef` puede ser una buena opcion.

## Ejemplo practico en React + Vite

```jsx
import { useRef } from "react";

function App() {
  const inputRef = useRef(null);

  function enfocarInput() {
    inputRef.current.focus();
  }

  return (
    <main>
      <input ref={inputRef} placeholder="Escribe tu nombre" />
      <button onClick={enfocarInput}>Enfocar input</button>
    </main>
  );
}

export default App;
```

## Ejemplo como valor mutable

```jsx
import { useRef, useState } from "react";

function App() {
  const renders = useRef(0);
  const [texto, setTexto] = useState("");

  renders.current += 1;

  return (
    <main>
      <input value={texto} onChange={(event) => setTexto(event.target.value)} />
      <p>Renders: {renders.current}</p>
    </main>
  );
}

export default App;
```

## Errores comunes

- Usar `useRef` para reemplazar todo uso de estado.
- Leer `ref.current` antes de que el elemento exista.
- Modificar el DOM de forma excesiva en lugar de dejar que React controle la UI.

## Mini ejercicio

Crea un formulario con dos inputs y un boton que enfoque el segundo input.

## Siguiente tema

[[05 - useReducer]]

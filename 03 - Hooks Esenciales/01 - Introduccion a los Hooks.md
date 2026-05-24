# Introduccion a los Hooks

## Objetivo de aprendizaje

Entender que son los hooks, por que existen y que reglas se deben respetar al usarlos.

## Tiempo estimado

10 minutos

## Lectura

Los hooks son funciones especiales de React que permiten usar caracteristicas como estado, efectos, referencias, contexto y logica reutilizable dentro de componentes funcionales.

Antes de los hooks, muchas funcionalidades avanzadas se escribian con componentes de clase. Hoy, la forma comun de trabajar en React moderno es usar componentes funcionales y hooks.

Un hook suele empezar con la palabra `use`: `useState`, `useEffect`, `useRef`, `useReducer`, `useContext`, entre otros. Esta convencion no es decorativa; ayuda a React y a las herramientas de analisis a verificar que estas funciones se usen correctamente.

## Reglas principales

- Llama hooks solo en el nivel superior del componente.
- No llames hooks dentro de `if`, `for`, `while` o funciones anidadas.
- Llama hooks solo desde componentes React o desde custom hooks.
- Si creas un custom hook, su nombre debe iniciar con `use`.

## Ejemplo practico en React + Vite

```jsx
import { useState } from "react";

function App() {
  const [activo, setActivo] = useState(false);

  return (
    <main>
      <p>Estado: {activo ? "activo" : "inactivo"}</p>
      <button onClick={() => setActivo(!activo)}>Cambiar</button>
    </main>
  );
}

export default App;
```

## Explicacion del codigo

`useState` se llama siempre en el mismo lugar cada vez que el componente se renderiza. React depende de ese orden para asociar correctamente cada estado con su componente.

## Errores comunes

- Llamar `useState` dentro de un `if`.
- Usar hooks en archivos que no son componentes ni custom hooks.
- Crear funciones llamadas `useAlgo` que no siguen reglas de hooks.

## Mini ejercicio

Escribe tres ejemplos de datos que podrian manejarse con hooks en una aplicacion universitaria.

## Siguiente tema

[[02 - useState]]

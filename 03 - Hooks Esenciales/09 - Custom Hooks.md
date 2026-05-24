# Custom Hooks

## Objetivo de aprendizaje

Crear hooks personalizados para reutilizar logica entre componentes.

## Tiempo estimado

10 minutos

## Lectura

Un custom hook es una funcion de JavaScript que usa otros hooks y encapsula una logica reutilizable. Debe comenzar con `use`, por ejemplo `useLocalStorage`, `useFormulario` o `useFetch`.

La ventaja es separar la logica de la interfaz. Si varios componentes necesitan guardar datos en `localStorage`, no conviene copiar el mismo `useState` y `useEffect` muchas veces. Podemos crear un hook reusable.

## Ejemplo practico en React + Vite

Archivo: `src/hooks/useLocalStorage.jsx`

```jsx
import { useEffect, useState } from "react";

export function useLocalStorage(clave, valorInicial) {
  const [valor, setValor] = useState(() => {
    const guardado = localStorage.getItem(clave);
    return guardado ? JSON.parse(guardado) : valorInicial;
  });

  useEffect(() => {
    localStorage.setItem(clave, JSON.stringify(valor));
  }, [clave, valor]);

  return [valor, setValor];
}
```

Archivo: `src/App.jsx`

```jsx
import { useLocalStorage } from "./hooks/useLocalStorage";

function App() {
  const [nombre, setNombre] = useLocalStorage("nombre", "");

  return (
    <main>
      <input value={nombre} onChange={(event) => setNombre(event.target.value)} />
      <p>Hola, {nombre}</p>
    </main>
  );
}

export default App;
```

## Errores comunes

- Crear custom hooks para logica que solo se usa una vez y no aporta claridad.
- Olvidar que los custom hooks tambien deben seguir las reglas de hooks.
- Nombrarlos sin el prefijo `use`.

## Mini ejercicio

Crea un hook `useContador` que devuelva `contador`, `incrementar`, `disminuir` y `reiniciar`.

## Siguiente tema

[[10 - Reglas de los Hooks]]

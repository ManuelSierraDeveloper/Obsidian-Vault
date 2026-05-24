# useCallback

## Objetivo de aprendizaje

Comprender que `useCallback` memoriza funciones y cuando puede ayudar en componentes optimizados.

## Tiempo estimado

10 minutos

## Lectura

Cada vez que un componente se renderiza, las funciones declaradas dentro se crean de nuevo. Normalmente esto no es un problema. `useCallback` permite conservar la misma referencia de una funcion mientras no cambien sus dependencias.

Se usa principalmente cuando pasas funciones a componentes hijos que estan optimizados o cuando una funcion es dependencia de otro hook. No debe usarse por costumbre.

## Ejemplo practico en React + Vite

```jsx
import { useCallback, useState } from "react";

function Boton({ onClick, children }) {
  return <button onClick={onClick}>{children}</button>;
}

function App() {
  const [contador, setContador] = useState(0);

  const incrementar = useCallback(() => {
    setContador((valor) => valor + 1);
  }, []);

  return (
    <main>
      <p>{contador}</p>
      <Boton onClick={incrementar}>Incrementar</Boton>
    </main>
  );
}

export default App;
```

## Errores comunes

- Usar `useCallback` en todas las funciones.
- Olvidar dependencias.
- Creer que mejora el rendimiento sin medir.

## Mini ejercicio

Crea una funcion `reiniciar` memorizada con `useCallback` que ponga el contador en cero.

## Siguiente tema

[[08 - useContext]]

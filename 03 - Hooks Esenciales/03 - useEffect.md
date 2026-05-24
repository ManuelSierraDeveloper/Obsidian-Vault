# useEffect

## Objetivo de aprendizaje

Usar `useEffect` para ejecutar efectos secundarios despues del renderizado.

## Tiempo estimado

10 minutos

## Lectura

Un efecto secundario es una accion que ocurre fuera del calculo directo de la interfaz. Por ejemplo: consultar una API, suscribirse a un evento, cambiar el titulo del documento, guardar en `localStorage` o configurar un temporizador.

`useEffect` recibe una funcion y un arreglo de dependencias. La funcion se ejecuta despues del render. El arreglo indica cuando debe repetirse el efecto.

Si el arreglo esta vacio, el efecto se ejecuta una vez al montar el componente. Si contiene variables, se ejecuta cuando alguna de ellas cambia. Si no se pasa arreglo, se ejecuta despues de cada render.

## Ejemplo practico en React + Vite

```jsx
import { useEffect, useState } from "react";

function App() {
  const [contador, setContador] = useState(0);

  useEffect(() => {
    document.title = `Contador: ${contador}`;
  }, [contador]);

  return (
    <main>
      <h1>{contador}</h1>
      <button onClick={() => setContador(contador + 1)}>Incrementar</button>
    </main>
  );
}

export default App;
```

## Limpieza de efectos

```jsx
import { useEffect, useState } from "react";

function Reloj() {
  const [hora, setHora] = useState(new Date());

  useEffect(() => {
    const id = setInterval(() => {
      setHora(new Date());
    }, 1000);

    return () => clearInterval(id);
  }, []);

  return <p>{hora.toLocaleTimeString()}</p>;
}

export default Reloj;
```

## Errores comunes

- Olvidar dependencias en el arreglo.
- Usar `useEffect` para calcular datos que podrian calcularse directamente.
- No limpiar intervalos, timeouts o suscripciones.

## Mini ejercicio

Crea un componente que guarde el valor de un input en `localStorage` cada vez que cambie.

## Siguiente tema

[[04 - useRef]]

# Reglas de los Hooks

## Objetivo de aprendizaje

Consolidar las reglas de hooks y aprender a detectar errores comunes de uso.

## Tiempo estimado

10 minutos

## Lectura

React necesita que los hooks se ejecuten siempre en el mismo orden. Por eso no se pueden llamar dentro de condicionales, ciclos o funciones internas que a veces se ejecutan y a veces no.

Si el orden cambia entre renders, React no puede asociar correctamente cada estado o efecto con su posicion interna. Esto produce bugs dificiles de rastrear.

La solucion es mover las condiciones dentro del hook o retornar temprano despues de declarar los hooks necesarios.

## Ejemplo incorrecto

```jsx
import { useState } from "react";

function App({ activo }) {
  if (activo) {
    const [contador, setContador] = useState(0);
  }

  return <p>Ejemplo incorrecto</p>;
}

export default App;
```

## Ejemplo correcto

```jsx
import { useState } from "react";

function App({ activo }) {
  const [contador, setContador] = useState(0);

  if (!activo) {
    return <p>Componente inactivo</p>;
  }

  return (
    <main>
      <p>{contador}</p>
      <button onClick={() => setContador(contador + 1)}>Incrementar</button>
    </main>
  );
}

export default App;
```

## Errores comunes

- Llamar hooks dentro de `map`.
- Llamar hooks dentro de handlers como `onClick`.
- Crear condiciones alrededor de hooks.
- Usar hooks en funciones normales que no son componentes ni custom hooks.

## Mini ejercicio

Revisa tus componentes anteriores e identifica si todos los hooks estan en el nivel superior.

## Siguiente tema

[[../04 - Arquitectura de Apps/01 - Estructura de carpetas en Vite|Estructura de carpetas en Vite]]

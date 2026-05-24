# Renderizado condicional

## Objetivo de aprendizaje

Mostrar u ocultar partes de la interfaz segun una condicion.

## Tiempo estimado

10 minutos

## Lectura

El renderizado condicional permite que una interfaz cambie segun el estado. En React no se suele ocultar todo manualmente con CSS; muchas veces decidimos que JSX se devuelve segun los datos actuales.

Las formas mas comunes son el operador ternario, el operador `&&` y retornos tempranos. El ternario sirve cuando hay dos alternativas. `&&` sirve cuando solo quieres mostrar algo si una condicion es verdadera. El retorno temprano sirve cuando una pantalla completa depende de un estado como carga, error o permisos.

## Ejemplo practico en React + Vite

```jsx
import { useState } from "react";

function App() {
  const [sesionActiva, setSesionActiva] = useState(false);

  return (
    <main>
      <h1>Panel</h1>
      {sesionActiva ? <p>Bienvenido al sistema</p> : <p>Debes iniciar sesion</p>}
      {sesionActiva && <button>Ir al perfil</button>}
      <button onClick={() => setSesionActiva(!sesionActiva)}>Cambiar sesion</button>
    </main>
  );
}

export default App;
```

## Errores comunes

- Usar ternarios demasiado largos dentro del JSX.
- Confundir ocultar con no renderizar.
- Repetir mucho JSX en ambas ramas.

## Mini ejercicio

Crea tres estados visuales: cargando, error y datos disponibles.

## Siguiente tema

[[02 - Listas y keys]]

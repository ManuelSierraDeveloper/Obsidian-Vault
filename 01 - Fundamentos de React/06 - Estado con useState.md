# Estado con useState

## Objetivo de aprendizaje

Entender que es el estado local y usar `useState` para actualizar una interfaz cuando cambian los datos.

## Tiempo estimado

10 minutos

## Lectura

El estado representa informacion que puede cambiar mientras la aplicacion se ejecuta. Por ejemplo: el valor de un contador, el texto de un formulario, si un modal esta abierto o la lista de tareas de un usuario.

En React, cuando una variable normal cambia, la interfaz no necesariamente se actualiza. Para que React sepa que debe volver a renderizar un componente, usamos estado. El hook `useState` crea una variable de estado y una funcion para actualizarla.

La regla practica es: si un dato cambia y ese cambio debe verse en pantalla, probablemente debe ser estado.

## Conceptos clave

- `useState` se importa desde React.
- Devuelve un valor y una funcion actualizadora.
- Nunca se debe modificar estado directamente.
- Actualizar estado provoca un nuevo render.

## Ejemplo practico en React + Vite

Archivo: `src/App.jsx`

```jsx
import { useState } from "react";

function App() {
  const [contador, setContador] = useState(0);

  function incrementar() {
    setContador(contador + 1);
  }

  return (
    <main>
      <h1>Contador</h1>
      <p>Valor actual: {contador}</p>
      <button onClick={incrementar}>Incrementar</button>
    </main>
  );
}

export default App;
```

## Explicacion del codigo

`contador` guarda el valor actual. `setContador` es la funcion que permite cambiarlo. Cuando se hace clic en el boton, se ejecuta `incrementar`, cambia el estado y React vuelve a dibujar el componente con el nuevo valor.

## Errores comunes

- Hacer `contador = contador + 1` en vez de usar `setContador`.
- Creer que `setContador` actualiza el valor de forma inmediata en la misma linea.
- Guardar en estado datos que se pueden calcular facilmente desde otros datos.

## Mini ejercicio

Agrega un boton para disminuir el contador y otro para reiniciarlo en cero.

## Preguntas de repaso

- Que tipo de datos deberian estar en estado?
- Por que no se modifica el estado directamente?
- Que pasa cuando llamas a una funcion `set` de estado?

## Siguiente tema

[[07 - Comunicacion entre componentes]]

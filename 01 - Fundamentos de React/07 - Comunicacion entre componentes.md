# Comunicacion entre componentes

## Objetivo de aprendizaje

Comprender como los componentes se comunican usando props, callbacks y estado compartido.

## Tiempo estimado

10 minutos

## Lectura

En React, la comunicacion mas simple ocurre del padre al hijo mediante props. Pero muchas veces el hijo necesita avisar al padre que algo ocurrio: un clic, un cambio en un input o la seleccion de un elemento.

Para eso el padre puede enviar una funcion como prop. El hijo ejecuta esa funcion cuando ocurre un evento. A este patron se le suele llamar comunicacion hijo a padre mediante callbacks.
	
Cuando dos componentes hermanos necesitan compartir informacion, lo comun es subir el estado al ancestro comun mas cercano. Ese componente padre guarda el estado y lo reparte como props a los hijos que lo necesitan.

## Conceptos clave

- Padre a hijo: props.
- Hijo a padre: funciones callback.
- Hermanos: estado en un padre comun.
- El estado debe vivir donde tenga sentido para los componentes que lo usan.

## Ejemplo practico en React + Vite

Archivo: `src/components/BotonMensaje.jsx`

```jsx
function BotonMensaje({ onEnviar }) {
  return <button onClick={() => onEnviar("Hola desde el hijo")}>Enviar mensaje</button>;
}

export default BotonMensaje;
```

Archivo: `src/App.jsx`

```jsx
import { useState } from "react";
import BotonMensaje from "./components/BotonMensaje";

function App() {
  const [mensaje, setMensaje] = useState("Sin mensaje");

  return (
    <main>
      <h1>Comunicacion</h1>
      <p>{mensaje}</p>
      <BotonMensaje onEnviar={setMensaje} />
    </main>
  );
}

export default App;
```

## Explicacion del codigo

`App` tiene el estado `mensaje`. El componente hijo `BotonMensaje` no cambia el estado directamente, pero recibe `onEnviar`. Cuando el usuario hace clic, el hijo ejecuta esa funcion y el padre actualiza su estado.

## Errores comunes

- Intentar que un hijo modifique directamente el estado del padre.
- Duplicar el mismo estado en varios componentes.
- Subir demasiado el estado sin necesidad.

## Mini ejercicio

Crea un componente `SelectorTema` que tenga dos botones: Claro y Oscuro. Al hacer clic, debe cambiar un texto en `App` que indique el tema seleccionado.

## Preguntas de repaso

- Como envia datos un padre a un hijo?
- Como avisa un hijo al padre que ocurrio algo?
- Que significa levantar el estado?

## Siguiente tema

[[08 - Manejo de contexto entre componentes]]

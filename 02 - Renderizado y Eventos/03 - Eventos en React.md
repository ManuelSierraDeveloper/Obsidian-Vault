# Eventos en React

## Objetivo de aprendizaje

Manejar eventos de usuario como clics, cambios de input y envios de formulario.

## Tiempo estimado

10 minutos

## Lectura

React usa eventos parecidos a los del navegador, pero escritos en camelCase: `onClick`, `onChange`, `onSubmit`. En lugar de pasar un string, se pasa una funcion.

Los eventos conectan la interaccion del usuario con el estado de la aplicacion. Un boton puede cambiar un contador, un input puede actualizar texto y un formulario puede agregar datos a una lista.

## Ejemplo practico en React + Vite

```jsx
import { useState } from "react";

function App() {
  const [nombre, setNombre] = useState("");

  function manejarCambio(event) {
    setNombre(event.target.value);
  }

  return (
    <main>
      <input value={nombre} onChange={manejarCambio} placeholder="Nombre" />
      <p>Hola, {nombre}</p>
    </main>
  );
}

export default App;
```

## Errores comunes

- Escribir `onclick` en vez de `onClick`.
- Ejecutar la funcion inmediatamente: `onClick={guardar()}`.
- Olvidar `event.preventDefault()` en formularios.

## Mini ejercicio

Crea un boton que alterne entre mostrar y ocultar una descripcion.

## Siguiente tema

[[04 - Formularios controlados]]

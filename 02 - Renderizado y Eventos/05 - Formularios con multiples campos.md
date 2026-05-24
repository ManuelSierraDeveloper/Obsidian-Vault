# Formularios con multiples campos

## Objetivo de aprendizaje

Manejar varios campos de formulario usando un objeto de estado.

## Tiempo estimado

10 minutos

## Lectura

Cuando un formulario tiene varios campos, crear un `useState` por campo puede funcionar, pero tambien puede crecer demasiado. Una alternativa es guardar todo el formulario en un objeto.

Para actualizar un campo especifico usamos el nombre del input y el operador spread. Esto permite conservar el resto de campos sin sobrescribirlos.

## Ejemplo practico en React + Vite

```jsx
import { useState } from "react";

function App() {
  const [formulario, setFormulario] = useState({ nombre: "", correo: "", semestre: "" });

  function manejarCambio(event) {
    const { name, value } = event.target;
    setFormulario({ ...formulario, [name]: value });
  }

  return (
    <main>
      <input name="nombre" value={formulario.nombre} onChange={manejarCambio} />
      <input name="correo" value={formulario.correo} onChange={manejarCambio} />
      <input name="semestre" value={formulario.semestre} onChange={manejarCambio} />
      <pre>{JSON.stringify(formulario, null, 2)}</pre>
    </main>
  );
}

export default App;
```

## Errores comunes

- Olvidar el atributo `name`.
- Sobrescribir todo el objeto sin spread.
- Guardar numeros como strings sin convertir cuando sea necesario.

## Mini ejercicio

Agrega un campo `programa` y un select para elegir entre Ingenieria, Medicina y Derecho.

## Siguiente tema

[[06 - Validacion basica de formularios]]

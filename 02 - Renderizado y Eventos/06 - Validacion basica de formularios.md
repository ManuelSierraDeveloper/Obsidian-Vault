# Validacion basica de formularios

## Objetivo de aprendizaje

Validar campos antes de enviar datos y mostrar mensajes de error utiles.

## Tiempo estimado

10 minutos

## Lectura

Validar un formulario significa comprobar que los datos cumplen ciertas reglas: campos obligatorios, longitud minima, formato de correo o valores permitidos.

En React podemos guardar errores en estado. Al enviar el formulario, revisamos los valores y mostramos mensajes. Una buena validacion no solo bloquea el envio; tambien explica que debe corregir el usuario.

## Ejemplo practico en React + Vite

```jsx
import { useState } from "react";

function App() {
  const [correo, setCorreo] = useState("");
  const [error, setError] = useState("");

  function enviar(event) {
    event.preventDefault();
    if (!correo.includes("@")) {
      setError("El correo debe contener @");
      return;
    }
    setError("");
    alert("Formulario enviado");
  }

  return (
    <main>
      <form onSubmit={enviar}>
        <input value={correo} onChange={(event) => setCorreo(event.target.value)} />
        {error && <p>{error}</p>}
        <button>Enviar</button>
      </form>
    </main>
  );
}

export default App;
```

## Errores comunes

- Validar solo visualmente sin impedir el envio.
- Mostrar mensajes genericos.
- No limpiar errores cuando el usuario corrige.

## Mini ejercicio

Valida nombre obligatorio y semestre entre 1 y 10.

## Siguiente tema

[[../03 - Hooks Esenciales/01 - Introduccion a los Hooks|Introduccion a los Hooks]]

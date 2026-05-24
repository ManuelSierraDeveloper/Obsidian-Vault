# useState

## Objetivo de aprendizaje

Usar `useState` para manejar estado local con strings, numeros, booleanos, arrays y objetos.

## Tiempo estimado

10 minutos

## Lectura

`useState` es el hook mas basico y probablemente el mas usado. Permite declarar una variable de estado en un componente. A diferencia de una variable normal, cuando el estado cambia React vuelve a renderizar el componente.

El valor inicial puede ser un numero, string, booleano, array u objeto. Para arrays y objetos hay que tener cuidado: no se deben mutar directamente. En su lugar, se crean nuevas versiones.

## Ejemplo con objeto

```jsx
import { useState } from "react";

function App() {
  const [estudiante, setEstudiante] = useState({
    nombre: "Carlos",
    semestre: 3,
  });

  function avanzarSemestre() {
    setEstudiante({
      ...estudiante,
      semestre: estudiante.semestre + 1,
    });
  }

  return (
    <main>
      <h1>{estudiante.nombre}</h1>
      <p>Semestre: {estudiante.semestre}</p>
      <button onClick={avanzarSemestre}>Avanzar semestre</button>
    </main>
  );
}

export default App;
```

## Ejemplo con array

```jsx
import { useState } from "react";

function App() {
  const [temas, setTemas] = useState(["JSX", "Props"]);

  function agregarTema() {
    setTemas([...temas, "Hooks"]);
  }

  return (
    <main>
      <button onClick={agregarTema}>Agregar tema</button>
      <ul>
        {temas.map((tema) => (
          <li key={tema}>{tema}</li>
        ))}
      </ul>
    </main>
  );
}

export default App;
```

## Errores comunes

- Usar `array.push()` y luego esperar que React actualice la vista.
- Modificar propiedades de un objeto directamente.
- Crear demasiados estados separados cuando un objeto podria representar mejor el dato.

## Mini ejercicio

Crea un estado `curso` con `nombre`, `creditos` y `activo`. Agrega botones para cambiar `activo` y sumar un credito.

## Siguiente tema

[[03 - useEffect]]

# useEffect para cargar datos

## Objetivo de aprendizaje

Usar `useEffect` para cargar datos de una API cuando un componente se monta.

## Tiempo estimado

10 minutos

## Lectura

En React, cargar datos desde una API es un efecto secundario. No debe hacerse directamente en el cuerpo del componente, porque el componente se ejecuta cada vez que renderiza. Si llamas `fetch` directamente en el cuerpo, puedes provocar peticiones repetidas sin control.

`useEffect` permite ejecutar una peticion despues del render. Si pasas un arreglo de dependencias vacio `[]`, el efecto se ejecuta una vez cuando el componente se monta.

Dentro de `useEffect` no conviene marcar directamente la funcion principal como `async`. En su lugar, se define una funcion asincrona interna y se llama desde el efecto.

## Conceptos clave

- Cargar datos es un efecto secundario.
- `useEffect(..., [])` ejecuta la carga al montar el componente.
- Una funcion interna `async` permite usar `await` dentro del efecto.
- Los datos recibidos normalmente se guardan en estado.

## Ejemplo practico en React + Vite

Archivo: `src/App.jsx`

```jsx
import { useEffect, useState } from "react";

function App() {
  const [usuarios, setUsuarios] = useState([]);

  useEffect(() => {
    async function cargarUsuarios() {
      const respuesta = await fetch("https://jsonplaceholder.typicode.com/users");
      const datos = await respuesta.json();
      setUsuarios(datos);
    }

    cargarUsuarios();
  }, []);

  return (
    <main>
      <h1>Usuarios</h1>
      <ul>
        {usuarios.map((usuario) => (
          <li key={usuario.id}>{usuario.name}</li>
        ))}
      </ul>
    </main>
  );
}

export default App;
```

## Explicacion del codigo

El componente inicia con `usuarios` como array vacio. Despues del primer render, `useEffect` ejecuta la peticion. Cuando llegan los datos, `setUsuarios` actualiza el estado y React renderiza la lista.

## Errores comunes

- Ejecutar `fetch` directamente en el cuerpo del componente.
- Olvidar el arreglo `[]` y causar multiples peticiones.
- No guardar los datos en estado.

## Mini ejercicio

Carga la lista de posts desde `/posts` y muestra solo los titulos.

## Preguntas de repaso

- Por que se usa `useEffect` para cargar datos?
- Que pasa si omites el arreglo de dependencias?
- Por que se guarda la respuesta en estado?

## Siguiente tema

[[04 - Estados de carga, error y datos]]

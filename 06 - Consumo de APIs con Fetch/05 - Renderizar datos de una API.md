# Renderizar datos de una API

## Objetivo de aprendizaje

Mostrar datos reales de una API usando componentes reutilizables.

## Tiempo estimado

10 minutos

## Lectura

Consumir una API no termina al recibir datos. Tambien hay que presentarlos de forma clara. Para eso conviene separar la lista y cada elemento en componentes.

Si la API devuelve un array, normalmente usamos `map`. Si devuelve objetos anidados, debemos revisar la estructura antes de acceder a sus propiedades. Una buena practica es inspeccionar los datos con `console.log` durante el desarrollo.

## Conceptos clave

- Usa componentes para renderizar datos repetidos.
- Usa `key` estable para cada elemento.
- Revisa la forma de los datos antes de renderizar.
- Evita poner demasiada logica de presentacion dentro de `App.jsx`.

## Ejemplo practico en React + Vite

Archivo: `src/components/UsuarioCard.jsx`

```jsx
function UsuarioCard({ usuario }) {
  return (
    <article>
      <h2>{usuario.name}</h2>
      <p>{usuario.email}</p>
      <p>{usuario.company.name}</p>
    </article>
  );
}

export default UsuarioCard;
```

Archivo: `src/App.jsx`

```jsx
import { useEffect, useState } from "react";
import UsuarioCard from "./components/UsuarioCard";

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
      <h1>Directorio de usuarios</h1>
      {usuarios.map((usuario) => (
        <UsuarioCard key={usuario.id} usuario={usuario} />
      ))}
    </main>
  );
}

export default App;
```

## Explicacion del codigo

`App` se encarga de cargar los datos. `UsuarioCard` se encarga de mostrar un usuario. Esta separacion hace que el codigo sea mas facil de mantener.

## Errores comunes

- Acceder a propiedades anidadas sin verificar que existan.
- Usar el indice como `key`.
- Renderizar todo directamente en `App.jsx`.

## Mini ejercicio

Crea un componente `PostCard` y muestra titulo y cuerpo de cada post.

## Preguntas de repaso

- Por que conviene separar un componente para cada item?
- Que problema resuelve `key`?
- Como revisas la estructura de una respuesta JSON?

## Siguiente tema

[[06 - Peticiones POST con fetch]]

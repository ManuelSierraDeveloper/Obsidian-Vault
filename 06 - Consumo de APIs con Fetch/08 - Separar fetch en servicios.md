# Separar fetch en servicios

## Objetivo de aprendizaje

Mover la logica de peticiones HTTP a archivos de servicios para mantener componentes mas limpios.

## Tiempo estimado

10 minutos

## Lectura

Si cada componente contiene directamente sus `fetch`, el codigo puede volverse repetitivo y dificil de probar. Una practica comun es crear archivos de servicios. Un servicio agrupa funciones para comunicarse con una API.

Por ejemplo, `postsService.js` puede tener `obtenerPosts`, `crearPost`, `actualizarPost` y `eliminarPost`. Los componentes solo llaman esas funciones y se enfocan en la interfaz.

## Conceptos clave

- Un servicio separa comunicacion HTTP de la UI.
- Los componentes quedan mas legibles.
- Puedes reutilizar funciones de API en varios lugares.
- Es mas facil cambiar la URL base desde un solo archivo.

## Ejemplo practico en React + Vite

Archivo: `src/services/postsService.js`

```js
const API_URL = "https://jsonplaceholder.typicode.com/posts";

export async function obtenerPosts() {
  const respuesta = await fetch(API_URL);

  if (!respuesta.ok) {
    throw new Error("No se pudieron cargar los posts");
  }

  return respuesta.json();
}

export async function crearPost(post) {
  const respuesta = await fetch(API_URL, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify(post),
  });

  if (!respuesta.ok) {
    throw new Error("No se pudo crear el post");
  }

  return respuesta.json();
}
```

Archivo: `src/App.jsx`

```jsx
import { useEffect, useState } from "react";
import { obtenerPosts } from "./services/postsService";

function App() {
  const [posts, setPosts] = useState([]);

  useEffect(() => {
    async function cargar() {
      const datos = await obtenerPosts();
      setPosts(datos.slice(0, 5));
    }

    cargar();
  }, []);

  return (
    <main>
      <h1>Posts</h1>
      <ul>{posts.map((post) => <li key={post.id}>{post.title}</li>)}</ul>
    </main>
  );
}

export default App;
```

## Errores comunes

- Crear servicios que tambien renderizan JSX.
- Repetir la URL base en muchos archivos.
- Atrapar errores en el servicio y ocultarlos sin avisar al componente.

## Mini ejercicio

Crea `usuariosService.js` con una funcion `obtenerUsuarios`.

## Preguntas de repaso

- Que ventaja tiene separar servicios?
- Donde deberia vivir la URL base?
- Que responsabilidad queda en el componente?

## Siguiente tema

[[09 - Custom hook useFetch]]

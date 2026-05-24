# Peticiones POST con fetch

## Objetivo de aprendizaje

Enviar datos a una API usando el metodo `POST`.

## Tiempo estimado

10 minutos

## Lectura

El metodo `POST` se usa para crear un recurso. Por ejemplo, crear un usuario, registrar una tarea o enviar un comentario. A diferencia de `GET`, aqui normalmente enviamos datos en el cuerpo de la peticion.

Con `fetch`, el segundo argumento permite configurar la peticion: metodo, cabeceras y cuerpo. Si enviamos JSON, debemos usar `JSON.stringify` y definir la cabecera `Content-Type: application/json`.

En APIs reales, el servidor guarda la informacion. En JSONPlaceholder, la API simula la creacion y responde como si hubiera guardado, pero no persiste realmente el dato.

## Conceptos clave

- `POST` crea datos.
- El cuerpo se envia en `body`.
- Para enviar JSON se usa `JSON.stringify`.
- La cabecera `Content-Type` indica el formato enviado.

## Ejemplo practico en React + Vite

Archivo: `src/App.jsx`

```jsx
import { useState } from "react";

function App() {
  const [titulo, setTitulo] = useState("");
  const [respuestaApi, setRespuestaApi] = useState(null);

  async function crearPost(event) {
    event.preventDefault();

    const respuesta = await fetch("https://jsonplaceholder.typicode.com/posts", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        title: titulo,
        body: "Contenido de ejemplo",
        userId: 1,
      }),
    });

    const datos = await respuesta.json();
    setRespuestaApi(datos);
    setTitulo("");
  }

  return (
    <main>
      <h1>Crear post</h1>
      <form onSubmit={crearPost}>
        <input value={titulo} onChange={(event) => setTitulo(event.target.value)} />
        <button>Enviar</button>
      </form>
      {respuestaApi && <pre>{JSON.stringify(respuestaApi, null, 2)}</pre>}
    </main>
  );
}

export default App;
```

## Explicacion del codigo

El formulario toma un titulo. Al enviarlo, `fetch` crea una peticion `POST` con un cuerpo JSON. La respuesta se muestra en pantalla para observar que devolvio la API.

## Errores comunes

- Enviar un objeto directamente en `body` sin `JSON.stringify`.
- Olvidar `Content-Type`.
- No prevenir el comportamiento por defecto del formulario.

## Mini ejercicio

Agrega un campo `body` para que el usuario escriba el contenido del post.

## Preguntas de repaso

- Para que sirve `POST`?
- Por que usamos `JSON.stringify`?
- Que indica `Content-Type`?

## Siguiente tema

[[07 - PUT PATCH y DELETE]]

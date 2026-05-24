# Que es una API y que es fetch

## Objetivo de aprendizaje

Comprender que es una API, que problema resuelve `fetch` y como React puede consumir datos externos.

## Tiempo estimado

10 minutos

## Lectura

Una API es una forma organizada de comunicar sistemas. En desarrollo web, muchas APIs permiten que una aplicacion frontend pida datos a un servidor. Por ejemplo, una aplicacion React puede solicitar usuarios, productos, publicaciones, calificaciones o tareas.

Cuando una aplicacion React necesita datos externos, no los tiene directamente en el codigo. Debe hacer una peticion HTTP. Una peticion HTTP tiene un metodo, una URL y, a veces, datos adicionales. Los metodos mas comunes son `GET`, `POST`, `PUT`, `PATCH` y `DELETE`.

`fetch` es una funcion nativa del navegador que permite hacer peticiones HTTP desde JavaScript. No pertenece a React, pero se usa mucho dentro de aplicaciones React. `fetch` devuelve una promesa, porque la respuesta del servidor no llega de inmediato.

Una API REST normalmente organiza recursos mediante rutas. Por ejemplo, `https://jsonplaceholder.typicode.com/users` representa una coleccion de usuarios. Si hacemos una peticion `GET` a esa URL, esperamos recibir una lista de usuarios.

## Conceptos clave

- Una API permite que una aplicacion se comunique con otro sistema.
- `fetch` permite hacer peticiones HTTP desde el navegador.
- `GET` sirve para consultar datos.
- `POST` sirve para crear datos.
- `PUT` y `PATCH` sirven para actualizar datos.
- `DELETE` sirve para eliminar datos.
- Muchas APIs devuelven datos en formato JSON.

## Ejemplo practico en React + Vite

Archivo: `src/App.jsx`

```jsx
function App() {
  async function cargarUsuarios() {
    const respuesta = await fetch("https://jsonplaceholder.typicode.com/users");
    const usuarios = await respuesta.json();
    console.log(usuarios);
  }

  return (
    <main>
      <h1>Consumo de APIs</h1>
      <button onClick={cargarUsuarios}>Cargar usuarios</button>
    </main>
  );
}

export default App;
```

## Explicacion del codigo

Al hacer clic en el boton se ejecuta `cargarUsuarios`. La funcion usa `fetch` para pedir datos a una API publica. Luego convierte la respuesta a JSON con `respuesta.json()` y muestra los usuarios en consola.

## Errores comunes

- Pensar que `fetch` es exclusivo de React.
- Olvidar que `fetch` es asincrono.
- Intentar usar la respuesta sin convertirla con `.json()`.
- No revisar errores de red o respuestas fallidas.

## Mini ejercicio

Cambia la URL por `https://jsonplaceholder.typicode.com/posts` y revisa en consola que datos devuelve.

## Preguntas de repaso

- Que es una API?
- Para que sirve `fetch`?
- Por que se usa `await` con `fetch`?

## Siguiente tema

[[02 - Peticiones GET con fetch]]

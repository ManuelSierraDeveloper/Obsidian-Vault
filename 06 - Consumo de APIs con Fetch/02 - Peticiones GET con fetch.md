# Peticiones GET con fetch

## Objetivo de aprendizaje

Realizar peticiones `GET` con `fetch` y entender como convertir la respuesta en datos utilizables.

## Tiempo estimado

10 minutos

## Lectura

El metodo `GET` se usa para consultar datos. Cuando escribes una URL en el navegador, normalmente estas haciendo una peticion `GET`. En una aplicacion React, usamos `fetch` para hacer esa peticion desde JavaScript.

Una respuesta HTTP no es directamente el array u objeto que queremos. Primero recibimos un objeto `Response`. Ese objeto contiene informacion como el estado HTTP, cabeceras y metodos para leer el cuerpo. Si la API devuelve JSON, usamos `await respuesta.json()`.

Tambien es importante revisar `respuesta.ok`. Una peticion puede llegar al servidor y aun asi responder con error, por ejemplo `404` o `500`.

## Conceptos clave

- `GET` consulta datos.
- `fetch(url)` hace una peticion por defecto con metodo `GET`.
- `respuesta.json()` convierte el cuerpo JSON en objetos JavaScript.
- `respuesta.ok` indica si el codigo HTTP fue exitoso.

## Ejemplo practico en React + Vite

Archivo: `src/App.jsx`

```jsx
function App() {
  async function cargarPost() {
    const respuesta = await fetch("https://jsonplaceholder.typicode.com/posts/1");

    if (!respuesta.ok) {
      console.error("No se pudo cargar el post");
      return;
    }

    const post = await respuesta.json();
    console.log(post);
  }

  return (
    <main>
      <h1>Peticion GET</h1>
      <button onClick={cargarPost}>Cargar post</button>
    </main>
  );
}

export default App;
```

## Explicacion del codigo

La URL termina en `/posts/1`, por eso la API devuelve un solo post. Antes de convertir la respuesta a JSON, se revisa `respuesta.ok`. Esto evita tratar como exitosas respuestas que realmente fallaron.

## Errores comunes

- No usar `await` antes de `respuesta.json()`.
- No validar `respuesta.ok`.
- Confundir la respuesta HTTP con los datos finales.

## Mini ejercicio

Consulta `https://jsonplaceholder.typicode.com/users/1` y muestra el resultado en consola.

## Preguntas de repaso

- Que metodo HTTP usa `fetch` por defecto?
- Para que sirve `respuesta.ok`?
- Que hace `respuesta.json()`?

## Siguiente tema

[[03 - useEffect para cargar datos]]

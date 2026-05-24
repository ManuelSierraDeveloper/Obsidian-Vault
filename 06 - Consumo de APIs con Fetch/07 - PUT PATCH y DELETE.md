# PUT PATCH y DELETE

## Objetivo de aprendizaje

Actualizar y eliminar recursos usando los metodos `PUT`, `PATCH` y `DELETE`.

## Tiempo estimado

10 minutos

## Lectura

Ademas de consultar y crear datos, una aplicacion suele actualizar y eliminar informacion. Para eso se usan otros metodos HTTP.

`PUT` suele representar una actualizacion completa del recurso. `PATCH` representa una actualizacion parcial. `DELETE` elimina un recurso. La diferencia exacta puede depender del backend, pero esta convencion es comun en APIs REST.

Con `fetch`, estos metodos se configuran igual que `POST`: usando el segundo argumento.

## Conceptos clave

- `PUT` actualiza un recurso completo.
- `PATCH` actualiza parcialmente.
- `DELETE` elimina un recurso.
- La URL suele incluir el `id` del recurso.

## Ejemplo practico en React + Vite

Archivo: `src/App.jsx`

```jsx
function App() {
  async function actualizarPost() {
    const respuesta = await fetch("https://jsonplaceholder.typicode.com/posts/1", {
      method: "PATCH",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        title: "Titulo actualizado",
      }),
    });

    const datos = await respuesta.json();
    console.log(datos);
  }

  async function eliminarPost() {
    const respuesta = await fetch("https://jsonplaceholder.typicode.com/posts/1", {
      method: "DELETE",
    });

    console.log("Eliminado", respuesta.ok);
  }

  return (
    <main>
      <h1>Actualizar y eliminar</h1>
      <button onClick={actualizarPost}>Actualizar post</button>
      <button onClick={eliminarPost}>Eliminar post</button>
    </main>
  );
}

export default App;
```

## Explicacion del codigo

Ambas peticiones apuntan a `/posts/1`, porque se trabaja sobre un recurso especifico. `PATCH` envia un cambio parcial. `DELETE` no necesita cuerpo en este ejemplo.

## Errores comunes

- Hacer `DELETE` a la coleccion completa en vez de a un recurso especifico.
- Confundir `PUT` y `PATCH`.
- No actualizar la interfaz despues de eliminar o editar.

## Mini ejercicio

Crea botones para marcar una tarea como completada usando `PATCH` y para eliminarla usando `DELETE`.

## Preguntas de repaso

- Que diferencia practica hay entre `PUT` y `PATCH`?
- Por que la URL incluye un `id`?
- Que deberia hacer la UI despues de eliminar un dato?

## Siguiente tema

[[08 - Separar fetch en servicios]]

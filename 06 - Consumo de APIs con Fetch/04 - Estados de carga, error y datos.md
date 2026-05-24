# Estados de carga, error y datos

## Objetivo de aprendizaje

Manejar correctamente los estados `loading`, `error` y `data` al consumir una API.

## Tiempo estimado

10 minutos

## Lectura

Una peticion a una API no siempre termina de forma inmediata ni exitosa. Mientras esperamos la respuesta, la interfaz debe mostrar un estado de carga. Si la peticion falla, debe mostrar un error. Si funciona, debe mostrar los datos.

Este patron es esencial en aplicaciones reales. Una interfaz que no maneja carga puede parecer congelada. Una interfaz que no maneja errores puede fallar silenciosamente y confundir al usuario.

El flujo comun es: iniciar carga, limpiar error anterior, hacer peticion, guardar datos si todo sale bien, guardar error si falla y finalmente terminar la carga.

## Conceptos clave

- `loading` indica que la peticion esta en proceso.
- `error` guarda un mensaje cuando algo falla.
- `data` guarda los datos exitosos.
- `try/catch/finally` ayuda a controlar el flujo asincrono.

## Ejemplo practico en React + Vite

Archivo: `src/App.jsx`

```jsx
import { useEffect, useState } from "react";

function App() {
  const [usuarios, setUsuarios] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function cargarUsuarios() {
      try {
        setLoading(true);
        setError("");

        const respuesta = await fetch("https://jsonplaceholder.typicode.com/users");

        if (!respuesta.ok) {
          throw new Error("No se pudieron cargar los usuarios");
        }

        const datos = await respuesta.json();
        setUsuarios(datos);
      } catch (error) {
        setError(error.message);
      } finally {
        setLoading(false);
      }
    }

    cargarUsuarios();
  }, []);

  if (loading) return <p>Cargando usuarios...</p>;
  if (error) return <p>Error: {error}</p>;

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

El componente renderiza contenido diferente segun el estado actual. Primero muestra carga. Si hay error, muestra el mensaje. Si no hay carga ni error, muestra los datos.

## Errores comunes

- No apagar `loading` cuando ocurre un error.
- Mostrar datos antes de que existan.
- Usar mensajes de error poco claros.

## Mini ejercicio

Prueba una URL incorrecta y verifica que se muestre el mensaje de error.

## Preguntas de repaso

- Para que sirve `finally`?
- Por que conviene tener estado de carga?
- Que diferencia hay entre error de red y respuesta HTTP no exitosa?

## Siguiente tema

[[05 - Renderizar datos de una API]]

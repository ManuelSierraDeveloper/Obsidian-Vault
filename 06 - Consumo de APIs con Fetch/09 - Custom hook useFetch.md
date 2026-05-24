# Custom hook useFetch

## Objetivo de aprendizaje

Crear un custom hook `useFetch` para reutilizar la logica de carga, error y datos.

## Tiempo estimado

10 minutos

## Lectura

Cuando varios componentes cargan datos, se repite el mismo patron: estado de datos, estado de carga, estado de error y `useEffect`. Un custom hook puede encapsular esa logica.

`useFetch` no debe ser una solucion magica para todos los casos, pero es excelente para aprender como reutilizar logica asincrona. En aplicaciones profesionales, muchas veces se usan librerias especializadas como TanStack Query, pero entender `useFetch` ayuda a comprender la base.

## Conceptos clave

- Un custom hook reutiliza logica con hooks.
- `useFetch` puede devolver `data`, `loading` y `error`.
- La URL puede ser una dependencia del efecto.
- El componente decide como renderizar cada estado.

## Ejemplo practico en React + Vite

Archivo: `src/hooks/useFetch.jsx`

```jsx
import { useEffect, useState } from "react";

export function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function cargarDatos() {
      try {
        setLoading(true);
        setError("");

        const respuesta = await fetch(url);

        if (!respuesta.ok) {
          throw new Error("No se pudieron cargar los datos");
        }

        const datos = await respuesta.json();
        setData(datos);
      } catch (error) {
        setError(error.message);
      } finally {
        setLoading(false);
      }
    }

    cargarDatos();
  }, [url]);

  return { data, loading, error };
}
```

Archivo: `src/App.jsx`

```jsx
import { useFetch } from "./hooks/useFetch";

function App() {
  const { data: usuarios, loading, error } = useFetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  if (loading) return <p>Cargando...</p>;
  if (error) return <p>{error}</p>;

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

## Errores comunes

- Olvidar incluir `url` en dependencias.
- Asumir que `data` siempre es un array.
- Usar el mismo hook para casos que requieren configuraciones muy diferentes.

## Mini ejercicio

Usa `useFetch` para cargar posts y renderizar los primeros 10 titulos.

## Preguntas de repaso

- Que logica reutiliza `useFetch`?
- Por que `url` es dependencia?
- Que debe hacer el componente con `loading` y `error`?

## Siguiente tema

[[10 - Proyecto mini buscador con API]]

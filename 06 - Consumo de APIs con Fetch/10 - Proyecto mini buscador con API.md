# Proyecto mini buscador con API

## Objetivo de aprendizaje

Construir un mini buscador que consume una API y filtra resultados en React.

## Tiempo estimado

10 minutos

## Lectura

Este proyecto integra consumo de API, estado local, renderizado de listas y formularios controlados. Cargaremos usuarios desde una API publica y permitiremos buscarlos por nombre.

Aunque el filtrado se hara en el frontend, la estructura se parece a muchos buscadores reales: cargar datos, manejar estados y aplicar un criterio de busqueda.

## Codigo completo

Archivo: `src/App.jsx`

```jsx
import { useEffect, useState } from "react";

function App() {
  const [usuarios, setUsuarios] = useState([]);
  const [busqueda, setBusqueda] = useState("");
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function cargarUsuarios() {
      try {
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

  const usuariosFiltrados = usuarios.filter((usuario) =>
    usuario.name.toLowerCase().includes(busqueda.toLowerCase())
  );

  if (loading) return <p>Cargando usuarios...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <main>
      <h1>Buscador de usuarios</h1>

      <input
        value={busqueda}
        onChange={(event) => setBusqueda(event.target.value)}
        placeholder="Buscar por nombre"
      />

      <p>Resultados: {usuariosFiltrados.length}</p>

      <section>
        {usuariosFiltrados.map((usuario) => (
          <article key={usuario.id}>
            <h2>{usuario.name}</h2>
            <p>{usuario.email}</p>
            <p>{usuario.company.name}</p>
          </article>
        ))}
      </section>
    </main>
  );
}

export default App;
```

## Explicacion del codigo

La aplicacion carga usuarios una vez al montar. El input controla el estado `busqueda`. En cada render, `usuariosFiltrados` calcula que usuarios coinciden con el texto escrito. Luego se muestra la cantidad de resultados y las tarjetas correspondientes.

## Mejoras sugeridas

- Separar `UsuarioCard` en un componente.
- Crear un hook `useFetch`.
- Agregar estilos con CSS Modules.
- Mostrar un mensaje cuando no hay resultados.
- Buscar tambien por correo o empresa.

## Mini ejercicio final

Convierte este buscador en una version componentizada con:

- `Buscador.jsx`
- `UsuarioCard.jsx`
- `ListaUsuarios.jsx`
- `useFetch.jsx`

## Preguntas de repaso

- Que estados usa este proyecto?
- Donde ocurre la peticion a la API?
- Que parte filtra los datos?

## Siguiente tema

[[../99 - Glosario React|Glosario React]]

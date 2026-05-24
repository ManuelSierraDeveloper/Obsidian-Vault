# Componentizar la app

## Objetivo de aprendizaje

Separar la aplicacion de tareas en componentes mas pequenos.

## Tiempo estimado

10 minutos

## Lectura

Cuando una aplicacion crece, conviene separar responsabilidades. El formulario puede ser un componente, la lista otro y cada tarea otro. Esto hace que el codigo sea mas facil de leer y modificar.

## Estructura sugerida

```text
src/
  components/
    FormularioTarea.jsx
    ListaTareas.jsx
    TareaItem.jsx
  App.jsx
```

## Codigo

Archivo: `src/components/FormularioTarea.jsx`

```jsx
import { useState } from "react";

function FormularioTarea({ onAgregar }) {
  const [texto, setTexto] = useState("");

  function enviar(event) {
    event.preventDefault();
    if (texto.trim() === "") return;
    onAgregar(texto);
    setTexto("");
  }

  return (
    <form onSubmit={enviar}>
      <input value={texto} onChange={(event) => setTexto(event.target.value)} />
      <button>Agregar</button>
    </form>
  );
}

export default FormularioTarea;
```

Archivo: `src/components/ListaTareas.jsx`

```jsx
function ListaTareas({ tareas }) {
  return (
    <ul>
      {tareas.map((tarea) => (
        <li key={tarea.id}>{tarea.texto}</li>
      ))}
    </ul>
  );
}

export default ListaTareas;
```

Archivo: `src/App.jsx`

```jsx
import { useState } from "react";
import FormularioTarea from "./components/FormularioTarea";
import ListaTareas from "./components/ListaTareas";

function App() {
  const [tareas, setTareas] = useState([]);

  function agregarTarea(texto) {
    setTareas([...tareas, { id: Date.now(), texto, completada: false }]);
  }

  return (
    <main>
      <h1>Mis tareas</h1>
      <FormularioTarea onAgregar={agregarTarea} />
      <ListaTareas tareas={tareas} />
    </main>
  );
}

export default App;
```

## Mini ejercicio

Crea `TareaItem.jsx` y mueve cada `li` a ese componente.

## Siguiente tema

[[03 - Estado con useState]]

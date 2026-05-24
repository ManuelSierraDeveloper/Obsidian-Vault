# Contexto global con useContext

## Objetivo de aprendizaje

Compartir tareas y acciones usando Context para evitar pasar props por muchos niveles.

## Tiempo estimado

10 minutos

## Lectura

Si muchos componentes necesitan acceder a las tareas, pasar props puede volverse repetitivo. Context permite centralizar el acceso. Para este proyecto, crearemos un Provider que expone `tareas` y `dispatch`.

## Codigo

Archivo: `src/context/TareasContext.jsx`

```jsx
import { createContext, useContext, useReducer } from "react";

const TareasContext = createContext(null);

function reducer(tareas, action) {
  if (action.type === "agregar") {
    return [...tareas, { id: Date.now(), texto: action.texto, completada: false }];
  }

  if (action.type === "alternar") {
    return tareas.map((tarea) =>
      tarea.id === action.id ? { ...tarea, completada: !tarea.completada } : tarea
    );
  }

  return tareas;
}

export function TareasProvider({ children }) {
  const [tareas, dispatch] = useReducer(reducer, []);

  return (
    <TareasContext.Provider value={{ tareas, dispatch }}>
      {children}
    </TareasContext.Provider>
  );
}

export function useTareas() {
  return useContext(TareasContext);
}
```

Archivo: `src/App.jsx`

```jsx
import { TareasProvider } from "./context/TareasContext";
import PanelTareas from "./components/PanelTareas";

function App() {
  return (
    <TareasProvider>
      <PanelTareas />
    </TareasProvider>
  );
}

export default App;
```

## Mini ejercicio

Crea un componente `ResumenTareas` que lea el contexto y muestre el total de tareas.

## Siguiente tema

[[06 - Persistencia con localStorage]]

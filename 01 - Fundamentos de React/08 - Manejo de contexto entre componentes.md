# Manejo de contexto entre componentes

## Objetivo de aprendizaje

Entender cuando usar contexto en React para compartir datos entre varios componentes sin pasar props manualmente por muchos niveles.

## Tiempo estimado

10 minutos

## Lectura

En aplicaciones pequenas, pasar props suele ser suficiente. Pero cuando muchos componentes necesitan el mismo dato, pasar props por cada nivel puede volverse incomodo. Por ejemplo: tema visual, usuario autenticado, idioma, permisos o carrito de compras.

React Context permite crear un valor compartido que ciertos componentes pueden leer sin recibirlo directamente como prop. Esto no significa que debamos usar contexto para todo. Si el dato solo lo usan dos componentes cercanos, props es mas simple. Contexto conviene cuando el dato es global o usado por muchas partes.

Contexto suele trabajar con tres piezas: crear el contexto, proveer el valor y consumirlo con `useContext`.

## Conceptos clave

- Context evita pasar props por muchos niveles.
- Se usa para datos compartidos por varias partes de la app.
- Un Provider envuelve a los componentes que necesitan el dato.
- `useContext` permite leer el valor del contexto.

## Ejemplo practico en React + Vite

Archivo: `src/context/TemaContext.jsx`

```jsx
import { createContext, useContext, useState } from "react";

const TemaContext = createContext();

export function TemaProvider({ children }) {
  const [tema, setTema] = useState("claro");

  function alternarTema() {
    setTema((actual) => (actual === "claro" ? "oscuro" : "claro"));
  }

  return (
    <TemaContext.Provider value={{ tema, alternarTema }}>
      {children}
    </TemaContext.Provider>
  );
}

export function useTema() {
  return useContext(TemaContext);
}
```

Archivo: `src/App.jsx`

```jsx
import { TemaProvider, useTema } from "./context/TemaContext";

function Panel() {
  const { tema, alternarTema } = useTema();

  return (
    <section>
      <h1>Tema actual: {tema}</h1>
      <button onClick={alternarTema}>Cambiar tema</button>
    </section>
  );
}

function App() {
  return (
    <TemaProvider>
      <Panel />
    </TemaProvider>
  );
}

export default App;
```

## Explicacion del codigo

`TemaProvider` guarda el estado del tema y lo comparte mediante `TemaContext.Provider`. El componente `Panel` no recibe props, pero usa `useTema` para leer `tema` y `alternarTema`.

## Errores comunes

- Usar contexto para cualquier dato local.
- Crear un contexto enorme con datos no relacionados.
- Olvidar envolver los componentes con el Provider.
- Confundir Context con una base de datos o almacenamiento persistente.

## Mini ejercicio

Crea un contexto `UsuarioContext` con un usuario falso: nombre, rol y correo. Muestra esos datos desde un componente `Perfil`.

## Preguntas de repaso

- Que problema resuelve Context?
- Cuando no conviene usar Context?
- Que hace un Provider?

## Siguiente tema

[[../02 - Renderizado y Eventos/01 - Renderizado condicional|Renderizado condicional]]

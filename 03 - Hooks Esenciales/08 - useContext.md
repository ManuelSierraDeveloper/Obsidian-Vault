# useContext

## Objetivo de aprendizaje

Usar `useContext` para consumir valores compartidos por un Provider.

## Tiempo estimado

10 minutos

## Lectura

`useContext` permite leer un contexto creado con `createContext`. Es una forma de acceder a datos compartidos sin pasarlos como props en cada nivel.

Un buen uso de contexto es compartir configuracion general: usuario actual, tema, idioma o permisos. Un mal uso seria poner todo el estado de la aplicacion en un unico contexto gigante.

## Ejemplo practico en React + Vite

Archivo: `src/context/UsuarioContext.jsx`

```jsx
import { createContext, useContext } from "react";

const UsuarioContext = createContext(null);

export function UsuarioProvider({ children }) {
  const usuario = {
    nombre: "Profesora Elena",
    rol: "Docente",
  };

  return (
    <UsuarioContext.Provider value={usuario}>
      {children}
    </UsuarioContext.Provider>
  );
}

export function useUsuario() {
  return useContext(UsuarioContext);
}
```

Archivo: `src/components/Perfil.jsx`

```jsx
import { useUsuario } from "../context/UsuarioContext";

function Perfil() {
  const usuario = useUsuario();

  return (
    <article>
      <h2>{usuario.nombre}</h2>
      <p>{usuario.rol}</p>
    </article>
  );
}

export default Perfil;
```

## Errores comunes

- Consumir un contexto fuera de su Provider.
- Crear demasiados contextos sin criterio.
- Guardar datos que cambian constantemente en contexto sin pensar en renders.

## Mini ejercicio

Crea un `IdiomaContext` con valores `es` e `en`, y muestra textos diferentes segun el idioma.

## Siguiente tema

[[09 - Custom Hooks]]

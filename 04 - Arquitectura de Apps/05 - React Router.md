# React Router

## Objetivo de aprendizaje

Entender como crear navegacion entre paginas en una aplicacion React.

## Tiempo estimado

10 minutos

## Lectura

React no incluye enrutamiento por defecto. Para crear paginas como `/`, `/cursos` o `/perfil`, una opcion comun es React Router.

Una ruta asocia una URL con un componente. Esto permite que una SPA tenga navegacion sin recargar completamente la pagina.

## Instalacion

```bash
npm install react-router-dom
```

## Ejemplo practico

```jsx
import { BrowserRouter, Link, Route, Routes } from "react-router-dom";

function Inicio() {
  return <h1>Inicio</h1>;
}

function Cursos() {
  return <h1>Cursos</h1>;
}

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Inicio</Link>
        <Link to="/cursos">Cursos</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Inicio />} />
        <Route path="/cursos" element={<Cursos />} />
      </Routes>
    </BrowserRouter>
  );
}

export default App;
```

## Errores comunes

- Usar etiquetas `a` en vez de `Link` para navegacion interna.
- Olvidar envolver con `BrowserRouter`.
- Crear rutas antes de tener una estructura clara de paginas.

## Mini ejercicio

Crea tres paginas: Inicio, Estudiantes y Acerca de.

## Siguiente tema

[[06 - Separacion de logica y UI]]

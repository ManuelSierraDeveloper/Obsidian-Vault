# Estructura de carpetas en Vite

## Objetivo de aprendizaje

Organizar un proyecto React con Vite de forma clara y mantenible.

## Tiempo estimado

10 minutos

## Lectura

Una aplicacion React puede empezar con pocos archivos, pero rapidamente aparecen componentes, hooks, contextos, estilos y utilidades. Una buena estructura evita que `App.jsx` se convierta en un archivo enorme.

No existe una unica estructura correcta. Lo importante es que sea consistente, facil de navegar y proporcional al tamano del proyecto. Para proyectos de aprendizaje conviene separar por tipo de archivo: `components`, `hooks`, `context`, `pages` y `styles`.

## Estructura recomendada

```text
src/
  components/
    Navbar.jsx
    Tarjeta.jsx
  context/
    TemaContext.jsx
  hooks/
    useLocalStorage.jsx
  pages/
    Inicio.jsx
    Cursos.jsx
  styles/
    global.css
  App.jsx
  main.jsx
```

## Ejemplo practico

Archivo: `src/components/Titulo.jsx`

```jsx
function Titulo({ children }) {
  return <h1>{children}</h1>;
}

export default Titulo;
```

Archivo: `src/pages/Inicio.jsx`

```jsx
import Titulo from "../components/Titulo";

function Inicio() {
  return (
    <section>
      <Titulo>Inicio</Titulo>
      <p>Bienvenido a la aplicacion.</p>
    </section>
  );
}

export default Inicio;
```

## Errores comunes

- Crear carpetas demasiado complejas para una app pequena.
- Mezclar componentes reutilizables con paginas completas sin criterio.
- Dejar toda la logica en `App.jsx`.

## Mini ejercicio

Reorganiza un proyecto Vite pequeno usando `components`, `pages`, `hooks` y `context`.

## Siguiente tema

[[02 - Composicion de componentes]]

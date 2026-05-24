# Manejo de estilos

## Objetivo de aprendizaje

Aplicar estilos en React usando CSS global y clases con `className`.

## Tiempo estimado

10 minutos

## Lectura

En React puedes usar CSS normal. Vite permite importar archivos CSS desde `main.jsx`, `App.jsx` o componentes especificos. Para estilos generales conviene tener un archivo global. Para estilos de componentes, conviene separar por componente o usar CSS Modules.

En JSX se usa `className` en lugar de `class`. Tambien existen estilos en linea, pero no deben reemplazar CSS para todos los casos.

## Ejemplo practico

Archivo: `src/styles/global.css`

```css
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f5f5;
}

.tarjeta {
  padding: 1rem;
  border-radius: 12px;
  background: white;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}
```

Archivo: `src/App.jsx`

```jsx
import "./styles/global.css";

function App() {
  return (
    <main className="tarjeta">
      <h1>React con estilos</h1>
      <p>Este componente usa CSS global.</p>
    </main>
  );
}

export default App;
```

## Errores comunes

- Usar `class` en JSX.
- Poner todos los estilos en linea.
- No definir una convencion para nombres de clases.

## Mini ejercicio

Crea estilos para una tarjeta de estudiante con nombre, programa y semestre.

## Siguiente tema

[[04 - CSS Modules]]

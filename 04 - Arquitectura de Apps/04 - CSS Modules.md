# CSS Modules

## Objetivo de aprendizaje

Usar CSS Modules para aislar estilos por componente.

## Tiempo estimado

10 minutos

## Lectura

CSS global es simple, pero puede causar choques de nombres. CSS Modules permite escribir clases locales para un componente. En Vite, basta crear un archivo con extension `.module.css`.

Cuando importas un modulo CSS, recibes un objeto con nombres de clases. Esto reduce conflictos y facilita mantener estilos por componente.

## Ejemplo practico

Archivo: `src/components/Tarjeta.module.css`

```css
.contenedor {
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 1rem;
}

.titulo {
  color: #1f2937;
}
```

Archivo: `src/components/Tarjeta.jsx`

```jsx
import styles from "./Tarjeta.module.css";

function Tarjeta({ titulo, children }) {
  return (
    <article className={styles.contenedor}>
      <h2 className={styles.titulo}>{titulo}</h2>
      {children}
    </article>
  );
}

export default Tarjeta;
```

## Errores comunes

- Intentar usar `className="contenedor"` en vez de `styles.contenedor`.
- Mezclar demasiados estilos globales y locales sin criterio.
- Crear CSS Modules para estilos que realmente son globales.

## Mini ejercicio

Crea `Boton.module.css` y un componente `Boton.jsx` con variantes visuales.

## Siguiente tema

[[05 - React Router]]

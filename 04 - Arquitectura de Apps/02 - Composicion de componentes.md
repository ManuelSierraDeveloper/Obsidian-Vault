# Composicion de componentes

## Objetivo de aprendizaje

Construir interfaces flexibles combinando componentes pequenos.

## Tiempo estimado

10 minutos

## Lectura

La composicion consiste en crear componentes que trabajan juntos. En React es preferible componer antes que crear componentes gigantes con demasiadas opciones internas.

Un patron comun es usar `children`. Esto permite que un componente actue como contenedor y reciba contenido desde afuera.

## Ejemplo practico

```jsx
function Panel({ titulo, children }) {
  return (
    <section>
      <h2>{titulo}</h2>
      <div>{children}</div>
    </section>
  );
}

function App() {
  return (
    <main>
      <Panel titulo="Curso de React">
        <p>Aprenderas componentes, hooks y contexto.</p>
        <button>Comenzar</button>
      </Panel>
    </main>
  );
}

export default App;
```

## Explicacion del codigo

`Panel` no necesita saber exactamente que contenido tendra. Recibe `children` y lo muestra dentro. Esto hace que el componente sea reutilizable.

## Errores comunes

- Crear componentes muy especificos que no se pueden reutilizar.
- Pasar demasiadas props en vez de usar composicion.
- Usar `children` cuando el contenido deberia ser una prop simple.

## Mini ejercicio

Crea un componente `Layout` con `header`, `main` y `footer`, usando `children` para el contenido principal.

## Siguiente tema

[[03 - Manejo de estilos]]

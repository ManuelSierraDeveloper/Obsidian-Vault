# Que es React y por que usarlo

## Objetivo de aprendizaje

Comprender que problema resuelve React, como piensa React una interfaz y por que se usa para construir aplicaciones web modernas.

## Tiempo estimado

10 minutos

## Lectura

React es una biblioteca de JavaScript para construir interfaces de usuario. Su idea central es dividir una pantalla en piezas pequenas llamadas componentes. Cada componente representa una parte de la interfaz: un boton, una tarjeta, una lista, un formulario o incluso una pagina completa.

Antes de React, muchas aplicaciones web se construian modificando manualmente el DOM con JavaScript. Eso funciona para ejemplos pequenos, pero se vuelve dificil cuando la interfaz depende de muchos datos: usuarios, formularios, filtros, listas, mensajes, errores y estados de carga.

React propone otro enfoque: en lugar de decirle al navegador paso a paso como cambiar la pantalla, describimos como deberia verse la interfaz para un estado determinado. Cuando el estado cambia, React calcula que partes deben actualizarse.

La mentalidad principal es esta: UI = funcion del estado. Si los datos cambian, la interfaz se vuelve a calcular. No tenemos que manipular cada elemento manualmente.

## Conceptos clave

- React construye interfaces con componentes.
- Un componente puede recibir datos y devolver JSX.
- El estado representa datos que cambian con el tiempo.
- React actualiza la vista cuando cambia el estado.
- Vite permite crear proyectos React rapidos y sencillos.

## Ejemplo practico en React + Vite

Archivo: `src/App.jsx`

```jsx
function App() {
  const nombre = "Ana";

  return (
    <main>
      <h1>Hola, {nombre}</h1>
      <p>Esta interfaz fue creada con React.</p>
    </main>
  );
}

export default App;
```

## Explicacion del codigo

`App` es un componente. En React, un componente normalmente es una funcion que retorna JSX. JSX parece HTML, pero en realidad es una sintaxis especial que JavaScript transforma en instrucciones para React.

La expresion `{nombre}` permite insertar un valor de JavaScript dentro del JSX. Si el valor cambia, la parte visible tambien podria cambiar.

## Errores comunes

- Pensar que React es un framework completo. React se enfoca en la interfaz.
- Intentar manipular el DOM directamente con `document.querySelector` sin necesidad.
- Crear componentes demasiado grandes desde el inicio.

## Mini ejercicio

Cambia el valor de `nombre` por tu nombre y agrega un segundo parrafo que diga que tema quieres aprender primero.

## Preguntas de repaso

- Que es un componente?
- Que significa que la UI dependa del estado?
- Por que React ayuda cuando una interfaz crece?

## Siguiente tema

[[02 - Crear proyecto con Vite y JSX]]

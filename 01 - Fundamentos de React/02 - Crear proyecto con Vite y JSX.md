# Crear proyecto con Vite y JSX

## Objetivo de aprendizaje

Crear un proyecto React con Vite, reconocer sus carpetas principales y entender donde escribir codigo JSX.

## Tiempo estimado

10 minutos

## Lectura

Vite es una herramienta moderna para crear proyectos frontend. Con React, Vite ofrece un entorno de desarrollo rapido: levanta un servidor local, actualiza la pagina cuando guardamos cambios y prepara el proyecto para produccion.

Un proyecto React con Vite suele tener una carpeta `src`, donde vive el codigo principal de la aplicacion. El archivo mas importante para empezar es `src/App.jsx`, porque ahi se define el componente principal que se muestra en pantalla.

Tambien encontraras `src/main.jsx`. Ese archivo conecta React con el HTML real del navegador. Normalmente no se modifica mucho al inicio, pero es importante saber que es el punto de entrada.

## Crear el proyecto

```bash
npm create vite@latest aprendiendo-react-app -- --template react
cd aprendiendo-react-app
npm install
npm run dev
```

## Estructura inicial

```text
aprendiendo-react-app/
  index.html
  package.json
  src/
    main.jsx
    App.jsx
    App.css
```

## Ejemplo practico en React + Vite

Archivo: `src/App.jsx`

```jsx
function App() {
  return (
    <section>
      <h1>Mi primer proyecto con Vite</h1>
      <p>Estoy aprendiendo React usando archivos JSX.</p>
    </section>
  );
}

export default App;
```

## Explicacion del codigo

El componente `App` devuelve una seccion con un titulo y un parrafo. `export default App` permite que otros archivos importen este componente. Vite se encarga de recargar el navegador cuando guardas cambios.

## Errores comunes

- Crear el proyecto pero no ejecutar `npm install`.
- Escribir codigo fuera de `src` esperando que React lo use automaticamente.
- Borrar `main.jsx` sin entender que conecta React con `index.html`.

## Mini ejercicio

Crea una carpeta `src/components` y dentro un archivo `Saludo.jsx`. Por ahora solo dejalo creado; lo usaremos en el siguiente tema.

## Preguntas de repaso

- Para que sirve Vite?
- Cual es la diferencia entre `main.jsx` y `App.jsx`?
- Donde se suelen guardar los componentes?

## Siguiente tema

[[03 - Componentes en React]]

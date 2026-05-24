# Componentes en React

## Objetivo de aprendizaje

Crear componentes propios, importarlos y componer una interfaz a partir de piezas reutilizables.

## Tiempo estimado

10 minutos

## Lectura

Un componente es una unidad reutilizable de interfaz. En vez de construir toda la pantalla dentro de `App.jsx`, podemos separar partes en archivos independientes. Esto mejora la lectura, facilita las pruebas y permite reutilizar piezas.

Un componente React normalmente empieza con mayuscula. Esto ayuda a React a diferenciar entre etiquetas HTML (`div`, `p`, `button`) y componentes personalizados (`Saludo`, `Perfil`, `Tarjeta`).

La composicion es una de las ideas mas importantes de React: una aplicacion grande se construye combinando componentes pequenos.

## Conceptos clave

- Los componentes son funciones que retornan JSX.
- Los nombres de componentes deben empezar con mayuscula.
- Un componente puede importar y usar otros componentes.
- Separar componentes ayuda a mantener el codigo ordenado.

## Ejemplo practico en React + Vite

Archivo: `src/components/Saludo.jsx`

```jsx
function Saludo() {
  return <h2>Bienvenido al curso de React</h2>;
}

export default Saludo;
```

Archivo: `src/App.jsx`

```jsx
import Saludo from "./components/Saludo";

function App() {
  return (
    <main>
      <h1>React con Vite</h1>
      <Saludo />
    </main>
  );
}

export default App;
```

## Explicacion del codigo

`Saludo` es un componente independiente. En `App.jsx` lo importamos y lo usamos como si fuera una etiqueta HTML personalizada. La linea `<Saludo />` inserta el resultado de ese componente dentro de `App`.

## Errores comunes

- Llamar un componente con minuscula, por ejemplo `saludo`.
- Olvidar exportar el componente.
- Importar con una ruta incorrecta.
- Crear componentes que hacen demasiadas cosas.

## Mini ejercicio

Crea un componente `Curso.jsx` que muestre el nombre del curso y una lista de tres temas que quieres estudiar.

## Preguntas de repaso

- Por que los componentes empiezan con mayuscula?
- Que ventaja tiene separar una pantalla en componentes?
- Que significa componer componentes?

## Siguiente tema

[[04 - JSX en profundidad]]

# Props

## Objetivo de aprendizaje

Usar props para enviar datos desde un componente padre hacia un componente hijo.

## Tiempo estimado

10 minutos

## Lectura

Las props son datos que un componente recibe desde otro componente. Funcionan como parametros de una funcion. Si un componente debe ser reutilizable, no conviene escribir todos sus datos de forma fija. En su lugar, recibe props y cambia su contenido segun esos valores.

Las props fluyen de arriba hacia abajo: del componente padre al componente hijo. Esto hace que el flujo de datos sea predecible. Un hijo no debe modificar directamente las props que recibe; si necesita cambiar algo, debe avisar al padre mediante una funcion.

## Conceptos clave

- Las props permiten reutilizar componentes.
- Se pasan como atributos JSX.
- Se reciben como parametro de la funcion componente.
- Las props son de solo lectura para el hijo.

## Ejemplo practico en React + Vite

Archivo: `src/components/TarjetaCurso.jsx`

```jsx
function TarjetaCurso({ titulo, descripcion, duracion }) {
  return (
    <article>
      <h2>{titulo}</h2>
      <p>{descripcion}</p>
      <small>Duracion: {duracion}</small>
    </article>
  );
}

export default TarjetaCurso;
```

Archivo: `src/App.jsx`

```jsx
import TarjetaCurso from "./components/TarjetaCurso";

function App() {
  return (
    <main>
      <TarjetaCurso
        titulo="React con Vite"
        descripcion="Curso introductorio para crear interfaces modernas."
        duracion="4 semanas"
      />
      <TarjetaCurso
        titulo="JavaScript moderno"
        descripcion="Fundamentos necesarios antes de profundizar en React."
        duracion="3 semanas"
      />
    </main>
  );
}

export default App;
```

## Explicacion del codigo

`TarjetaCurso` no tiene datos fijos. Recibe `titulo`, `descripcion` y `duracion`. Por eso se puede usar varias veces con informacion diferente.

## Errores comunes

- Intentar cambiar una prop dentro del componente hijo.
- Pasar demasiadas props sin organizar el componente.
- Confundir props con estado.

## Mini ejercicio

Crea un componente `Estudiante` que reciba `nombre`, `codigo` y `semestre`. Muestra tres estudiantes diferentes desde `App.jsx`.

## Preguntas de repaso

- Que problema resuelven las props?
- En que direccion viajan las props?
- Por que un hijo no debe modificar props directamente?

## Siguiente tema

[[06 - Estado con useState]]

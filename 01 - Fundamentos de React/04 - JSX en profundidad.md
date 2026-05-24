# JSX en profundidad

## Objetivo de aprendizaje

Entender las reglas principales de JSX y como mezclar marcado visual con expresiones JavaScript.

## Tiempo estimado

10 minutos

## Lectura

JSX es una sintaxis que permite escribir estructuras parecidas a HTML dentro de JavaScript. Aunque se parece a HTML, no es exactamente igual. JSX se transforma en llamadas de JavaScript que React entiende.

Una regla importante es que un componente debe retornar un solo elemento padre. Si necesitas devolver varios elementos sin agregar un `div`, puedes usar un fragmento: `<>...</>`.

Otra regla es que las expresiones JavaScript se escriben entre llaves. Puedes insertar variables, operaciones, llamadas a funciones y expresiones ternarias. No puedes escribir directamente sentencias como `if` o `for` dentro del JSX, pero si puedes preparar valores antes del `return`.

## Conceptos clave

- JSX no es HTML puro.
- Se usa `className` en lugar de `class`.
- Se usa `htmlFor` en lugar de `for` en labels.
- Las expresiones JavaScript van entre `{}`.
- El componente debe retornar un unico nodo raiz.

## Ejemplo practico en React + Vite

Archivo: `src/App.jsx`

```jsx
function App() {
  const estudiante = "Laura";
  const temas = ["Componentes", "Props", "Hooks"];
  const activo = true;

  return (
    <main className="contenedor">
      <h1>Hola, {estudiante.toUpperCase()}</h1>
      <p>{activo ? "Curso activo" : "Curso inactivo"}</p>

      <ul>
        {temas.map((tema) => (
          <li key={tema}>{tema}</li>
        ))}
      </ul>
    </main>
  );
}

export default App;
```

## Explicacion del codigo

El array `temas` se transforma en una lista de elementos `li` usando `map`. Cada elemento necesita una propiedad `key` para que React pueda identificarlo correctamente. La expresion ternaria muestra un texto diferente segun el valor de `activo`.

## Errores comunes

- Usar `class` en vez de `className`.
- Retornar dos elementos hermanos sin fragmento.
- Olvidar `key` al renderizar listas.
- Intentar escribir un `if` completo dentro del JSX.

## Mini ejercicio

Crea un array de estudiantes y muestralo en una lista. Agrega un mensaje que diga cuantos estudiantes hay usando `{estudiantes.length}`.

## Preguntas de repaso

- Que diferencia hay entre JSX y HTML?
- Para que sirven las llaves `{}`?
- Por que se usa `key` en listas?

## Siguiente tema

[[05 - Props]]

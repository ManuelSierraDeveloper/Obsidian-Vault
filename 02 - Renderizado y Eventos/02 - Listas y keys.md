# Listas y keys

## Objetivo de aprendizaje

Renderizar arrays de datos y usar `key` correctamente.

## Tiempo estimado

10 minutos

## Lectura

Muchas interfaces son listas: estudiantes, productos, tareas, mensajes o cursos. En React, un array se transforma en elementos JSX usando `map`.

La propiedad `key` ayuda a React a identificar cada elemento. Debe ser estable y unica dentro de la lista. Usar el indice del array como `key` puede causar problemas si la lista se reordena, se filtra o se eliminan elementos.

## Ejemplo practico en React + Vite

```jsx
function App() {
  const cursos = [
    { id: 1, nombre: "React", creditos: 3 },
    { id: 2, nombre: "Bases de Datos", creditos: 4 },
    { id: 3, nombre: "Algoritmos", creditos: 4 },
  ];

  return (
    <main>
      <h1>Cursos</h1>
      <ul>
        {cursos.map((curso) => (
          <li key={curso.id}>{curso.nombre} - {curso.creditos} creditos</li>
        ))}
      </ul>
    </main>
  );
}

export default App;
```

## Errores comunes

- Olvidar la propiedad `key`.
- Usar `index` como key en listas dinamicas.
- Poner `key` dentro del componente hijo en vez del elemento creado por `map`.

## Mini ejercicio

Crea una lista de estudiantes con `id`, `nombre` y `promedio`.

## Siguiente tema

[[03 - Eventos en React]]

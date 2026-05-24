# Organizacion de componentes reutilizables

## Objetivo de aprendizaje

Diferenciar componentes reutilizables de componentes especificos de una pagina.

## Tiempo estimado

10 minutos

## Lectura

No todos los componentes tienen el mismo nivel de reutilizacion. Un `Boton`, `Modal` o `Tarjeta` puede usarse en muchas partes. En cambio, `ListaEstudiantesInscritos` puede pertenecer a una pagina especifica.

Separar componentes reutilizables ayuda a encontrarlos y evita dependencias innecesarias. Una regla util es preguntar: este componente podria usarse en otra pagina sin traer demasiada logica?

## Estructura sugerida

```text
src/
  components/
    ui/
      Boton.jsx
      Tarjeta.jsx
    layout/
      Navbar.jsx
      Footer.jsx
  pages/
    Cursos/
      Cursos.jsx
      ListaCursos.jsx
```

## Ejemplo practico

```jsx
function Boton({ variante = "primario", children, ...props }) {
  return (
    <button className={`boton boton-${variante}`} {...props}>
      {children}
    </button>
  );
}

export default Boton;
```

## Errores comunes

- Llamar reutilizable a un componente lleno de reglas de negocio.
- Crear demasiadas variantes antes de necesitarlas.
- Mezclar componentes visuales con llamadas a APIs.

## Mini ejercicio

Clasifica tus componentes actuales en `ui`, `layout` y `pages`.

## Siguiente tema

[[../05 - Proyecto Practico/01 - Mini app de tareas|Mini app de tareas]]

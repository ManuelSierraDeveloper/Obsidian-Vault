# useMemo

## Objetivo de aprendizaje

Entender como `useMemo` memoriza calculos costosos y cuando realmente conviene usarlo.

## Tiempo estimado

10 minutos

## Lectura

`useMemo` permite guardar el resultado de un calculo y recalcularlo solo cuando cambian sus dependencias. Su objetivo principal es optimizar calculos costosos, no ordenar el codigo.

No se debe usar `useMemo` automaticamente en todos los calculos. En muchos casos, calcular directamente es mas simple y suficientemente rapido. Usarlo sin necesidad puede hacer el codigo mas dificil de leer.

## Ejemplo practico en React + Vite

```jsx
import { useMemo, useState } from "react";

const estudiantes = [
  { id: 1, nombre: "Ana", nota: 4.5 },
  { id: 2, nombre: "Luis", nota: 3.2 },
  { id: 3, nombre: "Marta", nota: 4.8 },
];

function App() {
  const [busqueda, setBusqueda] = useState("");

  const filtrados = useMemo(() => {
    return estudiantes.filter((estudiante) =>
      estudiante.nombre.toLowerCase().includes(busqueda.toLowerCase())
    );
  }, [busqueda]);

  return (
    <main>
      <input value={busqueda} onChange={(event) => setBusqueda(event.target.value)} />
      <ul>
        {filtrados.map((estudiante) => (
          <li key={estudiante.id}>{estudiante.nombre}: {estudiante.nota}</li>
        ))}
      </ul>
    </main>
  );
}

export default App;
```

## Errores comunes

- Usar `useMemo` para calculos triviales.
- Olvidar dependencias.
- Pensar que `useMemo` garantiza rendimiento siempre.

## Mini ejercicio

Crea una lista de productos y usa `useMemo` para calcular el total solo cuando cambie el carrito.

## Siguiente tema

[[07 - useCallback]]

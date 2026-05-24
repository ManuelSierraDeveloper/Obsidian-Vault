# Guia de estudio: React con Vite y JSX

## Proposito

Este vault de Obsidian esta pensado como una ruta de aprendizaje progresiva para estudiar React usando Vite y archivos `.jsx`. La idea es leer un tema por sesion, ejecutar el codigo y despues resolver un mini ejercicio.

## Como usar estas notas

1. Abre esta carpeta en Obsidian.
2. Lee los temas en orden.
3. Copia los ejemplos dentro de un proyecto Vite.
4. Modifica el codigo antes de pasar al siguiente tema.
5. Usa las preguntas de repaso como autoevaluacion.

## Crear el proyecto base

```bash
npm create vite@latest aprendiendo-react-app -- --template react
cd aprendiendo-react-app
npm install
npm run dev
```

En este curso usaremos archivos con extension `.jsx`, por ejemplo:

```text
src/App.jsx
src/components/Tarjeta.jsx
src/context/TemaContext.jsx
```

## Ruta recomendada

- [[01 - Fundamentos de React/01 - Que es React y por que usarlo|Que es React y por que usarlo]]
- [[01 - Fundamentos de React/02 - Crear proyecto con Vite y JSX|Crear proyecto con Vite y JSX]]
- [[01 - Fundamentos de React/03 - Componentes en React|Componentes en React]]
- [[01 - Fundamentos de React/04 - JSX en profundidad|JSX en profundidad]]
- [[01 - Fundamentos de React/05 - Props|Props]]
- [[01 - Fundamentos de React/06 - Estado con useState|Estado con useState]]
- [[01 - Fundamentos de React/07 - Comunicacion entre componentes|Comunicacion entre componentes]]
- [[01 - Fundamentos de React/08 - Manejo de contexto entre componentes|Manejo de contexto entre componentes]]
- [[03 - Hooks Esenciales/01 - Introduccion a los Hooks|Introduccion a los Hooks]]
- [[05 - Proyecto Practico/01 - Mini app de tareas|Mini app de tareas]]
- [[06 - Consumo de APIs con Fetch/01 - Que es una API y que es fetch|Que es una API y que es fetch]]

## Resultado esperado

Al terminar, deberias poder crear componentes reutilizables, manejar estado local, comunicar componentes, usar contexto, aplicar hooks esenciales, organizar una aplicacion React con Vite y consumir APIs externas usando `fetch`.

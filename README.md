# Ejercicio CRUD TodoList con Vue.js

Aplicación de lista de tareas (TodoList) desarrollada con **Vue 3 + Vite**, basada en el
ejercicio del libro de **Joran Quinten** (página 13).

## Funcionalidad (CRUD completo)

- **Crear** nuevas tareas desde el formulario.
- **Leer / listar** todas las tareas, con contador de pendientes y completadas.
- **Actualizar**:
  - Marcar / desmarcar una tarea como completada (checkbox).
  - Editar el texto de una tarea (botón *Editar* o doble clic).
- **Eliminar** tareas.
- **Persistencia** en `localStorage`: las tareas se conservan al recargar la página.

## Requisitos

- Node.js `^20.19.0` o `>=22.12.0`

## Instalación y ejecución

```bash
# Instalar dependencias
npm install

# Levantar el servidor de desarrollo
npm run dev

# Compilar para producción
npm run build
```

Luego abre la URL que muestra la terminal (por defecto http://localhost:5173).

## Estructura del proyecto

```
src/
├── App.vue                # Componente raíz: estado y lógica CRUD
├── main.js                # Punto de entrada
├── assets/
│   └── main.css           # Estilos globales
└── components/
    ├── TodoForm.vue       # Formulario para agregar tareas
    └── TodoItem.vue       # Tarea individual (completar, editar, eliminar)
```

## Tecnologías

- [Vue 3](https://vuejs.org/) (Composition API con `<script setup>`)
- [Vite](https://vite.dev/)

<script setup>
import { ref, computed, watch, onMounted } from 'vue'
import TodoForm from '@/components/TodoForm.vue'
import TodoItem from '@/components/TodoItem.vue'

const STORAGE_KEY = 'todolist-quinten'

// Estado reactivo: lista de tareas
const todos = ref([])

// Cargar las tareas guardadas al iniciar (persistencia con localStorage)
onMounted(() => {
  const guardadas = localStorage.getItem(STORAGE_KEY)
  if (guardadas) {
    todos.value = JSON.parse(guardadas)
  }
})

// Guardar automáticamente cada vez que cambie la lista
watch(
  todos,
  (valor) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(valor))
  },
  { deep: true }
)

// CREATE - agregar una nueva tarea
const agregarTodo = (texto) => {
  todos.value.push({
    id: Date.now(),
    texto,
    completada: false
  })
}

// UPDATE - marcar/desmarcar como completada
const alternarTodo = (id) => {
  const todo = todos.value.find((t) => t.id === id)
  if (todo) {
    todo.completada = !todo.completada
  }
}

// UPDATE - editar el texto de una tarea
const editarTodo = (id, nuevoTexto) => {
  const todo = todos.value.find((t) => t.id === id)
  if (todo) {
    todo.texto = nuevoTexto
  }
}

// DELETE - eliminar una tarea
const eliminarTodo = (id) => {
  todos.value = todos.value.filter((t) => t.id !== id)
}

// Contadores para el resumen
const pendientes = computed(() => todos.value.filter((t) => !t.completada).length)
const completadas = computed(() => todos.value.filter((t) => t.completada).length)
</script>

<template>
  <main class="app">
    <h1>📝 Mi lista de tareas</h1>
    <p class="subtitulo">Ejercicio CRUD con Vue.js — libro de Joran Quinten</p>

    <TodoForm @agregar="agregarTodo" />

    <ul class="lista" v-if="todos.length">
      <TodoItem
        v-for="todo in todos"
        :key="todo.id"
        :todo="todo"
        @alternar="alternarTodo"
        @editar="editarTodo"
        @eliminar="eliminarTodo"
      />
    </ul>

    <p v-else class="vacio">No hay tareas todavía. ¡Agrega la primera! 👆</p>

    <footer class="resumen" v-if="todos.length">
      <span>Pendientes: <strong>{{ pendientes }}</strong></span>
      <span>Completadas: <strong>{{ completadas }}</strong></span>
      <span>Total: <strong>{{ todos.length }}</strong></span>
    </footer>
  </main>
</template>

<style scoped>
.app {
  max-width: 560px;
  margin: 2rem auto;
  padding: 0 1rem;
}
h1 {
  text-align: center;
  margin-bottom: 0.25rem;
}
.subtitulo {
  text-align: center;
  color: #777;
  margin-top: 0;
  margin-bottom: 1.5rem;
  font-size: 0.9rem;
}
.lista {
  list-style: none;
  padding: 0;
  margin: 1.5rem 0;
}
.vacio {
  text-align: center;
  color: #999;
  margin: 2rem 0;
}
.resumen {
  display: flex;
  justify-content: space-around;
  border-top: 1px solid #e0e0e0;
  padding-top: 1rem;
  color: #555;
  font-size: 0.95rem;
}
</style>

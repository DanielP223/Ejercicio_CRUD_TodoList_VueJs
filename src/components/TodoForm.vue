<script setup>
import { ref } from 'vue'

const emit = defineEmits(['agregar'])

const nuevoTexto = ref('')

const enviar = () => {
  const texto = nuevoTexto.value.trim()
  if (!texto) return // validación: no permitir tareas vacías
  emit('agregar', texto)
  nuevoTexto.value = '' // limpiar el campo
}
</script>

<template>
  <form class="form" @submit.prevent="enviar">
    <input
      v-model="nuevoTexto"
      type="text"
      placeholder="¿Qué necesitas hacer?"
      aria-label="Nueva tarea"
    />
    <button type="submit">Agregar</button>
  </form>
</template>

<style scoped>
.form {
  display: flex;
  gap: 0.5rem;
}
input {
  flex: 1;
  padding: 0.6rem 0.8rem;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 1rem;
}
input:focus {
  border-color: #42b883;
  outline: none;
}
button {
  padding: 0.6rem 1.2rem;
  background-color: #42b883;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1rem;
}
button:hover {
  background-color: #369d6e;
}
</style>

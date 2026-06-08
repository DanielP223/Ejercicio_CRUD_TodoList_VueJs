<script setup>
import { ref, nextTick } from 'vue'

const props = defineProps({
  todo: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['alternar', 'editar', 'eliminar'])

// Estado de edición en línea
const editando = ref(false)
const textoEditado = ref('')
const inputRef = ref(null)

const iniciarEdicion = async () => {
  editando.value = true
  textoEditado.value = props.todo.texto
  await nextTick()
  inputRef.value?.focus()
}

const guardarEdicion = () => {
  const texto = textoEditado.value.trim()
  if (texto) {
    emit('editar', props.todo.id, texto)
  }
  editando.value = false
}

const cancelarEdicion = () => {
  editando.value = false
}
</script>

<template>
  <li class="item" :class="{ completada: todo.completada }">
    <input
      type="checkbox"
      :checked="todo.completada"
      @change="emit('alternar', todo.id)"
    />

    <!-- Modo vista -->
    <span v-if="!editando" class="texto" @dblclick="iniciarEdicion">
      {{ todo.texto }}
    </span>

    <!-- Modo edición -->
    <input
      v-else
      ref="inputRef"
      v-model="textoEditado"
      class="editor"
      type="text"
      @keyup.enter="guardarEdicion"
      @keyup.esc="cancelarEdicion"
      @blur="guardarEdicion"
    />

    <div class="acciones">
      <button v-if="!editando" class="btn editar" @click="iniciarEdicion">Editar</button>
      <button v-else class="btn guardar" @click="guardarEdicion">Guardar</button>
      <button class="btn eliminar" @click="emit('eliminar', todo.id)">Eliminar</button>
    </div>
  </li>
</template>

<style scoped>
.item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.7rem 0.5rem;
  border-bottom: 1px solid #eee;
}
.texto {
  flex: 1;
  cursor: pointer;
}
.completada .texto {
  text-decoration: line-through;
  color: #aaa;
}
.editor {
  flex: 1;
  padding: 0.4rem;
  border: 1px solid #42b883;
  border-radius: 4px;
  font-size: 1rem;
}
.acciones {
  display: flex;
  gap: 0.4rem;
}
.btn {
  border: none;
  border-radius: 4px;
  padding: 0.35rem 0.7rem;
  cursor: pointer;
  font-size: 0.85rem;
  color: white;
}
.editar {
  background-color: #4a90d9;
}
.editar:hover {
  background-color: #3a78b5;
}
.guardar {
  background-color: #42b883;
}
.guardar:hover {
  background-color: #369d6e;
}
.eliminar {
  background-color: #e74c3c;
}
.eliminar:hover {
  background-color: #c0392b;
}
</style>

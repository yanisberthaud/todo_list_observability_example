<template>
  <div class="app">
    <h1>📋 Ma Todo List</h1>

    <div class="add-todo">
      <input
        v-model="newTodo"
        @keyup.enter="addTodo"
        placeholder="Nouvelle tâche..."
      />
      <button @click="addTodo">Ajouter</button>
      <button class="btn-danger" @click="triggerError">💣 Tester une erreur</button>
    </div>

    <p v-if="error" class="error-msg">{{ error }}</p>

    <ul v-if="todos.length > 0">
      <li v-for="todo in todos" :key="todo.id">
        <input type="checkbox" v-model="todo.done" @change="toggleTodo(todo)" />
        <span :class="{ done: todo.done }">{{ todo.text }}</span>
        <button class="btn-delete" @click="deleteTodo(todo.id)">✕</button>
      </li>
    </ul>

    <p v-else class="empty">Aucune tâche pour l'instant.</p>

    <div class="stats">
      <span>Total : {{ todos.length }}</span>
      <span>Faites : {{ todos.filter(t => t.done).length }}</span>
      <span>Restantes : {{ todos.filter(t => !t.done).length }}</span>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import * as Sentry from '@sentry/vue'

const todos = ref([])
const newTodo = ref('')
const error = ref('')

function addTodo() {
  // Erreur volontaire si champ vide → capturée par Sentry
  if (!newTodo.value.trim()) {
    error.value = 'La tâche ne peut pas être vide !'
    Sentry.captureMessage('Tentative d\'ajout d\'une tâche vide', 'warning')
    return
  }

  todos.value.push({
    id: Date.now(),
    text: newTodo.value.trim(),
    done: false,
  })

  newTodo.value = ''
  error.value = ''
}

function toggleTodo(todo) {
  Sentry.addBreadcrumb({
    category: 'todo',
    message: `Tâche "${todo.text}" marquée comme ${todo.done ? 'faite' : 'non faite'}`,
    level: 'info',
  })
}

function deleteTodo(id) {
  const todo = todos.value.find(t => t.id === id)
  if (!todo) {
    // Ne devrait jamais arriver, mais on capture si ça arrive
    Sentry.captureException(new Error(`Tentative de suppression d'une tâche inexistante (id: ${id})`))
    return
  }
  todos.value = todos.value.filter(t => t.id !== id)
}

function triggerError() {
  // Bouton exprès pour tester que Sentry reçoit bien les erreurs
  try {
    const obj = null
    obj.proprieteInexistante
  } catch (e) {
    Sentry.captureException(e)
    error.value = 'Erreur test envoyée à Sentry ! Vérifie ton dashboard.'
  }
}
</script>

<style scoped>
.app {
  max-width: 600px;
  margin: 60px auto;
  font-family: sans-serif;
  padding: 0 20px;
}

h1 { margin-bottom: 24px; }

.add-todo {
  display: flex;
  gap: 8px;
  margin-bottom: 12px;
}

input[type="text"], input:not([type="checkbox"]) {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 15px;
}

button {
  padding: 8px 16px;
  background: #5c6bc0;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

button:hover { background: #3949ab; }

.btn-danger { background: #e53935; }
.btn-danger:hover { background: #b71c1c; }
.btn-delete { background: transparent; color: #999; padding: 4px 8px; }
.btn-delete:hover { color: #e53935; background: transparent; }

.error-msg { color: #e53935; font-size: 14px; margin-bottom: 8px; }

ul { list-style: none; padding: 0; }

li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 0;
  border-bottom: 1px solid #eee;
}

span.done { text-decoration: line-through; color: #aaa; }

.empty { color: #aaa; font-style: italic; }

.stats {
  margin-top: 20px;
  display: flex;
  gap: 20px;
  font-size: 14px;
  color: #666;
}
</style>
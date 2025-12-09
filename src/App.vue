<script setup>
import { ref } from 'vue'

const contactos = ref([
  { nombre: 'Juan Pérez', email: 'juan@example.com', telefono: '+34 600 123 456' },
  { nombre: 'María López', email: 'maria@example.com', telefono: '+34 600 654 321' }
])

const form = ref({ nombre: '', email: '', telefono: '' })
const indiceEditando = ref(null)

function resetForm() {
  form.value = { nombre: '', email: '', telefono: '' }
  indiceEditando.value = null
}

function guardarContacto() {
  if (indiceEditando.value === null) {
    contactos.value.push({ ...form.value })
  } else {
    contactos.value[indiceEditando.value] = { ...form.value }
  }
  resetForm()
}

function editarContacto(index) {
  indiceEditando.value = index
  form.value = { ...contactos.value[index] }
}

function eliminarContacto(index) {
  contactos.value.splice(index, 1)
  if (indiceEditando.value === index) {
    resetForm()
  }
}

function cancelarEdicion() {
  resetForm()
}
</script>

<template>
  <div class="container">
    <h1>Agenda de contactos</h1>
    <p class="subtitle">Gestiona tus contactos de manera fácil y rápida.</p>

    <div class="card">
      <h2>Añadir / editar contacto</h2>
      <form @submit.prevent="guardarContacto">
        <div class="row">
          <label>
            Nombre
            <input v-model="form.nombre" type="text" required />
          </label>
          <label>
            Email
            <input v-model="form.email" type="email" required />
          </label>
          <label>
            Teléfono
            <input v-model="form.telefono" type="text" required />
          </label>
        </div>
        <div class="actions">
          <button type="submit">Guardar</button>
          <button type="button" @click="cancelarEdicion">Cancelar</button>
        </div>
      </form>
    </div>

    <div class="card">
      <h2>Contactos</h2>
      <table v-if="contactos.length">
        <thead>
          <tr>
            <th>Nombre</th>
            <th>Email</th>
            <th>Teléfono</th>
            <th>Acciones</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(c, i) in contactos" :key="i">
            <td>{{ c.nombre }}</td>
            <td>{{ c.email }}</td>
            <td>{{ c.telefono }}</td>
            <td>
              <button @click="editarContacto(i)">Editar</button>
              <button @click="eliminarContacto(i)">Eliminar</button>
            </td>
          </tr>
        </tbody>
      </table>
      <p v-else class="empty">
        No hay contactos todavía. Añade tu primer contacto con el formulario superior.
      </p>
    </div>
  </div>
</template>

<style scoped>
.container { max-width: 900px; margin: 2rem auto; font-family: system-ui; }
h1 { text-align: center; margin-bottom: 0.5rem; }
.subtitle { text-align: center; color: #666; margin-bottom: 1.5rem; }
.card { background: #fff; border-radius: 8px; padding: 1.5rem; margin-bottom: 1.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.05); }
.row { display: flex; flex-wrap: wrap; gap: 1rem; }
label { flex: 1; display: flex; flex-direction: column; font-size: 0.9rem; }
input { margin-top: 0.25rem; padding: 0.5rem; border-radius: 4px; border: 1px solid #ccc; }
.actions { margin-top: 1rem; display: flex; gap: 0.5rem; justify-content: flex-end; }
button { padding: 0.5rem 1rem; border-radius: 4px; border: none; cursor: pointer; }
button[type="submit"] { background: #28a745; color: white; }
button[type="button"] { background: #6c757d; color: white; }
table { width: 100%; border-collapse: collapse; }
th, td { padding: 0.5rem; border-bottom: 1px solid #eee; text-align: left; }
.empty { text-align: center; color: #777; margin: 1rem 0 0; }
</style>

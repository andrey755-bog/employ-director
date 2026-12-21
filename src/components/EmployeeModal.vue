<script setup>
import { ref, watch } from 'vue'

const props = defineProps({
  open: { type: Boolean, default: false },
  nextId: { type: Number, required: true }
})
const emit = defineEmits(['close', 'save'])

const name = ref('')
const department = ref('IT')
const salary = ref('')
const error = ref('')

watch(() => props.open, (v) => {
  if (v) {
    name.value = ''
    department.value = 'IT'
    salary.value = ''
    error.value = ''
  }
})

function submit() {
  const trimmed = name.value.trim()
  const num = Number(salary.value)
  if (!trimmed) {
    error.value = 'Имя не может быть пустым'
    return
  }
  if (!num || num <= 0 || Number.isNaN(num)) {
    error.value = 'Зарплата должна быть больше 0'
    return
  }
  emit('save', {
    id: props.nextId,
    name: trimmed,
    department: department.value,
    salary: num
  })
}
</script>

<template>
  <div v-if="open" class="modal-backdrop" @click.self="emit('close')">
    <div class="modal">
      <h3>Новый сотрудник</h3>
      <form @submit.prevent="submit">
        <label>
          Имя
          <input v-model="name" type="text" placeholder="Иван Иванов" />
        </label>
        <label>
          Отдел
          <select v-model="department">
            <option value="IT">IT</option>
            <option value="HR">HR</option>
            <option value="Sales">Sales</option>
          </select>
        </label>
        <label>
          Зарплата, ₽
          <input v-model="salary" type="number" min="0" placeholder="80000" />
        </label>
        <p v-if="error" class="error">{{ error }}</p>
        <div class="actions">
          <button type="button" class="btn-secondary" @click="emit('close')">Отмена</button>
          <button type="submit" class="btn-primary">Сохранить</button>
        </div>
      </form>
    </div>
  </div>
</template>

<style scoped>
.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 50;
}
.modal {
  background: #fff;
  padding: 24px;
  border-radius: 12px;
  width: 360px;
  max-width: 92vw;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}
.modal h3 {
  margin: 0 0 16px;
}
.modal label {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 14px;
  font-size: 14px;
  color: #444;
}
.modal input,
.modal select {
  padding: 8px 10px;
  border: 1px solid #d0d5dd;
  border-radius: 8px;
  font-size: 14px;
}
.error {
  color: #c00;
  font-size: 13px;
  margin: 0 0 12px;
}
.actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}
.btn-primary {
  background: #3b82f6;
  color: #fff;
  border: none;
  padding: 8px 16px;
  border-radius: 8px;
  cursor: pointer;
}
.btn-secondary {
  background: #eef0f3;
  color: #333;
  border: none;
  padding: 8px 16px;
  border-radius: 8px;
  cursor: pointer;
}
</style>
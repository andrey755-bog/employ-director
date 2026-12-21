<script setup>
import { computed } from 'vue'

const props = defineProps({
  employees: { type: Array, required: true },
  sortKey: { type: String, default: 'id' },
  sortOrder: { type: String, default: 'asc' }
})

const emit = defineEmits(['sort', 'delete'])

const sortedEmployees = computed(() => {
  const list = [...props.employees]
  const { sortKey, sortOrder } = props
  list.sort((a, b) => {
    const av = a[sortKey]
    const bv = b[sortKey]
    let cmp
    if (typeof av === 'number') cmp = av - bv
    else cmp = String(av).localeCompare(String(bv), 'ru')
    return sortOrder === 'asc' ? cmp : -cmp
  })
  return list
})

function toggleSort(key) {
  emit('sort', key)
}

function arrow(key) {
  if (props.sortKey !== key) return ''
  return props.sortOrder === 'asc' ? ' ▲' : ' ▼'
}
</script>

<template>
  <table class="emp-table">
    <thead>
      <tr>
        <th @click="toggleSort('id')">ID{{ arrow('id') }}</th>
        <th @click="toggleSort('name')">Имя{{ arrow('name') }}</th>
        <th @click="toggleSort('department')">Отдел{{ arrow('department') }}</th>
        <th @click="toggleSort('salary')">Зарплата{{ arrow('salary') }}</th>
        <th>Действия</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="e in sortedEmployees" :key="e.id">
        <td>{{ e.id }}</td>
        <td>{{ e.name }}</td>
        <td>{{ e.department }}</td>
        <td>{{ e.salary.toLocaleString('ru-RU') }} ₽</td>
        <td>
          <button class="btn-del" @click="emit('delete', e)">Удалить</button>
        </td>
      </tr>
      <tr v-if="sortedEmployees.length === 0">
        <td colspan="5" class="empty">Сотрудники не найдены</td>
      </tr>
    </tbody>
  </table>
</template>

<style scoped>
.emp-table {
  width: 100%;
  border-collapse: collapse;
  background: #fff;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}
.emp-table th,
.emp-table td {
  padding: 12px 16px;
  text-align: left;
  border-bottom: 1px solid #eef0f3;
}
.emp-table th {
  background: #f5f7fa;
  cursor: pointer;
  user-select: none;
  font-weight: 600;
  color: #333;
}
.emp-table th:hover {
  background: #eaeef3;
}
.btn-del {
  padding: 4px 10px;
  border: none;
  border-radius: 6px;
  background: #ffe5e5;
  color: #c00;
  cursor: pointer;
}
.btn-del:hover {
  background: #ffd0d0;
}
.empty {
  text-align: center;
  color: #888;
  padding: 24px;
}
</style>
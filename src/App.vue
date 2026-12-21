<script setup>
import { ref, computed, onMounted } from 'vue'
import EmployeeTable from './components/EmployeeTable.vue'
import StatsBar from './components/StatsBar.vue'
import EmployeeModal from './components/EmployeeModal.vue'
import seedData from './data/employees.json'

const STORAGE_KEY = 'employees-db'
const employees = ref([])
const search = ref('')
const departmentFilter = ref('')
const sortKey = ref('id')
const sortOrder = ref('asc')
const showModal = ref(false)

onMounted(() => {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved) {
    try { employees.value = JSON.parse(saved) } catch { employees.value = [...seedData] }
  } else {
    employees.value = [...seedData]
  }
})

function persist() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(employees.value))
}

const departments = ['IT', 'HR', 'Sales']

const filtered = computed(() => {
  return employees.value.filter(e => {
    const nameMatch = e.name.toLowerCase().includes(search.value.trim().toLowerCase())
    const deptMatch = !departmentFilter.value || e.department === departmentFilter.value
    return nameMatch && deptMatch
  })
})

const nextId = computed(() => {
  return employees.value.length ? Math.max(...employees.value.map(e => e.id)) + 1 : 1
})

function onSort(key) {
  if (sortKey.value === key) {
    sortOrder.value = sortOrder.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortKey.value = key
    sortOrder.value = 'asc'
  }
}

function handleSave(employee) {
  employees.value.push(employee)
  persist()
  showModal.value = false
}

function handleDelete(employee) {
  if (!confirm(`Удалить сотрудника «${employee.name}»?`)) return
  employees.value = employees.value.filter(e => e.id !== employee.id)
  persist()
}
</script>

<template>
  <div class="app">
    <header>
      <h1>Справочник сотрудников</h1>
      <button class="btn-add" @click="showModal = true">+ Добавить</button>
    </header>

    <StatsBar :employees="employees" />

    <section class="filters">
      <input
        v-model="search"
        type="text"
        placeholder="Поиск по имени..."
        class="search"
      />
      <select v-model="departmentFilter" class="select">
        <option value="">Все отделы</option>
        <option v-for="d in departments" :key="d" :value="d">{{ d }}</option>
      </select>
      <button v-if="search || departmentFilter" class="btn-reset" @click="search = ''; departmentFilter = ''">
        Сбросить
      </button>
    </section>

    <EmployeeTable
      :employees="filtered"
      :sort-key="sortKey"
      :sort-order="sortOrder"
      @sort="onSort"
      @delete="handleDelete"
    />

    <EmployeeModal
      :open="showModal"
      :next-id="nextId"
      @close="showModal = false"
      @save="handleSave"
    />
  </div>
</template>

<style scoped>
.app {
  max-width: 960px;
  margin: 0 auto;
  padding: 32px 20px;
}
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}
header h1 {
  font-size: 24px;
  margin: 0;
}
.btn-add {
  background: #3b82f6;
  color: #fff;
  border: none;
  padding: 10px 18px;
  border-radius: 8px;
  font-size: 14px;
  cursor: pointer;
}
.btn-add:hover {
  background: #2563eb;
}
.filters {
  display: flex;
  gap: 12px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}
.search,
.select {
  padding: 10px 12px;
  border: 1px solid #d0d5dd;
  border-radius: 8px;
  font-size: 14px;
}
.search {
  flex: 1;
  min-width: 200px;
}
.btn-reset {
  background: #f5f7fa;
  border: 1px solid #d0d5dd;
  padding: 10px 14px;
  border-radius: 8px;
  cursor: pointer;
}
</style>
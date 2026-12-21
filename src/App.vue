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

function onSort(key) {
  if (sortKey.value === key) {
    sortOrder.value = sortOrder.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortKey.value = key
    sortOrder.value = 'asc'
  }
}

function handleDelete(employee) {
  if (!confirm(`Удалить сотрудника «${employee.name}»?`)) return
  employees.value = employees.value.filter(e => e.id !== employee.id)
  persist()
}
</script>
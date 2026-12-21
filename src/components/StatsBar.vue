<script setup>
import { computed } from 'vue'

const props = defineProps({
  employees: { type: Array, required: true }
})

const total = computed(() => props.employees.length)

const avgSalary = computed(() => {
  if (!props.employees.length) return 0
  const sum = props.employees.reduce((acc, e) => acc + e.salary, 0)
  return Math.round(sum / props.employees.length)
})
</script>

<template>
  <div class="stats">
    <div class="stat-card">
      <span class="label">Всего сотрудников</span>
      <span class="value">{{ total }}</span>
    </div>
    <div class="stat-card">
      <span class="label">Средняя зарплата</span>
      <span class="value">{{ avgSalary.toLocaleString('ru-RU') }} ₽</span>
    </div>
  </div>
</template>

<style scoped>
.stats {
  display: flex;
  gap: 16px;
  margin-bottom: 20px;
}
.stat-card {
  flex: 1;
  background: #fff;
  padding: 16px 20px;
  border-radius: 10px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.label {
  font-size: 13px;
  color: #888;
}
.value {
  font-size: 22px;
  font-weight: 600;
  color: #222;
}
</style>
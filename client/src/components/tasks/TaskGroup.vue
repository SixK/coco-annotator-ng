<template>
  <div style="margin: 10px">
    <div class="card">
      <div
        class="card-header text-left"
        role="button"
        tabindex="0"
        @click="showTasks = !showTasks"
        @keydown.enter="showTasks = !showTasks"
        @keydown.space.prevent="showTasks = !showTasks"
      >
        {{ name }}

        <span style="float: right; color: lightgray">
          {{ runningTasks.length }} of {{ tasks.length }} task<span
            v-show="tasks.length != 1"
          >s</span>
          running
        </span>
      </div>

      <div
        v-show="showTasks"
        class="card-body"
      >
        <AppTask
          v-for="(task, index) in tasks"
          :key="index"
          :task="task"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import AppTask from "@/components/tasks/Task";
import { ref, computed } from 'vue'

const tasks = defineModel('tasks', { type: Array, required: true });
const name = defineModel('name', { type: String, required: true });

const showTasks = ref(true)

const runningTasks = computed(() => {
  return tasks.value.filter((t) => t.progress < 100);
});

defineExpose({showTasks});

</script>

<style scoped>
.card {
  margin: 0;
  padding: 0;
  cursor: pointer;
}

.card-header {
  color: white;
  background-color: var(--app-surface-dark);
}

.card-body {
  padding: 0;
  margin: 0;
}
</style>

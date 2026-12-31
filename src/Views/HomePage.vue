<template>
  <div class="page">
    <div class="todo-card">
      <h1 class="title">To-Do List</h1>

      <div class="input-row">
        <input
          type="text"
          class="task-input"
          placeholder="Add a new task..."
          v-model="newTask"
          @keyup.enter="addTask()"
          :disabled="tasks.length > 4"
        />
        <button
          v-if="tasks.length <= 4"
          type="button"
          class="btn btn-add"
          @click="addTask()"
        >
          Add
        </button>
        <p v-else class="limit-message">List completed</p>
      </div>

      <ul class="task-list">
        <li
          v-for="(task, index) in tasks"
          :key="index"
          class="task-item"
        >
          <label class="task-label" :class="{ done: task.isDone }">
            <input type="checkbox" class="task-check" v-model="task.isDone" />
            <span class="task-text">{{ task.description }}</span>
          </label>
          <button type="button" class="btn-delete" @click="deleteTask(index)" title="Delete">
            ✕
          </button>
        </li>
      </ul>

      <div class="footer" v-if="tasks.length > 0">
        <span class="pending">{{ pendingTasks }} pending</span>
        <button type="button" class="btn-clear" @click="deleteAllTasks()">
          Clear all
        </button>
      </div>
      <p v-else class="empty">No tasks yet. Add one above!</p>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, computed, watch } from "vue";

export default {
  name: "HomePage",
  setup() {
    const newTask = ref("");
    const tasks = ref([
      { description: "Review pending activities", isDone: false },
      { description: "Attend daily meetings", isDone: false },
    ]);

    const addTask = () => {
      if (!newTask.value.trim()) return;
      tasks.value.unshift({
        description: newTask.value.trim(),
        isDone: false,
      });
      newTask.value = "";
    };

    const deleteTask = (index) => {
      tasks.value.splice(index, 1);
    };

    const deleteAllTasks = () => {
      tasks.value = [];
    };

    const pendingTasks = computed(() => {
      return tasks.value.filter((x) => x.isDone === false).length;
    });

    // Sauvegarde à chaque changement (ajout, suppression, coche)
    // et alerte si la limite est dépassée
    watch(
      tasks,
      () => {
        localStorage.setItem("tasks", JSON.stringify(tasks.value));
        if (tasks.value.length > 4) {
          alert("You have reached the maximum number of possible tasks (5)");
        }
      },
      { deep: true }
    );

    onMounted(() => {
      const saved = localStorage.getItem("tasks");
      if (saved) {
        tasks.value = JSON.parse(saved) || [];
      }
    });

    return {
      newTask,
      tasks,
      addTask,
      deleteTask,
      deleteAllTasks,
      pendingTasks,
    };
  },
};
</script>

<style scoped>

.page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f5f3fb;
  padding: 1rem;
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
}

.todo-card {
  width: 100%;
  max-width: 480px;
  background: #fff;
  border-radius: 16px;
  padding: 2rem;
  box-shadow: 0 10px 30px rgba(168, 19, 255, 0.12);
}

.title {
  margin: 0 0 1.5rem;
  text-align: center;
  font-size: 1.8rem;
  font-weight: 700;
  color: #a813ff;
}

/* Champ de saisie */
.input-row {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}

.task-input {
  flex: 1;
  padding: 0.7rem 1rem;
  border: 2px solid #ece6f7;
  border-radius: 10px;
  font-size: 1rem;
  outline: none;
  transition: border-color 0.2s;
}

.task-input:focus {
  border-color: #a813ff;
}

.task-input:disabled {
  background: #f7f7f7;
}

.btn-add {
  padding: 0.7rem 1.2rem;
  border: none;
  border-radius: 10px;
  background: #a813ff;
  color: #fff;
  font-weight: 600;
  cursor: pointer;
  transition: opacity 0.2s;
}

.btn-add:hover {
  opacity: 0.85;
}

.limit-message {
  margin: 0;
  color: green;
  font-weight: 600;
  white-space: nowrap;
}

/* Liste */
.task-list {
  list-style: none;
  padding: 0;
  margin: 1.5rem 0 0;
}

.task-item {
  display: flex;
  align-items: center;}
  </style>
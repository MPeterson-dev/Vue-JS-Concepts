<script setup>
import { ref } from "vue";
import Lesson01WhatIsVueJs from "./components/Lesson01WhatisVuejs.vue";
import Lesson02HowdoesVuedifferfromReactandAngular from "./components/Lesson02HowdoesVuedifferfromReactandAngular.vue";
import Lesson03WhatisaVueinstanceandhowtocreateone from "./components/Lesson03WhatisaVueinstanceandhowtocreateone.vue";

const lessons = [
  { id: 1, title: "What is Vue.js?", component: Lesson01WhatIsVueJs },
  {
    id: 2,
    title: "How does Vue differ from React and Angular?",
    component: Lesson02HowdoesVuedifferfromReactandAngular,
  },
  {
    id: 3,
    title: "What is a Vue Instance and how do you create one?",
    component: Lesson03WhatisaVueinstanceandhowtocreateone,
  },
];

const selectedLessonId = ref(1);
</script>

<template>
  <div class="lesson-layout">
    <nav class="lesson-sidebar" aria-label="Lessons">
      <h2>Lessons</h2>

      <button
        v-for="lesson in lessons"
        :key="lesson.id"
        type="button"
        :aria-pressed="selectedLessonId === lesson.id"
        @click="selectedLessonId = lesson.id"
      >
        {{ lesson.id }}. {{ lesson.title }}
      </button>
    </nav>

    <main class="lesson-content">
      <component
        :is="lessons.find((lesson) => lesson.id === selectedLessonId).component"
        :key="selectedLessonId"
      />
    </main>
  </div>
</template>
<style scoped>
.lesson-layout {
  display: grid;
  grid-template-columns: 220px minmax(0, 1fr);
  gap: 1.5rem;
  align-items: start;
}

.lesson-sidebar {
  display: grid;
  gap: 0.5rem;
  padding: 1rem;
  border: 1px solid #bbded0;
  border-radius: 12px;
}

.lesson-sidebar h2 {
  margin: 0 0 0.25rem;
  font-size: 1rem;
}

.lesson-sidebar button {
  padding: 0.65rem;
  border: 1px solid #bbded0;
  border-radius: 6px;
  background: #f0faf6;
  color: #183c31;
  font: inherit;
  text-align: left;
  cursor: pointer;
}

.lesson-sidebar button[aria-pressed="true"] {
  background: #17634b;
  color: white;
}
</style>

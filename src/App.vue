<template>

  <main class="theme"
    :class="darkTheme ? 'dark-theme' : 'light-theme'"
    style="padding: 5rem; height: 100vh;">
    <section
      style="border: 1px solid gray; padding: 1.5rem; height: 100%; border-radius: 6px; box-shadow: 2px 2px 0 0; overflow-y: auto;">
      <div style="display: flex;">
        <h1 style="flex-grow: 1;">Example app for app calendar</h1>

        <button style="background-color: var(--white); border: 1px solid transparent;"
          title="Reset event list"
          @click="reset">
          <svg xmlns="http://www.w3.org/2000/svg"
            height="24px"
            viewBox="0 -960 960 960"
            width="24px"
            :fill="darkTheme ? '#ffffff' : '#000000'">
            <path
              d="M440-122q-121-15-200.5-105.5T160-440q0-66 26-126.5T260-672l57 57q-38 34-57.5 79T240-440q0 88 56 155.5T440-202v80Zm80 0v-80q87-16 143.5-83T720-440q0-100-70-170t-170-70h-3l44 44-56 56-140-140 140-140 56 56-44 44h3q134 0 227 93t93 227q0 121-79.5 211.5T520-122Z" />
          </svg>
        </button>

        <button style="background-color: var(--white); border: 1px solid transparent;"
          :title="darkTheme ? 'Switch to light theme' : 'Switch to dark theme'"
          @click="toggleTheme">

          <svg v-if="darkTheme"
            xmlns="http://www.w3.org/2000/svg"
            height="24px"
            viewBox="0 -960 960 960"
            width="24px"
            fill="#ffffff">
            <path
              d="M480-360q50 0 85-35t35-85q0-50-35-85t-85-35q-50 0-85 35t-35 85q0 50 35 85t85 35Zm0 80q-83 0-141.5-58.5T280-480q0-83 58.5-141.5T480-680q83 0 141.5 58.5T680-480q0 83-58.5 141.5T480-280ZM200-440H40v-80h160v80Zm720 0H760v-80h160v80ZM440-760v-160h80v160h-80Zm0 720v-160h80v160h-80ZM256-650l-101-97 57-59 96 100-52 56Zm492 496-97-101 53-55 101 97-57 59Zm-98-550 97-101 59 57-100 96-56-52ZM154-212l101-97 55 53-97 101-59-57Zm326-268Z" />
          </svg>
          <svg v-if="!darkTheme"
            xmlns="http://www.w3.org/2000/svg"
            height="24px"
            viewBox="0 -960 960 960"
            width="24px"
            fill="#000000">
            <path
              d="M480-120q-150 0-255-105T120-480q0-150 105-255t255-105q14 0 27.5 1t26.5 3q-41 29-65.5 75.5T444-660q0 90 63 153t153 63q55 0 101-24.5t75-65.5q2 13 3 26.5t1 27.5q0 150-105 255T480-120Zm0-80q88 0 158-48.5T740-375q-20 5-40 8t-40 3q-123 0-209.5-86.5T364-660q0-20 3-40t8-40q-78 32-126.5 102T200-480q0 116 82 198t198 82Zm-10-270Z" />
          </svg>

        </button>
      </div>
      <hr style="margin-top: .75rem; margin-bottom: 1.25rem;">

      <AppCalendar 
      style="padding: 1rem;;"
      :events="events"
      :theme="darkTheme ? 'dark' : 'light'"
      @day-click="handleDayClick"
      @event-click="handleEventClick"
      @month-click="handleMonthClick"></AppCalendar>
      
      <hr style="margin-top: .75rem; margin-bottom: 1.25rem;">

      <ul style="width: 100%; list-style: none; word-break: break-all;">
        <li v-for="(lg, i) in logs"
          :key="i">{{ i }} - {{ lg }}</li>
      </ul>
    </section>
  </main>

</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
</style>

<style scoped>
.light-theme {
  --white: white;
  --dark: black;
  --scheme: light;
}

.dark-theme {
  --white: black;
  --dark: white;
  --scheme: dark;
}

.theme {
  color-scheme: var(--scheme);
  background-color: var(--white);
  color: var(--dark);
}
</style>

<script setup lang="ts">
import AppCalendar from './AppCalendar.vue';
import { ref } from 'vue';
import type { Ref } from 'vue';
import type { AppCalendarEvent } from './AppCalendar.vue';

const logs: Ref<string[]> = ref([]);
const darkTheme = ref(true);

const reset = () => logs.value = [];
const toggleTheme = () => darkTheme.value = !darkTheme.value;

const getDayOfMonth = ({ plus, minus }: { plus?: number, minus?: number }) => {
  const today = new Date();
  const dt = new Date(today.getFullYear(), today.getMonth(), today.getDate()) 

  if (plus) {
    dt.setDate(plus);
  } else if (minus) {
    dt.setMonth(dt.getMonth() + 1);
    dt.setDate(dt.getDate() - minus);
  }

  return dt;
};

const events: Ref<AppCalendarEvent[]> = ref([
  {
    id: 'abc',
    start: getDayOfMonth({ plus: 3 }).toJSON(),
    title: 'First event of the month!'
  },
  {
    id: 'def',
    start: getDayOfMonth({ minus: 5 }).toJSON(),
    title: 'Another important event!'
  }
]);


const handleDayClick = (e: Date) => logs.value.push(`Day click: ${JSON.stringify(e)}`);
const handleEventClick = (e: AppCalendarEvent) => logs.value.push(`Event click: ${JSON.stringify(e)}`);
const handleMonthClick = (e: number) => logs.value.push(`Month click: ${JSON.stringify(e)}`);

</script>
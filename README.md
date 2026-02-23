# AppCalendar

This Vue.js project includes a simple calendar component.

The [AppCalendar.vue](src/AppCalendar.vue) component file can be dropped into any vue SFC project.

## Using the component

Here's a basic example of using the file:

```html
<template>
  <AppCalendar 
    style="padding: 1rem;;"
    :events="events"
    :theme="darkTheme ? 'dark' : 'light'"
    @day-click="handleDayClick"
    @event-click="handleEventClick"
    @month-click="handleMonthClick">
  </AppCalendar>
</template>

<script setup lang="ts">
import AppCalendar from './AppCalendar.vue';
import { ref } from 'vue';
import type { Ref } from 'vue';
import type { AppCalendarEvent } from './AppCalendar.vue';

const logs: Ref<string[]> = ref([]);
const darkTheme = ref(true);

const reset = () => logs.value = [];
const toggleTheme = () => darkTheme.value = !darkTheme.value;

const events: Ref<AppCalendarEvent[]> = ref([
  {
    id: 'abc',
    start: '2026-02-23T06:00:00.00Z',
    title: 'First event of the month!'
  },
  {
    id: 'def',
    start: '2026-03-11T06:00:00.00Z',
    title: 'Another important event!'
  }
]);

const handleDayClick = (e: Date) => logs.value.push(`Day click: ${JSON.stringify(e)}`);
const handleEventClick = (e: AppCalendarEvent) => logs.value.push(`Event click: ${JSON.stringify(e)}`);
const handleMonthClick = (e: number) => logs.value.push(`Month click: ${JSON.stringify(e)}`);

</script>
```

For a bit more in-depth look, [check out App.vue](src/App.vue)
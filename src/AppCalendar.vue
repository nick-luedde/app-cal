<template>

  <section class="is-flex is-flex-direction-column"
    style="height: 100%;">

    <div class="is-flex is-flex-direction-column is-flex-grow-1">
      <div class="columns is-mobile mb-2 p-0 is-vcentered is-flex-grow-0">

        <div v-if="!hideToday && area.view !== 'Schedule'"
          class="column m-0 p-0 is-narrow">
          <button class="button"
            @click="handleTodayClick">
            Today
          </button>
        </div>

        <div v-if="!hideArrows && area.view !== 'Schedule'"
          class="column m-0 p-0 is-narrow">
          <div class="buttons has-addons">
            <button class="button"
              title="Previous"
              @click="handlePreviousClick">
              <span class="icon">
                <span class="material-symbols-outlined"
                  aria-hidden="true">chevron_left</span>
              </span>
            </button>
            <button class="button"
              title="Next"
              @click="handleNextClick">
              <span class="icon">
                <span class="material-symbols-outlined"
                  aria-hidden="true">chevron_right</span>
              </span>
            </button>
          </div>
        </div>

        <div v-if="!hideTitle"
          class="column subtitle m-0 py-0 px-2">
          <span v-if="area.view !== 'Schedule'">
            <span v-if="area.view !== 'Year'">{{ monthDisplay }} </span> <span>{{ area.year }}</span>
          </span>

          <span v-else>
            <span v-if="schedule.length > 0">{{ schedule[0].date.toLocaleDateString() }} - {{ schedule[schedule.length -
              1].date.toLocaleDateString() }}</span>
            <span v-else>( No events )</span>
          </span>
        </div>

        <div v-if="!hideView"
          class="column m-0 p-0 is-narrow">
          <div class="select">
            <select :value="area.view"
              @change="handleViewChange">
              <option>Week</option>
              <option>Month</option>
              <option>Year</option>
              <option>Schedule</option>
            </select>
          </div>
        </div>

      </div>

      <!-- WEEK | MONTH -->
      <div v-if="area.view === 'Week' || area.view === 'Month'"
        class="columns is-mobile m-0 p-0 is-flex-grow-0">

        <div class="column m-0 p-0 has-text-centered">Sun</div>
        <div class="column m-0 p-0 has-text-centered">Mon</div>
        <div class="column m-0 p-0 has-text-centered">Tue</div>
        <div class="column m-0 p-0 has-text-centered">Wed</div>
        <div class="column m-0 p-0 has-text-centered">Thu</div>
        <div class="column m-0 p-0 has-text-centered">Fri</div>
        <div class="column m-0 p-0 has-text-centered">Sat</div>

      </div>

      <!-- WEEK | MONTH -->
      <div v-if="area.view === 'Week' || area.view === 'Month'"
        v-for="week in weeks"
        :key="week[0].getTime()"
        class="columns is-mobile m-0 p-0 is-flex-grow-1">

        <div v-for="day in week"
          :key="day.getTime()"
          class="column m-0 p-0 light-border is-clickable"
          tabindex="0"
          @click="handleDayClick(day)"
          @keydown.stop="handleDayKeydown($event, day)">
          <p class="m-0 p-1 has-text-right"
            style="user-select: none;">
            <span :class="{ 'tag is-primary': day.getTime() === today.getTime() }">
              {{ day.getDate() }}
            </span>
          </p>
          <article>

            <span v-for="evt in getEventsByDay(day)"
              class="tag is-clickable"
              :class="evt.color || 'is-link'"
              style="width: 100%; height: auto; white-space: pre-wrap;"
              tabindex="0"
              @click.stop="handleEventClick(evt)"
              @keydown.stop="handleEventKeydown($event, evt)">
              <span class="is-flex is-flex-direction-column has-text-centered">
                <span>
                  {{ evt.title }}
                </span>
                <span v-if="showSubtitle && evt.subtitle">
                  {{ evt.subtitle }}
                </span>
              </span>
            </span>

          </article>
        </div>

      </div>

      <!-- YEAR -->
      <div v-if="area.view === 'Year'"
        class="columns is-multiline m-0 p-0 is-flex-grow-1">

        <div v-for="(month, num) in shortMonths"
          :key="month"
          class="column is-3 m-0 p-0 light-border is-clickable"
          tabindex="0"
          @click="handleMonthClick(num)"
          @keydown.stop="handleMonthKeydown($event, num)">
          <p class="m-0 p-1 has-text-right"
            style="user-select: none;">
            <span :class="{ 'tag is-primary': Number(num) === today.getMonth() }">
              {{ month }}
            </span>
          </p>
          <article>

            <span v-for="evt in getEventsByMonth(area.year, num)"
              class="tag is-clickable"
              :class="evt.color || 'is-link'"
              style="width: 100%; height: auto; white-space: pre-wrap;"
              tabindex="0"
              @click.stop="handleEventClick(evt)"
              @keydown.stop="handleEventKeydown($event, evt)">
              <span class="is-flex is-flex-direction-column has-text-centered">
                <span>
                  {{ evt.title }}
                </span>
                <span v-if="showSubtitle && evt.subtitle">
                  {{ evt.subtitle }}
                </span>
              </span>
            </span>

          </article>
        </div>
      </div>

      <!-- SCHEDULE -->
      <div v-if="area.view === 'Schedule'">
        <article v-for="day in schedule"
          :key="day.key">
          <div class="columns mb-0 p-0">

            <div class="column is-2 p-0">
              <p class="subtitle is-6 mb-0">
                {{ fullDateFormat(day.date) }}
              </p>
            </div>
            <div class="column p-0">
              <p v-for="evt in day.events"
                :key="evt.id">
                <span class="tag is-clickable"
                  :class="evt.color || 'is-link'"
                  style="width: 100%; height: auto; white-space: pre-wrap;"
                  tabindex="0"
                  @click.stop="handleEventClick(evt)"
                  @keydown.stop="handleEventKeydown($event, evt)">
                  <span class="is-flex is-flex-direction-column has-text-centered">
                    <span>
                      {{ evt.title }}
                    </span>
                    <span v-if="showSubtitle && evt.subtitle">
                      {{ evt.subtitle }}
                    </span>
                  </span>
                </span>
              </p>
            </div>
          </div>

          <hr>
          <!-- TODO: 'load more' button -->
        </article>

      </div>
    </div>

  </section>

</template>

<style>
/* 
  .app-calendar-day:focus {
    background: ;
  } */
</style>

<script setup lang="ts">
import { defineProps, defineEmits, ref, computed, reactive, nextTick, watch } from "vue";

import type { Ref, PropType } from "vue";
import { useRouter } from "vue-router";

interface AppCalendarAreaState {
  view: 'Week' | 'Month' | 'Year' | 'Schedule';
  year: number;
  month: AppCalendarMonthNumber;
  week: number;
};

interface AppCalendarEvent {
  id: string;
  start: string;
  title: string;
  subtitle: string;
  color: string;
};

type AppCalendarMonthNumber = 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11;

const props = defineProps({
  view: {
    type: String as PropType<AppCalendarAreaState['view']>,
    default: 'Month'
  },
  year: {
    type: Number,
    default: new Date().getFullYear()
  },
  month: {
    type: Number as PropType<AppCalendarMonthNumber>,
    default: new Date().getMonth()
  },
  week: {
    type: Number,
    default: 0
  },
  events: Array as PropType<AppCalendarEvent[]>,
  showSubtitle: Boolean,
  hideView: Boolean,
  hideArrows: Boolean,
  hideToday: Boolean,
  hideTitle: Boolean,
  syncUrl: Boolean,
  cachePrefix: String,
});

const emit = defineEmits(['update:view', 'update:year', 'update:month', 'update:week', 'day-click', 'month-click', 'event-click']);

const adt = {
  add: () => {},
  toYearMonthDate: () => {},
  fromString: () => {},
  diff: () => {},

  startOfWeek: () => {},
  endOfWeek: () => {},
};

const t = new Date();
const today = new Date(t.getFullYear(), t.getMonth(), t.getDate());

const CACHE_KEY = {
  VIEW: `${props.cachePrefix || ''}:AppCalendar:CachedState:View`
};

const cacheAreaView = (val: AppCalendarAreaState['view']) => {
  localStorage.setItem(CACHE_KEY.VIEW, val);
};

const area = reactive({
  view: props.view,
  year: props.year,
  month: props.month,
  week: props.week
});

watch(() => props.year, () => area.year = props.year);
watch(() => props.month, () => area.month = props.month);
watch(() => props.week, () => area.week = props.week);
watch(() => props.view, () => area.view = props.view);

watch(() => area.view, () => cacheAreaView(area.view));

// heirarchy
// 1. url view
// 2. cached view
// 3. default view

const cached = localStorage.getItem(CACHE_KEY.VIEW) as AppCalendarAreaState['view'];
if (cached)
  area.view = cached;

if (props.syncUrl) {
  const router = useRouter();

  const { currentRoute } = router;

  const ac_year = Number(currentRoute.value.query.ac_year);
  const ac_month = Number(currentRoute.value.query.ac_month) as AppCalendarMonthNumber;
  const ac_week = Number(currentRoute.value.query.ac_week);
  const ac_view = currentRoute.value.query.ac_view as AppCalendarAreaState['view'];

  if (!Number.isNaN(ac_year)) area.year = ac_year;
  if (!Number.isNaN(ac_month)) area.month = ac_month;
  if (!Number.isNaN(ac_week)) area.week = ac_week;
  if (ac_view) area.view = ac_view;

  watch(area, (newArea) => {
    const updated = {
      ac_year: newArea.year,
      ac_month: newArea.month,
      ac_week: newArea.week,
      ac_view: newArea.view,
    };

    const ac_year = Number(currentRoute.value.query.ac_year);
    const ac_month = Number(currentRoute.value.query.ac_month);
    const ac_week = Number(currentRoute.value.query.ac_week);
    const ac_view = currentRoute.value.query.ac_view;

    // i have an updated area...
    // and i want to update the query if needed (if the area and query are not already in-sync)

    if (
      (Number.isNaN(ac_year) || updated.ac_year !== ac_year)
      || (Number.isNaN(ac_month) || updated.ac_month !== ac_month)
      || (Number.isNaN(ac_week) || updated.ac_week !== ac_week)
      || updated.ac_view !== ac_view
    ) router.replace({ path: currentRoute.value.fullPath, query: { ...currentRoute.value.query, ...updated } });
  });

  watch(() => currentRoute.value.query, (newQuery) => {

    const ac_year = Number(newQuery.ac_year);
    const ac_month = Number(newQuery.ac_month) as AppCalendarMonthNumber;
    const ac_week = Number(newQuery.ac_week);
    const ac_view = newQuery.ac_view as AppCalendarAreaState['view'];

    if (!Number.isNaN(ac_year) && area.year !== ac_year)
      area.year = ac_year;

    if (!Number.isNaN(ac_month) && area.month !== ac_month)
      area.month = ac_month;

    if (!Number.isNaN(ac_week) && area.week !== ac_week)
      area.week = ac_week;

    if (Boolean(ac_view) && area.view !== ac_view)
      area.view = ac_view;

  });
}

// ASC
const sortedEvents = computed(() =>
  [...props.events || []].sort((a, b) => a.start < b.start ? -1 : 1)
);

const startOfMonth = computed(() => new Date(area.year, area.month, 1));
const endOfMonth = computed(() => new Date(area.year, area.month + 1, 0));

const areaStartOfMonth = computed(() => adt.startOfWeek(startOfMonth.value));
const areaEndOfMonth = computed(() => adt.endOfWeek(endOfMonth.value));

const areaStartOfWeek = computed(() => adt.add(areaStartOfMonth.value, { days: (area.week * 7) }));
const areaEndOfWeek = computed(() => adt.endOfWeek(areaStartOfWeek.value));

const areaMonthWeeks = computed(() =>
  Math.ceil(adt.diff(areaStartOfMonth.value, areaEndOfMonth.value).days / 7)
);

const areaWeeks = computed(() =>
  Math.ceil(adt.diff(start.value, end.value).days / 7)
);

const start = computed(() => {
  if (area.view === 'Month') {
    return areaStartOfMonth.value;
  } else if (area.view === 'Week') {
    return areaStartOfWeek.value;
  }

  return today;
});

const end = computed(() => {
  if (area.view === 'Month') {
    return areaEndOfMonth.value;
  } else if (area.view === 'Week') {
    return areaEndOfWeek.value;
  }

  return today;
});

const weeks = computed(() => {
  const all = new Array(areaWeeks.value).fill(null)
    .map((_, i) => {

      const starting = adt.add(start.value, { days: (i * 7) });

      return [0, 1, 2, 3, 4, 5, 6].map(add => adt.add(starting, { days: add }));
    });

  return all;
});

const months = {
  0: 'January',
  1: 'Feburary',
  2: 'March',
  3: 'April',
  4: 'May',
  5: 'June',
  6: 'July',
  7: 'August',
  8: 'September',
  9: 'October',
  10: 'November',
  11: 'Decemeber',
};

const shortMonths = {
  0: 'Jan',
  1: 'Feb',
  2: 'Mar',
  3: 'Apr',
  4: 'May',
  5: 'Jun',
  6: 'Jul',
  7: 'Aug',
  8: 'Sep',
  9: 'Oct',
  10: 'Nov',
  11: 'Dec',
};

const monthDisplay = computed(() => {
  return `${months[area.month]}`;
});

const handleTodayClick = () => {
  area.year = today.getFullYear();
  area.month = today.getMonth() as AppCalendarMonthNumber;

  if (area.view === 'Month') {
    area.week = 0;
  } else if (area.view === 'Week') {
    goToThisWeek();
  }

  emit('update:year', area.year);
  emit('update:month', area.month);
  emit('update:week', area.week);
};

const schedule = computed(() => {
  // return ASC sorted array of dates with an array of the events for that day
  const todayString = adt.toYearMonthDay(new Date());
  const datestrings = [...new Set(sortedEvents.value.map(evt => adt.toYearMonthDay(adt.fromString(evt.start))))].filter(str => str > todayString);

  const sch = datestrings.map(dtstr => {
    const date = adt.fromString(dtstr);
    const locale = date.toLocaleDateString();
    const events = eventsByDate.value[locale] || [];

    return {
      key: locale,
      date,
      events,
    };
  });

  return sch;
});

const eventsByDate = computed(() => {

  const index = sortedEvents.value.reduce((obj: { [key: string]: AppCalendarEvent[] }, evt) => {
    const dt = adt.fromString(evt.start);
    const key = dt.toLocaleDateString();
    const dateEvents = obj[key] || [];

    dateEvents.push(evt);
    obj[key] = dateEvents;

    return obj;
  }, {});

  return index;
});

const eventsByMonth = computed(() => {

  const index = sortedEvents.value.reduce((obj: { [key: string]: AppCalendarEvent[] }, evt) => {
    const dt = adt.fromString(evt.start);
    const key = `${dt.getFullYear()}:${dt.getMonth()}`;
    const monthEvents = obj[key] || [];

    monthEvents.push(evt);
    obj[key] = monthEvents;

    return obj;
  }, {});

  return index;
});

const getEventsByDay = (day: Date) => {
  return eventsByDate.value[day.toLocaleDateString()] || [];
};

const getEventsByMonth = (year: number, month: AppCalendarMonthNumber) => {
  return eventsByMonth.value[`${year}:${month}`] || [];
};

const incrementYear = (dir: 1 | -1) => {
  area.year += dir;
  emit('update:year', area.year);
};

const incrementMonth = (dir: 1 | -1) => {
  const updated = area.month + dir as AppCalendarMonthNumber;

  if (updated > 11) {
    area.year++;
    area.month = 0;
  } else if (updated < 0) {
    area.year--;
    area.month = 11;
  } else {
    area.month = updated;
  }

  emit('update:year', area.year);
  emit('update:month', area.month);
};

const incrementWeek = (dir: 1 | -1) => {
  const isCrossover = start.value.getMonth() !== end.value.getMonth();
  const crossoverOffset = +isCrossover * dir;
  const updated = area.week + dir;

  if (updated >= areaMonthWeeks.value) {
    incrementMonth(1);

    area.week = 0 + crossoverOffset;
  } else if (updated < 0) {
    incrementMonth(-1);
    area.week = (areaMonthWeeks.value - 1) + crossoverOffset;
  } else {
    area.week = updated;
  }

  emit('update:week', area.week);
};

const goToThisWeek = () => {
  const diff = adt.diff(areaStartOfMonth.value, today);
  area.week = Math.ceil((diff.days / 7)) - 1;
};

const handlePreviousClick = () => {
  if (area.view === 'Year') {
    incrementYear(-1);
  } else if (area.view === 'Month') {
    incrementMonth(-1);
  } else if (area.view === 'Week') {
    incrementWeek(-1);
  }
};

const handleNextClick = () => {
  if (area.view === 'Year') {
    incrementYear(1);
  } else if (area.view === 'Month') {
    incrementMonth(1);
  } else if (area.view === 'Week') {
    incrementWeek(1);
  }
};

const handleViewChange = (e: InputEvent) => {
  if (e.target instanceof HTMLSelectElement)  {
    const val = e.target.value as AppCalendarAreaState['view'];
    if (area.view === 'Month' && val === 'Week' && area.month === today.getMonth()) {
      goToThisWeek();
    }
  
    area.view = val;
  
    emit('update:view', val);
  }
};

const handleDayClick = (day: Date) => {
  emit('day-click', day);
};

const handleDayKeydown = (e: KeyboardEvent, day: Date) => {
  if (e.key === 'Enter') {
    handleDayClick(day);
  }
};

const handleMonthClick = (month: AppCalendarMonthNumber) => {
  /** @type {AppsCalendar.MonthClickEvent} */
  const evtobj = {
    year: area.year,
    month: month,
    short: shortMonths[month],
    long: months[month]
  };
  emit('month-click', evtobj);
};

const handleMonthKeydown = (e: KeyboardEvent, month: AppCalendarMonthNumber) => {
  if (e.key === 'Enter') {
    handleMonthClick(month);
  }
};

const handleEventClick = (event: AppCalendarEvent) => {
  emit('event-click', event);
};

const handleEventKeydown = (e: KeyboardEvent, event: AppCalendarEvent) => {
  if (e.key === 'Enter') {
    e.preventDefault();
    handleEventClick(event);
  }
};

const formatter = new Intl.DateTimeFormat('en-US', { dateStyle: 'full' });
const fullDateFormat = (dt: Date) => formatter.format(dt);
</script>
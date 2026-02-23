<template>

  <section class="flex flex-direction-column bg-primary"
    :class="theme == 'dark' ? 'dark-theme' : 'light-theme'"
    style="height: 100%; min-width: 336px;">

    <div class="flex flex-direction-column flex-grow-1">
      <div class="flex flex-nowrap mb-sm p-none flex-grow-0">

        <div v-if="!hideToday && area.view !== 'Schedule'"
          class="m-none p-none flex-grow-0 h-full">
          <button class="btn h-full"
            @click="handleTodayClick">
            Today
          </button>
        </div>

        <div v-if="!hideArrows && area.view !== 'Schedule'"
          class="m-none p-none flex-grow-0 h-full">
          <div class="flex h-full">
            <button class="btn h-full"
              title="Previous"
              @click="handlePreviousClick">
              <span style="fill: var(--font-color)">
                <svg xmlns="http://www.w3.org/2000/svg"
                  height="24px"
                  viewBox="0 -960 960 960"
                  width="24px">
                  <path d="M560-240 320-480l240-240 56 56-184 184 184 184-56 56Z" />
                </svg>
              </span>
            </button>
            <button class="btn h-full"
              title="Next"
              @click="handleNextClick">
              <span style="fill: var(--font-color)">
                <svg xmlns="http://www.w3.org/2000/svg"
                  height="24px"
                  viewBox="0 -960 960 960"
                  width="24px">
                  <path d="M504-480 320-664l56-56 240 240-240 240-56-56 184-184Z" />
                </svg>
              </span>
            </button>
          </div>
        </div>

        <div v-if="!hideTitle"
          class="col text-lg m-none px-md h-full">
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
          class="col m-none p-none flex-grow-0 h-full">
          <select class="fld h-full"
            :value="area.view"
            @change="handleViewChange">
            <option>Week</option>
            <option>Month</option>
            <option>Year</option>
            <option>Schedule</option>
          </select>
        </div>

      </div>

      <!-- WEEK | MONTH -->
      <div v-if="area.view === 'Week' || area.view === 'Month'"
        class="flex flex-nowrap m-none p-none flex-grow-0">

        <div class="col m-none p-none text-center">Sun</div>
        <div class="col m-none p-none text-center">Mon</div>
        <div class="col m-none p-none text-center">Tue</div>
        <div class="col m-none p-none text-center">Wed</div>
        <div class="col m-none p-none text-center">Thu</div>
        <div class="col m-none p-none text-center">Fri</div>
        <div class="col m-none p-none text-center">Sat</div>

      </div>

      <!-- WEEK | MONTH -->
      <div v-if="area.view === 'Week' || area.view === 'Month'"
        v-for="week in weeks"
        :key="week[0].getTime()"
        class="flex flex-nowrap m-none p-none flex-grow-1">

        <div v-for="day in
          week"
          :key="day.getTime()"
          class="col m-none p-none light-border action"
          tabindex="0"
          @click="handleDayClick(day)"
          @keydown.stop="handleDayKeydown($event, day)">
          <p class="m-none p-1 has-text-right"
            style="user-select: none;">
            <span class="display-inline-flex p-sm m-sm"
              :class="{ 'bg-teal bdr-rad-sm': day.getTime() === today.getTime() }">
              {{ day.getDate() }}
            </span>
          </p>
          <article>

            <div v-for="evt in getEventsByDay(day)"
              class="event action"
              :class="evt.color || 'bg-blue'"
              style="width: 100%; height: auto; white-space: pre-wrap;"
              tabindex="0"
              @click.stop="handleEventClick(evt)"
              @keydown.stop="handleEventKeydown($event, evt)">
              <span class="flex flex-direction-column text-center">
                <span>
                  {{ evt.title }}
                </span>
                <span v-if="showSubtitle && evt.subtitle">
                  {{ evt.subtitle }}
                </span>
              </span>
            </div>

          </article>
        </div>

      </div>

      <!-- YEAR -->
      <div v-if="area.view === 'Year'"
        class="flex flex-wrap m-none p-none flex-grow-1">

        <div v-for="(month, num) in shortMonths"
          :key="month"
          class="col-four m-none p-none light-border action"
          tabindex="0"
          @click="handleMonthClick(Number(num) as AppCalendarMonthNumber)"
          @keydown.stop="handleMonthKeydown($event, Number(num) as AppCalendarMonthNumber)">
          <p class="m-none p-1 has-text-right"
            style="user-select: none;">
            <span class="display-inline-flex p-sm m-sm"
              :class="{ 'bg-teal bdr-rad-sm': area.year === today.getFullYear() && Number(num) === today.getMonth() }">
              {{ month }}
            </span>
          </p>
          <article>

            <div v-for="evt in getEventsByMonth(area.year, Number(num) as AppCalendarMonthNumber)"
              class="event action"
              :class="evt.color || 'bg-blue'"
              style="width: 100%; height: auto; white-space: pre-wrap;"
              tabindex="0"
              @click.stop="handleEventClick(evt)"
              @keydown.stop="handleEventKeydown($event, evt)">
              <span class="flex flex-direction-column text-center">
                <span>
                  {{ evt.title }}
                </span>
                <span v-if="showSubtitle && evt.subtitle">
                  {{ evt.subtitle }}
                </span>
              </span>
            </div>

          </article>
        </div>
      </div>

      <!-- SCHEDULE -->
      <div v-if="area.view === 'Schedule'">
        <article v-for="day in schedule"
          :key="day.key">
          <div class="flex mb-none p-none">

            <div class="col p-none">
              <p class="subtitle text-md mb-none">
                {{ fullDateFormat(day.date) }}
              </p>
            </div>
            <div class="col p-none">
              <div v-for="evt in day.events"
                :key="evt.id">
                <div class="event action"
                  :class="evt.color || 'bg-blue'"
                  style="width: 100%; height: auto; white-space: pre-wrap;"
                  tabindex="0"
                  @click.stop="handleEventClick(evt)"
                  @keydown.stop="handleEventKeydown($event, evt)">
                  <span class="flex flex-direction-column text-center">
                    <span>
                      {{ evt.title }}
                    </span>
                    <span v-if="showSubtitle && evt.subtitle">
                      {{ evt.subtitle }}
                    </span>
                  </span>
                </div>
              </div>
            </div>
          </div>

          <hr>
        </article>

      </div>
    </div>

  </section>

</template>

<style scoped>
.dark-theme {
  --primary-color: #171717;
  --secondary-color: #333;
  --highlight-color: #333;
  --font-color: ghostwhite;
  --label-color: rgb(200, 200, 200);
  --soft-color: rgb(175, 175, 175);
  --orange-color: #ef7521;
  --red-color: #f91f52;
  --yellow-color: #ffd100;
  --green-color: #029736;
  --link-color: #467cfb;
  --blue-color: #7a8690;
  --teal-color: #0d7dba;
  --purple-color: #b86bff;
  --light-color: #3d3d3d;
  --alt-font-color: #171717;
  --focus-border-color: #426Bff;
  --focus-shadow-color: rgba(66, 107, 255, 0.25);
}

.light-theme {
  --primary-color: #fff;
  --secondary-color: #eee;
  --highlight-color: #eee;
  --font-color: #171717;
  --label-color: rgb(85, 85, 85);
  --soft-color: rgb(175, 175, 175);
  --orange-color: #ef7521;
  --red-color: #c3002f;
  --yellow-color: #cc4100;
  --green-color: #245d38;
  --link-color: #3e8ed0;
  --blue-color: #001970;
  --teal-color: #35647e;
  --purple-color: #9426fc;
  --light-color: #dbdbdb;
  --alt-font-color: #fff;
  --focus-border-color: #485fc7;
  --focus-shadow-color: rgba(72, 95, 199, 0.25);
}

.display-inline-flex {
  display: inline-flex;
}

.bdr-rad-sm {
  border-radius: 3px;
}

.event {
  width: 100%;
  padding: .15rem;
  text-align: center;
}

.bg-transparent {
  background-color: transparent;
  color: var(--font-color);
}

.bg-primary {
  background-color: var(--primary-color);
  color: var(--font-color);
}

/* Colors to support */
.bg-orange {
  background-color: var(--orange-color);
  color: var(--alt-font-color);
}

.bg-red {
  background-color: var(--red-color);
  color: var(--alt-font-color);
}

.bg-yellow {
  background-color: var(--yellow-color);
  color: var(--alt-font-color);
}

.bg-green {
  background-color: var(--green-color);
  color: var(--alt-font-color);
}

.bg-link {
  background-color: var(--link-color);
  color: var(--alt-font-color);
}

.bg-blue {
  background-color: var(--blue-color);
  color: var(--alt-font-color);
}

.bg-teal {
  background-color: var(--teal-color);
  color: var(--alt-font-color);
}

.bg-purple {
  background-color: var(--purple-color);
  color: var(--alt-font-color);
}

.bg-light {
  background-color: var(--light-color);
  color: var(--alt-font-color);
}

.box {
  padding: 1.25rem;
}

.text-green {
  color: var(--green-color);
}

.svg-green {
  fill: var(--green-color);
}

.text-red {
  color: var(--red-color);
}

.svg-red {
  fill: var(--red-color);
}

.text-dark {
  color: var(--alt-font-color);
}

.svg-dark {
  fill: var(--secondary-color);
}

.text-bold {
  font-weight: bold;
}

.btn {
  background-color: var(--primary-color);
  border: 1px solid var(--light-color);
  padding: 2px;
}

.btn-white {
  border: 1px solid var(--primary-color);
  padding: 2px;
}

.fld {
  background-color: var(--primary-color);
  border: 1px solid var(--light-color);
  padding: 2px;
}

.h-full {
  height: 100%;
}

.bg-white {
  background-color: var(--primary-color);
}

.corners {
  border-radius: 6px;
}

.p-none {
  padding: 0;
}

.p-sm {
  padding: .25rem;
}

.pb-sm {
  padding-bottom: .25rem;
}

.p-md {
  padding: .75rem;
}

.px-md {
  padding-left: .75rem;
  padding-right: .75rem;
}

.p-lg {
  padding: 1.5rem;
}

.m-none {
  margin: 0;
}

.m-sm {
  margin: .25rem;
}

.mb-none {
  margin-bottom: 0;
}

.mb-sm {
  margin-bottom: .25rem;
}

.mb-md {
  margin-bottom: .75rem;
}

.light-border {
  border: 1px solid var(--light-color);
}

.flex {
  display: flex;
}

.col {
  flex-grow: 1;
  flex-shrink: 1;
  flex-basis: 0;
}

.col-four {
  flex: none;
  width: 25%;
}

.flex-vert-center {
  align-items: center;
}

.flex-direction-column {
  flex-direction: column;
}

.flex-nowrap {
  flex-wrap: nowrap;
}

.flex-wrap {
  flex-wrap: wrap;
}

.flex-justify-center {
  justify-content: center;
}

.flex-justify-between {
  justify-content: space-between;
}

.flex-align-center {
  align-items: center;
}

.flex-grow-1 {
  flex-grow: 1;
}

.flex-grow-0 {
  flex-grow: 0;
}

.text-sm {
  font-size: .75rem;
}

.text-lg {
  font-size: 1.5rem;
}

.text-center {
  text-align: center;
}

.action {
  cursor: pointer;
}
</style>

<script setup lang="ts">
import { computed, reactive, watch } from "vue";

import type { PropType } from "vue";
import { useRouter } from "vue-router";

interface AppCalendarAreaState {
  view: 'Week' | 'Month' | 'Year' | 'Schedule';
  year: number;
  month: AppCalendarMonthNumber;
  week: number;
};

export interface AppCalendarEvent {
  id: string;
  start: string;
  title: string;
  subtitle?: string;
  color?: string;
};

type AppCalendarMonthNumber = 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11;

const props = defineProps({
  theme: String as PropType<'light' | 'dark'>,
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
  add: (dt: Date, { days }: { days: number }) => {
    const date = new Date(dt);
    date.setDate(date.getDate() + (days));
    return date;
  },
  toJSON: (dt: Date) => {
    return dt.toJSON();
  },
  fromString: (str: string) => {
    const dt = new Date(str);
    return dt;
  },
  diff: (one: Date, two: Date) => {
    const larger = one > two ? one : two;
    const smaller = one < two ? one : two;

    const utcL = Date.UTC(larger.getFullYear(), larger.getMonth(), larger.getDate());
    const utcS = Date.UTC(smaller.getFullYear(), smaller.getMonth(), smaller.getDate());

    const milliseconds = utcL - utcS;
    const seconds = parseFloat((milliseconds / 1000).toFixed(2));
    const minutes = parseFloat((seconds / 60).toFixed(2));
    const hours = parseFloat((minutes / 60).toFixed(2));
    const days = parseFloat((hours / 24).toFixed(2));

    return { days, hours, minutes, seconds, milliseconds };
  },

  startOfWeek: (dt: Date) => {
    const st = new Date(dt.getFullYear(), dt.getMonth(), dt.getDate());
    st.setDate(dt.getDate() - dt.getDay());
    return st;
  },
  endOfWeek: (dt: Date) => {
    const end = new Date(dt.getFullYear(), dt.getMonth(), dt.getDate());
    end.setDate(dt.getDate() + (6 - dt.getDay()));
    return end;
  },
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
  const todayString = adt.toJSON(new Date());
  const datestrings = [...new Set(sortedEvents.value.map(evt => adt.toJSON(adt.fromString(evt.start))))].filter(str => str > todayString);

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

const handleViewChange = (e: Event) => {
  if (e.target instanceof HTMLSelectElement) {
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
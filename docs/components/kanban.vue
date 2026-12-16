<template>
  <div class="kanban">
    <div class="toolbar">
      <span class="toolbar-title">Task Board</span>
      <label class="toolbar-action">
        <input v-model="animation" type="checkbox" @change="toggleAnimation" />
        Animation
      </label>
      <button class="toolbar-action" type="button" @click="reset">Reset</button>
    </div>

    <div class="board">
      <section v-for="(column, index) in columns" :key="column.id" class="column">
        <header class="column-header">
          <span class="column-dot" :style="{ background: column.color }"></span>
          <span class="column-title">{{ column.title }}</span>
          <span class="column-count">{{ column.tasks.length }}</span>
        </header>

        <div :ref="(el) => setColumnEl(el, index)" class="column-body" :data-column-id="column.id">
          <article
            v-for="task in column.tasks"
            :key="task.id"
            class="card"
            :class="`tag-${task.tag}`"
            :data-id="task.id"
          >
            <span class="handle" title="Drag handle">⠿</span>
            <div class="card-main">
              <span class="card-title">{{ task.title }}</span>
              <span class="card-meta">{{ task.id }} · {{ task.tag }}</span>
            </div>
          </article>
        </div>
      </section>
    </div>

    <div class="log">
      <div class="log-header">
        <span>Event log</span>
        <button type="button" @click="logs = []">Clear</button>
      </div>
      <ul v-if="logs.length" class="log-list">
        <li v-for="(entry, i) in logs" :key="i">
          <span class="log-event">{{ entry.event }}</span>
          <span class="log-detail">{{ entry.detail }}</span>
        </li>
      </ul>
      <p v-else class="log-empty">Drag a task to see events fire here.</p>
    </div>
  </div>
</template>

<script setup>
import { inject, nextTick, onMounted, onUnmounted, ref } from 'vue';

const initialColumns = () => [
  {
    id: 'todo',
    title: 'To Do',
    color: '#e0a458',
    tasks: [
      { id: 'T-101', title: 'Design landing page', tag: 'design' },
      { id: 'T-102', title: 'Write API docs', tag: 'docs' },
      { id: 'T-103', title: 'Set up CI pipeline', tag: 'dev' },
      { id: 'T-104', title: 'Refactor auth module', tag: 'dev' },
    ],
  },
  {
    id: 'doing',
    title: 'In Progress',
    color: '#5b8ff9',
    tasks: [
      { id: 'T-201', title: 'Build dashboard charts', tag: 'dev' },
      { id: 'T-202', title: 'Review pull requests', tag: 'review' },
    ],
  },
  {
    id: 'done',
    title: 'Done',
    color: '#57bbb4',
    tasks: [{ id: 'T-301', title: 'Kickoff meeting', tag: 'docs' }],
  },
];

const columns = ref(initialColumns());
const animation = ref(true);
const logs = ref([]);
const columnEls = [];
const instances = [];

let Sortable;

function setColumnEl(el, index) {
  if (el) columnEls[index] = el;
}

function pushLog(event, detail) {
  logs.value.unshift({ event, detail });
  if (logs.value.length > 8) logs.value.pop();
}

function columnId(el) {
  return el && el.dataset ? el.dataset.columnId : '?';
}

function syncTasks(evt) {
  // oldIndex/newIndex are -1 when dragging across columns (see callbacks doc),
  // so locate the task by the real node's data-id and anchor on evt.target.
  const id = evt.node && evt.node.dataset && evt.node.dataset.id;
  if (!id) return;

  let task;
  let from = null;
  for (const column of columns.value) {
    const idx = column.tasks.findIndex((t) => t.id === id);
    if (idx > -1) {
      task = column.tasks[idx];
      from = column;
      break;
    }
  }
  if (!from || !task) return;

  const to = columns.value.find((c) => c.id === columnId(evt.to));
  if (!to) return;

  const fromIdx = from.tasks.indexOf(task);
  from.tasks.splice(fromIdx, 1);

  const targetId = evt.target && evt.target.dataset && evt.target.dataset.id;
  const targetIdx = to.tasks.findIndex((t) => t.id === targetId);

  let insertAt;
  if (targetIdx > -1 && targetId !== id) {
    // relative < 0: before the target; otherwise after it
    insertAt = evt.relative < 0 ? targetIdx : targetIdx + 1;
  } else if (evt.newIndex >= 0) {
    // dropped on the placeholder / empty space — newIndex is usable here
    insertAt = evt.newIndex;
  } else {
    insertAt = to.tasks.length;
  }
  to.tasks.splice(insertAt, 0, task);

  pushLog('onDrop', `${from.id}(${fromIdx}) → ${to.id}(${insertAt}) [#${task.id}]`);
}

function createInstances() {
  columnEls.forEach((el) => {
    if (!el) return;
    instances.push(
      new Sortable(el, {
        group: { name: 'kanban' },
        draggable: '.card',
        handle: '.handle',
        chosenClass: 'chosen',
        placeholderClass: 'placeholder',
        ghostClass: 'ghost',
        animation: 200,
        easing: 'ease-out',
        swapOnDrop: false,
        removeCloneOnDrop: true,
        dropOnAnimationEnd: true,
        onDrop: (evt) => {
          // Cross-column drops fire on both lists; the source one has
          // newIndex -1. Only sync on the target side to avoid double moves.
          if (evt.newIndex < 0) return;

          syncTasks(evt);
        },
      })
    );
  });
}

function destroyInstances() {
  instances.forEach((instance) => instance.destroy());
  instances.length = 0;
}

function toggleAnimation() {
  const duration = animation.value ? 200 : 0;
  instances.forEach((instance) => instance.option('animation', duration));
}

function reset() {
  destroyInstances();
  columns.value = initialColumns();
  logs.value = [];
  nextTick(createInstances);
}

onMounted(() => {
  Sortable = inject('Sortable');
  createInstances();
});

onUnmounted(destroyInstances);
</script>

<style scoped>
.kanban {
  --card-bg: var(--vp-c-bg);
  --card-border: var(--vp-c-divider);
  --column-bg: var(--vp-c-bg-soft);
  --text-2: var(--vp-c-text-2);
}

:global(html.dark .kanban) {
  --card-bg: #1f1f1f;
  --card-border: rgba(255, 255, 255, 0.14);
  --column-bg: #171717;
}

.toolbar {
  display: flex;
  align-items: center;
  gap: 16px;
  margin-bottom: 16px;
  flex-wrap: wrap;
}

.toolbar-title {
  font-weight: 600;
  margin-right: auto;
}

.toolbar-action {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  color: var(--text-2);
  cursor: pointer;
}

.toolbar-action button,
.log-header button {
  border: 1px solid var(--card-border);
  border-radius: 5px;
  background: var(--card-bg);
  color: var(--vp-c-text-1);
  padding: 4px 10px;
  cursor: pointer;
  font-size: 12px;
}

.board {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 14px;
}

.column {
  background: var(--column-bg);
  border: 1px solid var(--card-border);
  border-radius: 8px;
  padding: 10px;
  min-width: 0;
}

.column-header {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 2px 4px 10px;
}

.column-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex: none;
}

.column-title {
  font-weight: 600;
  font-size: 14px;
}

.column-count {
  margin-left: auto;
  font-size: 12px;
  color: var(--text-2);
  background: var(--card-bg);
  border-radius: 10px;
  padding: 1px 8px;
}

.column-body {
  height: 100%;
  min-height: 120px;
}

.card {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px;
  margin-bottom: 8px;
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-left: 3px solid var(--tag-color, #888);
  border-radius: 6px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
}

.tag-design {
  --tag-color: #e0a458;
}
.tag-docs {
  --tag-color: #9254de;
}
.tag-dev {
  --tag-color: #5b8ff9;
}
.tag-review {
  --tag-color: #57bbb4;
}

.handle {
  cursor: move;
  color: var(--text-2);
  font-size: 16px;
  user-select: none;
  flex: none;
}

.card-main {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.card-title {
  font-size: 13px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.card-meta {
  font-size: 11px;
  color: var(--text-2);
  margin-top: 2px;
}

.column-body:empty::before {
  content: 'Drop tasks here';
  display: block;
  text-align: center;
  font-size: 12px;
  color: var(--text-2);
  padding: 32px 0;
  border: 1px dashed var(--card-border);
  border-radius: 6px;
}

.chosen {
  box-shadow: 0 0 0 2px #1984ff;
}

.placeholder {
  opacity: 0.4;
  background: rgba(25, 132, 255, 0.12);
}

.ghost {
  opacity: 0.8;
}

.log {
  margin-top: 18px;
  border: 1px solid var(--card-border);
  border-radius: 8px;
  padding: 10px 12px;
}

.log-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 13px;
  font-weight: 600;
  margin-bottom: 8px;
}

.log-list {
  list-style: none;
  margin: 0;
  padding: 0;
  font-size: 12px;
  font-family: var(--vp-font-family-mono);
}

.log-list li {
  display: flex;
  gap: 10px;
  padding: 3px 0;
  border-bottom: 1px solid var(--card-border);
}

.log-event {
  color: #1984ff;
  min-width: 78px;
}

.log-detail {
  color: var(--text-2);
}

.log-empty {
  font-size: 12px;
  color: var(--text-2);
  margin: 0;
}

@media (max-width: 640px) {
  .board {
    grid-template-columns: 1fr;
  }
}
</style>

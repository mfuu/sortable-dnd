<template>
  <div ref="listRef" class="list-group col nested-sortable">
    <div class="item nested-1">
      Item 1.1
      <div class="list-group nested-sortable">
        <div class="item nested-2">Item 2.1</div>
        <div class="item nested-2">
          Item 2.2
          <div class="list-group nested-sortable">
            <div class="item nested-3">Item 3.1</div>
            <div class="item nested-3">Item 3.2</div>
            <div class="item nested-3">Item 3.3</div>
            <div class="item nested-3">Item 3.4</div>
          </div>
        </div>
        <div class="item nested-2">Item 2.3</div>
        <div class="item nested-2">Item 2.4</div>
      </div>
    </div>
    <div class="item nested-1" style="">Item 1.2</div>
    <div class="item nested-1" style="">Item 1.3</div>
    <div class="item nested-1">
      Item 1.4
      <div class="list-group nested-sortable">
        <div class="item nested-2">Item 2.1</div>
        <div class="item nested-2">Item 2.2</div>
        <div class="item nested-2">Item 2.3</div>
        <div class="item nested-2">Item 2.4</div>
      </div>
    </div>
    <div class="item nested-1">Item 1.5</div>
  </div>
</template>

<script setup>
import { inject, onMounted, onUnmounted, ref } from 'vue';

const dnd = ref();
const listRef = ref();

onMounted(() => {
  const Sortable = inject('Sortable');
  dnd.value = new Sortable(listRef.value, {
    draggable: '.item',
    chosenClass: 'chosen',
    onChoose: (evt) => {
      console.log('choose', evt);
    },
    onDrop: (evt) => {
      console.log('drop', evt);
    },
  });
});

onUnmounted(() => {
  dnd.value.destroy();
});
</script>

<style scoped>
.list-group {
  --nested-1-bg: var(--vp-c-bg-soft);
  --nested-2-bg: color-mix(in srgb, var(--vp-c-bg-soft) 88%, #000);
  --nested-3-bg: color-mix(in srgb, var(--vp-c-bg-soft) 76%, #000);
}

:global(html.dark .list-group) {
  --nested-1-bg: color-mix(in srgb, var(--vp-c-bg-soft) 88%, #fff);
  --nested-2-bg: color-mix(in srgb, var(--vp-c-bg-soft) 70%, #fff);
  --nested-3-bg: color-mix(in srgb, var(--vp-c-bg-soft) 52%, #fff);
}

.item {
  position: relative;
  display: block;
  padding: 0.75rem 1.25rem;
  margin-bottom: -1px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 5px;
  box-shadow: 0px 2px 5px -2px #57bbb4;
  color: var(--vp-c-text-1);
}

.chosen {
  box-shadow: 0px 0px 5px 1px #1984ff;
}

.nested-1 {
  background-color: var(--nested-1-bg);
}

.nested-2 {
  background-color: var(--nested-2-bg);
}

.nested-3 {
  background-color: var(--nested-3-bg);
}

.nested-1,
.nested-2,
.nested-3 {
  margin-top: 5px;
}
</style>

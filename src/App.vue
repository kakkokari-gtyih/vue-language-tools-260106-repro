<template>
  <div>
    <Comp1 ref="comp1Ref" :someProps="someProps" />
    <div style="position: fixed; top: 10px; right: 10px; background: white; padding: 5px; border: 1px solid black;">
      Some State exposed from Comp1: {{ isCenterElVisible ? 'True' : 'False' }}
    </div>
  </div>
</template>

<script setup lang="ts">
import { useTemplateRef, computed, ref } from 'vue';
import Comp1 from './components/Comp1.vue';

const comp1Ref = useTemplateRef('comp1Ref');
const isCenterElVisible = computed(() => {
  if (comp1Ref.value != null) {
    return comp1Ref.value.someExpose;
  }
  return false;
});

const someProps = ref('foo');
</script>

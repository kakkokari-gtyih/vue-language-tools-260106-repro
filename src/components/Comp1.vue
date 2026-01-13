<template>
    <div style="background-color: #aff; min-height: 20vh">
        comp1
        <button @click="someExpose = !someExpose">Toggle Expose Value (currently: {{ someExpose }})</button>
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const props = defineProps<{
    someProps?: string;
}>();

const someExpose = ref(false);

defineExpose({
    someExpose,
});
</script>

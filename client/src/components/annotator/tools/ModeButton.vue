<template>
  <div>
    <i
      v-tooltip.right="name"
      class="fa fa-x"
      :class="icon"
      :style="{ color: iconColor }"
      role="button"
      tabindex="0"
      @click="click(execute, disabled)"
      @keydown.enter="click(execute, disabled)"
      @keydown.space.prevent="click(execute, disabled)"
    />
    <br>
  </div>
</template>
<script setup>
import { ref, computed, watch } from 'vue'
import { useButton } from "@/composables/toolBar/button";

const { iconColor, click } = useButton();

const mode = defineModel('mode', { type: String, required: true });

const name = ref("Mode: "+mode.value);

const icon = computed(() => {
  if (mode.value === 'segment') return 'fa-pencil-square-o';
  if (mode.value === 'label') return 'fa-tags';
  return '';
});


watch(
   mode, 
   (newVal) => {
        name.value = "Mode: " + newVal;
    }
);

const next = () => {
  if (mode.value === "segment") return "label";
  return "segment";
};

const execute = () => {
  mode.value = next();
};

</script>

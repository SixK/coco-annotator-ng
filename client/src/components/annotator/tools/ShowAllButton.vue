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
import { ref, inject } from 'vue'
import { useButton } from "@/composables/toolBar/button";

const { iconColor, click } = useButton();

const { showAll } = inject('annotator');

const name =  ref("Show All");
const icon = ref("fa-eye");

const execute = () => {
    showAll();
}

</script>

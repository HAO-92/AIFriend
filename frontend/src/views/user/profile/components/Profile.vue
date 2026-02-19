<script setup>
import {ref, watch} from "vue";

const props = defineProps(['profile'])
const myProfile = ref(props.profile)

watch(()=>props.profile,newVal=>{
    myProfile.value = newVal
})
defineExpose({
  myProfile,
})
</script>

<template>
  <filedset class="filedset">
    <label class="label text-base">简介</label>
    <textarea v-model="myProfile" rows="10" class="textarea w-108"></textarea>
  </filedset>
</template>

<style scoped>

</style>
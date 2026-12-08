<script setup>
import { ref, watch } from 'vue'

const question = ref('')
const answer = ref('答案')
const loading = ref(false)

// 侦听器
watch(question, (newValue, oldValue) => {
  if(newValue.includes('?')){
    loading.value = true;
    answer.value = '正在思考...'
    setTimeout(() => {
      answer.value = 'Yes'
    }, 1000)
  }
})
</script>

<template>
  <div id="app">
    <!-- 侦听器 -->
     <div>提问问题:<input type="text" v-model="question" :disabled="loading"></div>
     <div>{{ answer }}</div>
  </div>
</template>

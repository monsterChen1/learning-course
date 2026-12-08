<script setup>
import { ref } from 'vue'
const text = ref('Monster')
const message = ref('')
const checked = ref(false)
const picked = ref('请选择')
const selected = ref('请选择')
</script>

<template>
  <div id="app">
    <!-- v-model -->
    <!-- 手动实现双向绑定 -->
    <input type="text" :value="text" @input="event => {
      console.log(event.target.value)
      text = event.target.value
    }">
    <!-- 使用v-model实现数据的双向绑定 -->
    <input type="text" v-model="text">

    <!-- 文本 -->
    <p>{{ message }}</p>
    <input type="text" v-model="message">

    <!-- 复选框 -->
    <div>{{ checked }}</div>
    <label for="checkbox1">True/False<input type="checkbox" id="checkbox1" v-model="checked"></label>
    <label for="checkbox2">1/0<input type="checkbox" id="checkbox2" v-model="checked" true-value="1" false-value="0"></label>
    
    <!-- 单选框 -->
    <div>{{ picked }}</div>
    <label for="radio1">选项1<input type="radio" id="radio1" value="option1" v-model="picked"></label>
    <label for="radio2">选项2<input type="radio" id="radio2" value="option2" v-model="picked"></label>

    <!-- 下拉框 -->
     <div>{{ selected }}</div>
     <select v-model="selected">
       <option value="male">男</option>
       <option value="female">女</option>
     </select>

     <!-- 修饰符 -->
    <div>.lazy懒更新：<input type="text" v-model.lazy="message"></div>
    <div>.number数字类型：<input type="text" v-model.number="message"></div>
    <div>.trim去除首尾空格：<input type="text" v-model.trim="message"></div>
  </div>
</template>
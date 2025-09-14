<template>
  <div class="app">
    <h1>大家好啊啊啊</h1>
    <Person></Person>
  </div>
</template>

<script lang="ts">
import Person from './components/Person.vue'

export default {
  name: 'App',
  components: {   // 注册组件
    Person
  }
}
</script>

<style scoped>
.app {
  background-color: skyblue;
  box-shadow: 0 0 10px;
  border-radius: 10px;
  padding: 20px;
}
</style>

<template>
  <div class="app">
    <h2>姓名:{{ name }}</h2>
    <h2>年龄:{{ age }}</h2>
    <button @click="changeName">修改名称</button>
    <button @click="changeAge">修改年龄</button>
    <button @click="showTel">展示联系方法</button>
  </div>
</template>

<script lang="ts">
export default {
  name: 'Person',
  setup() {
    // console.log(this)  // setup函数中的this是undefined
    // 数据，原来是写在data中的，此时的name、age、tel都不是响应式的数据
    let name = "张三"
    let age = 18  // 注意：此时的age不是响应式的
    let tel = '18888888888'   // 注意：此时的tel不是响应式的

    // 方法
    function changeName() {
      console.log(1)  // 注意：这样修改name，页面是没有变化
      name = "zhang-san";  // name确实修改了，但是name不是响应式的
    }

    function changeAge() {
      console.log(2)
      age += 1
    }

    function showTel() {
      console.log(3)
      alert(tel)
    }

    return { name, age, changeName, changeAge, showTel }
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

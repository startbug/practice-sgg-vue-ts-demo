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
  data() {
    return {
      name: "张三",
      age: 18,
      tel: '18888888888'
    }
  },
  methods: {
    showTel() {
      alert(this.tel);
    },
    changeName() {
      this.name = "shang-san"
    },
    changeAge() {
      this.age += 1
    }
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

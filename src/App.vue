<template>
  <div>
    <h1 :style="{ color: textColor }">{{ appName }}</h1>
    <p>Welcome to the {{ appName }}</p>
    <img :src="imageUrl" alt="" width="300" height="300" />
    <br /><br />
    <button @click="changeImage">Change Image</button>
    <button @click="changeName">Click Me</button>
    <p>Count: {{ count }}</p>
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
    <br /><br />
    <button @click="changeTheme">Change Theme</button>
    <p>Current Theme: {{ isDarkTheme ? "Dark" : "Light" }}</p>
  </div>
</template>

<script setup>
import { ref } from "vue";
const appName = ref("Student Management System");

function changeName() {
  appName.value = "Vue MasterClass";
}

const count = ref(0);

function increment() {
  count.value++;
}

function decrement() {
  count.value--;
}
const isDarkTheme = ref(false);
function changeTheme() {
  isDarkTheme.value = !isDarkTheme.value;
}

const imageUrl = ref("https://picsum.photos/250?random=1");

function changeImage() {
  imageUrl.value = "https://picsum.photos/250?random=2";
}

const textColor = ref("red");

const pageStyle = computed(()=>{
  return{
backgroundColor: isdarkTheme.value ? "black" : "white",

    color: isdarkTheme.value ? "white" : "black",

    minHeight: "100vh",

    padding: "20px"
    
    
  }
    
  
})
</script>

<style scoped>
h1 {
  color: red;
}
div {
  background: #fff;
}
</style>

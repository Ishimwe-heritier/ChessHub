<template>
  <div id="app">

    
    <ChessBoard />
  </div>
</template>

<script>

import ChessBoard from './components/ChessBoard.vue'

export default {
  name: 'App',
  components: {
    ChessBoard
  }
}
</script>

<style>
#app {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 50px;
  font-family: Arial, sans-serif;
  background-color: black;
  color: white; 
  
  min-height: 100vh;
}
h1 {
  margin-bottom: 20px;
}
</style>

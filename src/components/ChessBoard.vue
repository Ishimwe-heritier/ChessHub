<template>
  <div class="board">
    <div
      v-for="i in 64"
      :key="i"
      :class="['square', (Math.floor((i-1)/8) + (i-1) % 8) % 2 === 0 ? 'light' : 'dark']">
    </div>
  </div>
</template>

<script>
export default {
  name: "ChessBoard",
};
</script>

<style scoped>
.board {
  display: grid;
  grid-template-columns: repeat(8, 60px);
  grid-template-rows: repeat(8, 60px);
  border: 2px solid #333;
}
.square {
  width: 60px;
  height: 60px;
}
.light {
  background-color: #eeeed2;
}
.dark {
  background-color: #769656;
}
</style>

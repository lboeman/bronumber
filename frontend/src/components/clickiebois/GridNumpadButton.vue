<script>
  export default {
    props: [
      'primary',
      'alpha',
    ],
    data() {
      return {
        width: 50,
        height: 50,
      }
    },
    methods: {
      clicked() {
        this.$emit("pressed", this.primary);
        console.log(this.primary);
      },
    },
  }
</script>
<template>
    <button @click="clicked" class="key">
      <span class="button-digit">{{primary}}</span>
      <span class="button-alpha">{{alpha}}</span>
    </button>
</template>

<style>
@media (min-width: 1024px) {
  .about {
    min-height: 100vh;
    display: flex;
    align-items: center;
  }
}
.button-digit {
  fill: #fff;
  display: block;
  font-size: 2em;
}
.button-alpha {
  fill: #fff;
}
button.key {
  display: grid-item;
  aspect-ratio: 2/1;
}
</style>

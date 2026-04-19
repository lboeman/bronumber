<script>
  export default {
    props: {
      num: Number,
      alpha: String
    },
    data() {
      return {
        width: 50,
        height: 50,
      }
    },
    methods: {
      clicked() {
        this.$emit("pressed", this.num);
        console.log(this.num);
      },
    },
    emits: ["clicked"]
  }
</script>
<template>
  <div class="about">
    <h1>This is an about page</h1>
    <svg @click="clicked()">
      <rect
        :width="width"
        :height="height"
        rx="10"
        stroke="#666"
        stroke-width="3"
      />
      <text class="button-digit" x="20" y="25">{{num}}</text>
      <text class="button-alpha" x="15" y="40">{{alpha}}</text>
    </svg>
  </div>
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
}
.button-alpha {
  fill: #fff;
}
</style>

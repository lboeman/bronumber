<script>
  export default {
    props: [
      'primary',
      'alpha',
      'x',
      'y'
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
    computed: {
      getTranslate() {
        return `translate(${this.x * this.width}, ${this.y * this.height})`;
      }
    }
  }
</script>
<template>
    <g :transform="getTranslate" @click="clicked()">
      <rect
        :width="width"
        :height="height"
        rx="10"
        stroke="#666"
        stroke-width="3"
      />
      <text class="button-digit" x="20" y="25">{{primary}}</text>
      <text class="button-alpha" x="15" y="40">{{alpha}}</text>
    </g>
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

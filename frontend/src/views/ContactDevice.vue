<script>
  import NumpadButton from "@/components/clickiebois/NumpadButton.vue";

  const KEYLAG = 1000; // Time in ms before the stack is processed

  export default {
    components: {
      NumpadButton,
    },
    data() {
      return {
        buttonStack: [], // Store the pressed buttons
        timeout: null, // Timeout
        buttons: [
          {primary: 1, secondary: "_,@"},
          {primary: 2, secondary: "abc"},
          {primary: 3, secondary: "def"},
          {primary: 4, secondary: "ghi"},
          {primary: 5, secondary: "jkl"},
          {primary: 6, secondary: "mno"},
          {primary: 7, secondary: "pqrs"},
          {primary: 8, secondary: "tuv"},
          {primary: 9, secondary: "wxyz"},
          {primary: "*", secondary:"\u2423"},
          {primary: 0, secondary:"+^"},
          {primary: "#", secondary:""}
        ],
      }
    },
    methods: {
      getButtonX(index) {
        // get the column of the button
        return ( index % 3);
      },
      getButtonY(index) {
        // get the row of for the button
        return Math.floor(index/3);
      },
      emitSelection(selection) {
        console.log(selection);
      },
      handleButtonPress(primary) {
        if (this.timeout) {
        } else {
          clearTimeout(this.timeout);
        }
        console.log("caught pressed with num ", primary);
      }
    }
  }
</script>
<template>
  <svg width="300" height="300">
    <template v-for="(button, index) in buttons">
      <NumpadButton
        @pressed="handleButtonPress"
        :num="button.primary"
        :alpha="button.secondary"
        :x="getButtonX(index)"
        :y="getButtonY(index)"
      />
    </template>
  </svg>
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

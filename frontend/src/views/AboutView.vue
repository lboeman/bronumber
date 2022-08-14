<script>
  import NumpadButton from "@/components/NumpadButton.vue";
  import Numberthing from "@/components/clickiebois/NumpadButton.vue";

  export default {
    components: {
      NumpadButton,
      Numberthing
    },
  }
</script>
<template>
  <div class="about">
    <h1>This is an about page</h1>
    <NumpadButton :num="1" :alpha="'abc'"/>
    <Numberthing :num="1" :alpha="'abc'"/>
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

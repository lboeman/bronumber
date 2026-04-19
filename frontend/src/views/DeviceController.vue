<script>
import Keyboard from "@/views/Keyboard.vue";
import TextScreen from "@/components/TextScreen.vue";


export default {
  components: {
    Keyboard,
    TextScreen
  },
  data() {
    return {
      buffer: [],
      index: 0,
    }
  },
  methods: {
    handleKeyboardInput(key) {
        console.log("Got keyboard input: ", key);
        this.buffer.splice(this.index, 0, key);
        this.index++;
    },
    handleControlInput(key) {
        console.log("Got control input: ", key);
        let newIndex = this.index;
        if (key == 'l') {
          newIndex = this.index - 1;
        }
        if (key == "r") {
          newIndex = this.index + 1;
        }
        if (newIndex > this.buffer.length) {
            newIndex = this.buffer.length;
        } else if (newIndex < 0) {
            newIndex = 0;
        }
        this.index = newIndex;
    }
  },
  computed: {
    textAreaContent() {
      return this.buffer.join("");
    }
  }
}
  
</script>
<template>
    <TextScreen :text="textAreaContent" :cursorIndex="index">
    </TextScreen>
    <Keyboard
      @keyboardInput="handleKeyboardInput"
      @keyboardControl="handleControlInput">
    </Keyboard>
</template>

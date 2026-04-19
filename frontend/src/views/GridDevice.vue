<script>
  /* Component represents the keyboard/numpad. It organizes keys and handles key presses.
   * After a short pause, or when a new key is pressed will emit the selection the user
   * made. Emits "keyboardInput" and "keyboardControl" events, that should be consumed
   * and acted upon accordingly.
   */

  import NumpadButton from "@/components/clickiebois/GridNumpadButton.vue";

  const KEYLAG = 1000; // Time in ms before the stack is processed

  export default {
    components: {
      NumpadButton,
    },
    emits:["keyboardInput", "keyboardControl"],
    data() {
      return {
        buttonStack: [], // Store the pressed buttons
        timeout: null, // Timeout
        controlCommands: { // a list of special command keys for cursor control and editing
          "l": "left",
          "-": "enter",
          "r": "right",
          "u": "up",
          "d": "down",
          "D": "delete"
        },
        buttons: [
          {primary: "", secondary: null},
          {primary: "u", secondary: null},
          {primary: "", secondary: null},
          {primary: "l", secondary: null},
          {primary: "-", secondary: null},
          {primary: "r", secondary: null},
          {primary: "D", secondary: null},
          {primary: "d", secondary: null},
          {primary: "", secondary: null},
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
      getSelection(primary, count) {
        // first, get the set of "secondary" keys that could be selected
        let secondaryOptions = null;
        for (let button of this.buttons) {
          if (button.primary == primary) {
            secondaryOptions = button.secondary;
            break;
          }
        }
        if (secondaryOptions === null) {
          console.error("Got unrecognized key press");
        } else {
          const charArray = [primary].concat([...secondaryOptions]);
          const selection = charArray[count % charArray.length];
          return selection
        }
      },
      emitSelection(primary, count) {
        let selection = this.getSelection(primary, count); 
        console.log(selection)
        this.$emit("keyboardInput", selection);
      },
      processStack() {
        /* Process the buttonStack. Should count the number of same "primary" button
         * presses, and use the count to index into an array of potential characters
         * (e.g. finding 2 "1"s in the stack has us look at the second index, in the
         * array [1, '_', ',', '@'], build from the buttons array above). 
         */
        
        let stackLength = this.buttonStack.length;
        if (stackLength > 0) {
          // First get stack length, so that if something has been added between timer
          // firing and execution we're not also  processing that. This is a naive 
          // approach, but I think it will work to start.
          let toProcess = this.buttonStack.slice(0, stackLength);
          this.buttonStack = this.buttonStack.slice(stackLength);
          
          // start count at 0 for 0 based indexing
          let count = 0;
          let initialChar = toProcess[0];
          for (let i = 1; i < toProcess.length; i++) {
              if (toProcess[i] == initialChar) {
                  // if the character was repeated, increment count
                  count++;
              } else {
                  // Character changed, so emit the selection, and reset to process
                  // The next character if one exists. Ideally, the stack would be
                  // the all the same character all the time, but with a timeout
                  // there's potential for gremlins to sneak in.
                  this.emitSelection(initialChar, count);
                  count = 0;
                  initialChar = toProcess[i];
              }
          }
          this.emitSelection(initialChar, count);
        }
      },
      emitControlCommand(commandChar) {
        // Emits a control command such as enter, cursor forward, cursor back, delete
        console.log("Got control char: ", commandChar);
        this.$emit("keyboardControl", commandChar);
      },
      handleButtonPress(primary) {
        /* Handle a button press. We're emulating a flip phone here, so basically
         * if the user pressed the same button twice, they are scrolling through the
         * options on that key. So we want to keep track of the key presses and set
         * a timeout to use the selected character if they pause typing for a moment.
         */
        clearTimeout(this.timeout);
        if (primary in this.controlCommands) {
            // If a control command was entered, immediately process the stack
            this.processStack();
            this.emitControlCommand(primary);
        } else { 
          if (this.buttonStack.length > 0) {
            let lastPressed = this.buttonStack[this.buttonStack.length - 1];
            if (primary != lastPressed) {
              // If a new key was pressed, process the stack, then push a new key.
              this.processStack();
            }
          }
          // TODO check for special "continue" keys.
          this.buttonStack.push(primary);
          this.timeout = setTimeout(this.processStack, KEYLAG);
        }
      }
    }
  }
</script>
<template>
  <div class="grid-keyboard">
    <template v-for="(button, index) in buttons">
      <NumpadButton
        @pressed="handleButtonPress"
        :primary="button.primary"
        :alpha="button.secondary"
        :x="getButtonX(index)"
        :y="getButtonY(index)"
      />
    </template>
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
div.grid-keyboard {
  display: grid;
}
.button-digit {
  fill: #fff;
}
.button-alpha {
  fill: #fff;
}
</style>

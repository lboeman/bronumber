<script>
export default {
  props: [
    "text",
    "cursorIndex",
  ],
  computed: {
    workspaceContent(){
      let firstSliceEnd = this.cursorIndex ?? 0;
      let secondSliceStart = firstSliceEnd;
      let cursorContent = " ";
        
      let  firstPart = this.text.slice(0, firstSliceEnd);
      if (firstSliceEnd < this.text.length ?? 0) {
        cursorContent = this.text[firstSliceEnd];
      }
      let secondPart = this.text.slice(secondSliceStart+1);
      return `${this.cursorIndex}${firstPart}<span class="cursor">${ cursorContent }</span>${secondPart}`;
    }
  }
}
</script>
<template>
    <pre v-html="workspaceContent"></pre>
</template>
<style>
pre {
  border: 1px solid black;
  height: 10em;

}
@keyframes cursor {
  0% {
    color: #000;
    background: #fff;
  }
  50% {
    color: #fff;
    background: #000;
  }
  100% {
    color: #000;
    background: #fff;
  }
}
span.cursor {
  animation: cursor 1s step-start infinite;
  background: #000;
  color: #fff;
}
</style>

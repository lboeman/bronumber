<script setup>
import { RouterLink, RouterView } from 'vue-router'
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>

<div class="strip-primary">
  <header class="site-header">
    <a id="home-logo-link" href="/"><img class="logo" src="bronumber.svg" alt="Bro Number"/></a>
    <nav>
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/grid">Grid</RouterLink>
    </nav>
  </header>

  <RouterView />
</div>
</template>

<style scoped>
header {
  line-height: 1.5;
  max-height: 100vh;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
  width: 100%;
}

nav {
  width: 100%;
  font-size: 12px;
  text-align: center;
  margin-top: 2rem;
}

nav a.router-link-exact-active {
  color: var(--color-text);
}

nav a.router-link-exact-active:hover {
  background-color: transparent;
}

nav a {
  display: inline-block;
  padding: 0 1rem;
  border-left: 1px solid var(--color-border);
}

nav a:first-of-type {
  border: 0;
}

div.strip-wrapper {
  display: grid;
  place-items: center;
}
div.strip-primary {
  width: 400px;
}

#home-logo-link {
  display: block;
}
@media (min-width: 1024px) {

  nav {
    text-align: left;
    margin-left: -1rem;
    font-size: 1rem;

    padding: 1rem 0;
    margin-top: 1rem;
  }
}
</style>

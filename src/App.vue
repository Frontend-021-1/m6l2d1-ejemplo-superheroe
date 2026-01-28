<script>
import SuperheroComp from '@/components/SuperheroComp.vue';

export default {
  name: 'App',
  components: {
    SuperheroComp
  }
}
</script>

<template>
  <main>
    <div class="container">
      <h1>Un Superhéroe</h1>
      <SuperheroComp />
    </div>
  </main>
</template>

<style scoped>
main {
  width: 100%;
  height: 96vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

h1 {
  text-align: center;
  margin: 1.5rem 0px;
}

.container {
  width: 500px;

}
</style>

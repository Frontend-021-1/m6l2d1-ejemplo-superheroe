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
  <h1>Un Superhéroe</h1>
  <div class="container">
    <SuperheroComp />
  </div>
</template>

<style scoped>
.container {
  width: 500px;
  margin: 1.5rem 0px;
}
</style>

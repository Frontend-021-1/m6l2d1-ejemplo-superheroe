<template>
  <div class="card">
    <h2 class="card__name">{{ superhero.name }}</h2>
    <p class="card__alias">{{ superhero.alias }}</p>
    <p class="card__title">{{ superhero.title }}</p>

    <!-- Alias de v-bind:src='etc' es :src="etc" -->
    <img :src="superhero.image" :alt="`Imagen de ${superhero.name}`" class="card__image">
    <small>Poder Total: {{ superhero.power.base + superhero.power.bonus }}</small>
  </div>
</template>

<script>
export default {
  name: 'SuperheroComp',
  // props: {},
  data: function () {
    return {
      superhero: {
        name: 'Batman',
        alias: 'Bruce Wayne',
        title: 'Playboy Millionaire',
        image: 'https://cdn.pixabay.com/photo/2024/06/22/16/55/ai-generated-8846672_640.jpg',
        power: {
          base: 80,
          bonus: 40
        }
      }
    }
  },
  // computed: {},
  //methods: {},
  // watch: {},
  // components: {},
  // mixins: [],
  // filters: {},
  // -- Lifecycle Methods
  // -- End Lifecycle Methods
}
</script>

<style scoped>
.card {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  width: 100%;
  /* border: 1px solid #ccc;
  border-radius: 5px; */
  padding: 1rem;
  transition: rotate 0.3s ease-in;
  /* From https://css.glass */
  background: rgba(255, 255, 255, 0.2);
  border-radius: 16px;
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(5px);
  -webkit-backdrop-filter: blur(5px);
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.card:hover {
  rotate: 3deg;
}

.card__name {
  font-size: 2rem;
  font-weight: lighter;
  margin-bottom: 1rem;
}

.card__alias {
  font-size: 1.1rem;
  margin-bottom: 1rem;
}

.card__title {
  font-size: 1rem;
  margin-bottom: 1rem;
}

.card__image {
  width: 100%;
  border-radius: 5px;
}
</style>

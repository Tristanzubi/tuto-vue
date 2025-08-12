<template>
  <p :class="{active: count > 5}">Compteur : {{ count }}</p>
  <div v-if="count >= 5">Bravo vous avez cliqué plus de 5 fois</div>
  <div v-else>Vous n'avez pas encore cliqué 5 fois</div>
  <button @click="increment">Incrementer</button>
  <button @click="decremente">Decrementer</button>
  <hr>
  <button @click="sortMovies">Réorganiser</button>
  <form action="" @submit.prevent="addMovie">
    <input type="text" placeholder="Nouveau film" v-model="movieName">
    <button>Ajouter</button>
  </form>
  <ul>
    <li v-for="movie in movies" movie :key="movie">
      {{ movie }} <button @click="deleteMovie(movie)">Supprimer</button>
    </li>
  </ul>
</template>

<script setup>
import { ref } from 'vue';

 const count = ref(0);
 const movieName = ref('');
 const movies = ref ([
  'Matrix',
  'Anception',
  'Interstellar',
 ])
 const increment = () => {
   count.value++;
 };
 const decremente = () => {
   count.value--;
 };

 const deleteMovie = (movie) => {
   movies.value = movies.value.filter(m => m !== movie);
 };
 const sortMovies = () => {
   movies.value.sort((a, b) => a > b ? 1 : -1);
 };
const addMovie = () => {
  movies.value.push(movieName.value);
  movieName.value = '';
}
</script>

<style>
.active {
  font-weight: bold;
  color: green;
}
</style>

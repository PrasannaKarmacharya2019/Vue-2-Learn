<template>
  <div>
    <app-header v-bind:title="title" v-on:changeTitle="updateTitle($event)"></app-header>
    <app-ninjas v-bind:ninjas="ninjas" @delete-ninja="deleteNinja"></app-ninjas>

    <app-footer v-bind:title="title"></app-footer>
  </div>
</template>

<script>
// Imports
import Header from './components/AppHeader.vue';
import Footer from './components/AppFooter.vue';
import Ninjas from './components/AppNinjas.vue';

export default {
  components: {
    'app-header': Header,
    'app-footer': Footer,
    'app-ninjas': Ninjas
  },
  data() {
    return {
      ninjas: [
        { name: 'Ryu', speciality: 'Vue Components', show: false },
        { name: 'Crystal', speciality: 'HTML Wizardry', show: false },
        { name: 'Hitoshi', speciality: 'Click Events', show: false },
        { name: 'Tango', speciality: 'Conditionals', show: false },
        { name: 'Kami', speciality: 'Webpack', show: false },
        { name: 'Yoshi', speciality: 'Data Diggin', show: false }
      ],
      title: 'Vue Wizards'
    }
  },
  methods: {
    updateTitle(updatedTitle) {
      this.title = updatedTitle;
    },
    deleteNinja() {
      this.ninjas.pop();
    }
  }
}
</script>

<style>
body {
  margin: 0;
  font-family: 'Nunito SemiBold';
}
</style>
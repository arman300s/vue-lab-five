<template>
  <div class="container">
    <h1>People Gallery</h1>

    <button @click="resetAll" class="reset-btn">Reset</button>

    <PeopleGallery
        :people="people"
        @like="handleLike"
        @dislike="handleDislike"
    />
  </div>
</template>

<script>
import PeopleGallery from "./components/PeopleGallery.vue";

export default {
  components: { PeopleGallery },

  data() {
    return {
      people: [
        { id: 1, name: "Alice", likes: 0, dislikes: 0 },
        { id: 2, name: "Bob", likes: 0, dislikes: 0 },
        { id: 3, name: "Charlie", likes: 0, dislikes: 0 },
      ],
    };
  },

  methods: {
    handleLike(id) {
      const person = this.people.find(p => p.id === id);
      if (person) person.likes++;
    },

    handleDislike(id) {
      const person = this.people.find(p => p.id === id);
      if (person) person.dislikes++;
    },

    resetAll() {
      this.people.forEach(p => {
        p.likes = 0;
        p.dislikes = 0;
      });
    }
  }
};
</script>

<style>
.container {
  width: 600px;
  margin: auto;
  text-align: center;
}
.reset-btn {
  margin-bottom: 20px;
  padding: 10px 20px;
}
</style>

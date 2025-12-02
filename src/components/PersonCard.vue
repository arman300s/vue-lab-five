<template>
  <div
      class="person-card"
      :class="{ bad: person.dislikes > person.likes }"
  >
    <h3>{{ person.name }}</h3>

    <p>Likes: {{ person.likes }}</p>
    <p>Dislikes: {{ person.dislikes }}</p>

    <button @click="like">Like</button>
    <button @click="dislike">Dislike</button>
  </div>
</template>

<script>
export default {
  props: {
    person: Object
  },

  methods: {
    like() {
      this.$emit("like", this.person.id);
    },
    dislike() {
      this.$emit("dislike", this.person.id);
    }
  }
};
</script>

<style>
.person-card {
  width: 150px;
  padding: 15px;
  border: 2px solid #ccc;
  border-radius: 8px;
}

.person-card.bad {
  background-color: #ffb4b4;
  border-color: red;
}
</style>

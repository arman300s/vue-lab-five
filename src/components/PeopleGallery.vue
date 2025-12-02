<template>
  <div class="gallery">
    <PersonCard
        v-for="person in people"
        :key="person.id"
        :person="person"
        @like="forwardLike"
        @dislike="forwardDislike"
    />
  </div>
</template>

<script>
import PersonCard from "./PersonCard.vue";

export default {
  components: { PersonCard },

  props: {
    people: Array
  },

  methods: {
    forwardLike(id) {
      this.$emit("like", id);
    },
    forwardDislike(id) {
      this.$emit("dislike", id);
    }
  }
};
</script>

<style>
.gallery {
  display: flex;
  gap: 20px;
  justify-content: center;
}
</style>

<script setup>
import {computed} from "vue";
import {useRoute} from 'vue-router';
import newFacultyData from "@/data/new-faculty-data.js";

const route = useRoute();

const isOnNewFacultyRoute = computed(() => {
  return route.name === 'new-faculty' || route.name === 'faculty-details';
  // if my current route IS EITHER new-faculty OR faculty-details, THEN return "true"
  // if my current route is NOT new faculty OR faculty-details, then return "false"
})
</script>

<template>
  <section class="faculty-nav">
    <h4>Faculty &amp; Staff</h4>

    <div class="links">

      <router-link :to="{ name: 'new-faculty'}">New faculty</router-link>

      <div v-if="isOnNewFacultyRoute" class="indented">
        <router-link
            v-for="person in newFacultyData"
            :to="{ name: 'faculty-details', params: { facultyId: person.id }}"
            v-text="`${person.first_name} ${person.last_name}`"
        />
      </div>

      <router-link :to="{ name: 'faculty-listing'}">Faculty listing</router-link>

      <router-link :to="{ name: 'staff-listing'}">Staff listing</router-link>

    </div>

  </section>
</template>

<style scoped>
section.faculty-nav {

  div.links {
    display: flex;
    flex-direction: column;
    font-size: 0.75rem;
    gap: 4px;

    a {
      color: var(--black);
      text-decoration: none;

      &:hover {
        text-decoration: underline;
      }

      &.router-link-active {
        font-weight: bold;
      }
    }

    .indented {
      margin-left: 1rem;
      display: flex;
      flex-direction: column;

      a {
        color: var(--burgundy);
      }
    }
  }
}
</style>
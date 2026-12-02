<script setup>
import {useRoute} from 'vue-router'

const route = useRoute()

// import {useRouter} from 'vue-router'
// const router = useRouter()

import newFacultyData from "@/data/new-faculty-data.js";

const facultyMember = newFacultyData.find(person => person.id == route.params.facultyId)
</script>

<template>
  <div v-if="facultyMember" class="container">
    <h4 v-text="`${facultyMember.first_name} ${facultyMember.last_name}`"/>

    <img :src="facultyMember.photo"/>

    <p v-text="facultyMember.profile"/>

  </div>

  <p v-else>Sorry, no faculty member found at this id: {{ route.params.facultyId }}</p>

</template>

<style scoped>
div.container {
  border: 1px dotted red;

  img {
    float: left;
    margin: 0 10px 10px 0;
  }
}
</style>
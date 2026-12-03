<script setup>
import {ref, watch} from "vue";
import {useRoute} from 'vue-router'
import newFacultyData from "@/data/new-faculty-data.js";

const route = useRoute()
const facultyMember = ref(null)

const loadFaculty = async (id) => {
  facultyMember.value = newFacultyData.find(faculty => faculty.id === Number(id)) ?? null
}

console.log('What is the value of facultyMember now? ', facultyMember.value)

watch(
    () => route.params.facultyId,
    (id) => loadFaculty(id),
    {immediate: true}
)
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
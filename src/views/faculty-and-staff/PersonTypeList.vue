<script setup>
import facultyAndStaffTogether from "@/data/faculty-and-staff-together-data.js"
import FacultyContactCard from "@/views/faculty-and-staff/FacultyContactCard.vue";
import {ref} from "vue";

const props = defineProps({
  type: {
    type: String,
    required: true,
  }
})

const name = ref('')
</script>

<template>
  <h5>{{ props.type }} listing</h5>

  <p>Value of the name variable: {{ name }}</p>

  <label>
    Search by name:
    <input type="text" v-model="name"/>
  </label>

  <faculty-contact-card
      v-for="person in facultyAndStaffTogether
      .filter(item => item.type === props.type
        && (
            item.first_name.toLowerCase().includes(name) ||
            item.last_name.toLowerCase().includes(name)
        )
      )"
      :their-info="person"/>
</template>

<style>
@media screen and (width < 700px) {
  .faculty-contact-card {
    font-size: 1rem !important;
  }
}
</style>
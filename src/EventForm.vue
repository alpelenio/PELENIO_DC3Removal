<script setup>
import { ref } from 'vue'

const emit = defineEmits(['event-submitted'])

const name = ref('')
const studentId = ref('')
const event = ref('')
const attendance = ref('')
const email = ref('')

function submitForm() {
  emit('event-submitted', {
    name: name.value,
    studentId: studentId.value,
    event: event.value,
    attendance: attendance.value,
    email: email.value
  })
}
</script>

<template>
  <form @submit.prevent="submitForm">
    <label>Participant Name:</label>
    <input type="text" v-model="name">

    <br><br>

    <label>Student ID:</label>
    <input type="text" v-model="studentId">

    <br><br>

    <label>Event:</label>
    <select v-model="event">
      <option value="">Select Event</option>
      <option>IT Week</option>
      <option>Technology Summit</option>
      <option>Student Leadership Seminar</option>
    </select>

    <br><br>

    <label>Attendance Type:</label>
    <input type="radio" value="On-site" v-model="attendance"> On-site
    <input type="radio" value="Online" v-model="attendance"> Online

    <br><br>

    <label>Email:</label>
    <input type="email" v-model="email">

    <br><br>

    <button type="submit">Register for Event</button>
  </form>
</template>
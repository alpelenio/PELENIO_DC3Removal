<script setup>
import { ref } from 'vue'
import EventForm from './components/EventForm.vue'
import EventDisplay from './components/EventDisplay.vue'

const registration = ref({})

function registerEvent(data) {
  registration.value = data
}
</script>

<template>
  <div>
    <h1>College Event Registration</h1>

    <EventForm @event-submitted="registerEvent" />

    <EventDisplay :registration="registration" />
  </div>
</template>
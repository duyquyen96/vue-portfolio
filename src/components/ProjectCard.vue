<template>
    <div class="card">
      <h3>{{ title }}</h3>
      <p>{{ description }}</p>
      <a :href="link">Github</a>
    </div>
    </template>
    
    <script setup>
    defineProps({
      title: String,
      description: String,
      link: String
    })
    </script>
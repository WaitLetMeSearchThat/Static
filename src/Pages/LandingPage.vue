<script setup>
import CourseCard from '@/Components/CourseCard.vue'

import HeaderX from '@/Components/HeaderX.vue'

// Define the data for the cards, using 'routePath' for static routing
const courses = [
  {
    title: 'Process Management',
    routePath: '/process', 
    description: 'Learn efficient workflows, project scoping, and team coordination techniques.'
  },
  {
    title: 'Web Development',
    routePath: '/webdev', 
    description: 'Master the core technologies of the web: HTML, CSS, and interactive JavaScript.'
  },
  {
    title: 'Fundamentals of Programming',
    routePath: '/fundprog', 
    description: 'Understand algorithms, data structures, and foundational concepts for any language.'
  }
]
</script>

<template>
  <div>
    <div class="flex justify-end sticky">
      <HeaderX />
    </div>
    <div class="p-4 sm:p-6 lg:p-8">
      <!-- Grid Layout for Course Cards -->
      <div class="grid  grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <CourseCard 
          v-for="course in courses" 
          :key="course.title" 
          :title="course.title" 
          :description="course.description"
          :routePath="course.routePath" 
        />
      </div>
    </div>
  </div>
</template>
<script setup lang="ts">
  import { shallowRef } from 'vue'

  const open = shallowRef(true)
</script>

<template>
  <v-navigation-drawer v-model="open">
    <v-list-item-title class="px-4 py-4 font-weight-bold text-lg-h6">ToDoList</v-list-item-title>
    <v-list class="w-100 ga-1 d-flex flex-column" nav>
      <v-hover v-slot="{ isHovering, props }">
        <RouterLink
          v-bind="props"
          class="w-100 d-block text-decoration-none text-white px-2 py-1 rounded cursor-pointer"
          :class="{ 'on-hover': isHovering }"
          to="/"
        >
          Dashboard
        </RouterLink>
      </v-hover>
      <v-hover v-slot="{ isHovering, props }">
        <RouterLink
          v-bind="props"
          class="w-100 d-block text-decoration-none text-white px-2 py-1 rounded cursor-pointer"
          :class="{ 'on-hover': isHovering }"
          to="/create"
        >
          Create
        </RouterLink>
      </v-hover>

    </v-list>
  </v-navigation-drawer>
  <v-app-bar><v-btn icon="$vuetify" @click="open = !open" /></v-app-bar>
</template>

<style scoped>
:deep(.router-link-exact-active),
:deep(.on-hover) {
  background-color: #323232; /* consistent color for hover & active */
  transition: background-color 0.2s ease-in-out;
}
</style>

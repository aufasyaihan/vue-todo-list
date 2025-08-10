<template>
  <v-layout class="rounded rounded-md border h-full">
    <Sidebar />
    <v-main class="d-flex align-center justify-center" height="300">
      <v-container class="flex-1-0">
        <router-view />
      </v-container>
    </v-main>
  </v-layout>
</template>

<script lang="ts" setup>
//
</script>

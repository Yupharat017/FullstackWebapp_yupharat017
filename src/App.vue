<template>
  <navbar />
  <router-view />
</template>

<script>
import navbar from './pages/frontend/navbar.vue';

export default {
  components: { navbar }
}
</script>


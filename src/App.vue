<template>
  <IndexPage />
  <!-- <BlogPage /> -->
  <OurProjectPage />
  <BlogDetailsPage />
</template>

<script>
import IndexPage from "./pages/IndexPage.vue";
import BlogPage from "./pages/BlogPage.vue";
import BlogDetailsPage from "./pages/BlogDetailsPage.vue";
import OurProjectPage from "./pages/OurProjectPage.vue";

export default {
  components: {
    IndexPage,
    BlogPage,
    BlogDetailsPage,
    OurProjectPage,
  },
};
</script>

<style lang="scss"></style>

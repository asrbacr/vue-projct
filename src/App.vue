<template>
  <IndexPage />
  <BlogPage />
  <BlogDetailsPage />
</template>

<script>
import IndexPage from "./pages/IndexPage.vue";
import BlogPage from "./pages/BlogPage.vue";
import BlogDetailsPage from "./pages/BlogDetailsPage.vue";

export default {
  components: {
    IndexPage,
    BlogPage,
    BlogDetailsPage,
  },
};
</script>

<style lang="scss"></style>

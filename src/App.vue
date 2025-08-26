<template>
  <!-- <IndexPage /> -->
  <!-- <BlogPage /> -->
  <!-- <OurProjectPage /> -->
  <!-- <BlogDetailsPage /> -->
   <ProjectDetailsPage />
</template>

<script>
import IndexPage from "./pages/IndexPage.vue";
import BlogPage from "./pages/BlogPage.vue";
import BlogDetailsPage from "./pages/BlogDetailsPage.vue";
import OurProjectPage from "./pages/OurProjectPage.vue";
import ProjectDetailsPage from "./pages/ProjectDetailsPage.vue";

export default {
  components: {
    IndexPage,
    BlogPage,
    BlogDetailsPage,
    OurProjectPage,
    ProjectDetailsPage,
  },
};
</script>

<style lang="scss"></style>

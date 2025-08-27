<template>
  <HeaderGlobal />
  <div class="p404 center">
    <div class="p404__body center d-flex flex-column">
      <h1 class="p404__header text-serif">404</h1>
      <p class="p404__text text-serif">
        We are sorry, but the page you requested was not found
      </p>
      <RouterLink class="p404__btn btn" to="/">Back To Home</RouterLink>
    </div>
    <img src="../assets/img/404.png" alt="404" />
  </div>
</template>

<script>
import HeaderGlobal from "@/components/HeaderGlobal.vue";
import { RouterLink } from "vue-router";

export default {
  components: {
    HeaderGlobal,
  },
};
</script>

<style lang="scss" scoped>
@import "../assets/style/variables";

.p404 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  justify-items: center;
  gap: 200px;
  align-items: center;

  &__body {
    align-items: start;
    gap: 23px;
  }

  &__header {
    font-weight: 400;
    font-size: 250px;
    line-height: 100%;
    color: $color;
  }

  &__text {
    font-size: 35px;
    width: 150%;
  }

  &__btn {
    font-size: 18px;
    font-weight: 600;
  }
}

img {
  height: 85vh;
  object-fit: cover;
  border-bottom-left-radius: 353px;
}
</style>

<template>
  <div class="page d-flex align-center mb-el">
    <img :src="srcImg" alt="title-kitchen" class="page__img" />
    <div class="page__wrap d-flex flex-column align-center" v-if="header">
      <h2 class="h2 text-serif">{{ header }}</h2>
      <p class="subtitle">{{ subtitle || "" }}</p>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    srcImg: String,
    header: String,
    subtitle: String,
  },
};
</script>

<style lang="scss" scoped></style>

<template>
  <HeaderGlobal />
  <TitleImagePageComponent :srcImg="titleImg" />
  <div v-for="card in indexPageCards(this.$route.params.id - 1)" :key="card.id">
    <div class="project-details center d-flex flex-column align-center">
      <p class="h2 text-serif">{{ card.group }} {{ card.style }}</p>
      <div class="wrap">
        <p v-html="card.description"></p>
      </div>
    </div>
    <SwiperSlider :slides="card.slider" />
  </div>
  <FooterGlobal />
</template>

<script>
import FooterGlobal from "@/components/FooterGlobal.vue";
import HeaderGlobal from "@/components/HeaderGlobal.vue";
import SwiperSlider from "@/components/SwiperSlider.vue";
import TitleImagePageComponent from "@/components/TitleImagePageComponent.vue";
import { mapGetters } from "vuex";

export default {
  data() {
    return {
      titleImg: require("@/assets/img/title-page-details-project.png"),
    };
  },
  components: {
    HeaderGlobal,
    TitleImagePageComponent,
    SwiperSlider,
    FooterGlobal,
  },
  computed: {
    ...mapGetters(["indexPageCards"]),
  },
  methods: {
    getCardsByIndexes(indexes) {
      return this.indexPageCards(...indexes);
    },
  },
};
</script>

<style lang="scss" scoped></style>

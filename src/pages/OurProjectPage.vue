<template>
  <HeaderGlobal />
  <TitleImagePageComponent
    :srcImg="titleImg"
    :header="'Our Project'"
    :subtitle="'Home / Project'"
  />
  <div class="our-project center d-flex flex-column align-center">
    <div class="group-list d-flex">
      <label
        class="group__el"
        v-for="group in uniqueGroups"
        :class="{ active: group === selectedGroup }"
        :key="group"
      >
        <input
          class="d-none"
          type="radio"
          v-model="selectedGroup"
          :value="group"
        />
        {{ group }}
      </label>
    </div>
    <div class="group__wrap">
      <div class="group__card" v-for="(card, index) in filteredCards">
        <img :src="card.photo" :alt="card.text" />
        <div class="projects__cart d-flex align-center">
          <div class="projects__text">
            <p class="projects__name text-serif">{{ card.text }}</p>
            <p class="projects__group">Design {{ card.style }}</p>
          </div>
          <router-link class="projects__btn" :to="`/project/${card.id}`"
            ><svg
              xmlns="http://www.w3.org/2000/svg"
              width="10"
              height="20"
              viewBox="0 0 10 20"
              fill="none"
            >
              <path
                d="M1 19L9 10L1 1"
                stroke="#292F36"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              ></path>
            </svg>
          </router-link>
        </div>
      </div>
    </div>
  </div>

  <FooterGlobal />
</template>

<script>
import FooterGlobal from "@/components/FooterGlobal.vue";
import HeaderGlobal from "@/components/HeaderGlobal.vue";
import TitleImagePageComponent from "@/components/TitleImagePageComponent.vue";
import { mapGetters } from "vuex";

export default {
  data() {
    return {
      titleImg: require("@/assets/img/title-our-project.png"),
      selectedGroup: null,
    };
  },
  components: {
    HeaderGlobal,
    FooterGlobal,
    TitleImagePageComponent,
  },
  computed: {
    ...mapGetters(["getDesignCards"]),
    uniqueGroups() {
      return Array.from(new Set(this.getDesignCards.map((card) => card.group)));
    },
    filteredCards() {
      return this.getDesignCards.filter(
        (card) => card.group === this.selectedGroup
      );
    },
  },
  mounted() {
    // При монтировании сразу выбираем второй элемент (index == 1)
    if (this.uniqueGroups.length > 1) {
      this.selectedGroup = this.uniqueGroups[1];
    }
  },
};
</script>

<style lang="scss" scoped></style>

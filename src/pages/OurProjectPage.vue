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
        <img :src="card.photoGroup" alt="" />
        <div class="projects__cart d-flex align-center">
          <div class="projects__text">
            <p class="projects__name text-serif">{{ card.signature }}</p>
            <p class="projects__group">Decor / {{ card.tags }}</p>
          </div>
          <a :href="card.link" class="projects__btn"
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
          </a>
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

export default {
  data() {
    return {
      titleImg: require("@/assets/img/title-our-project.png"),
      selectedGroup: [],
      uniqueGroups: [],
      designCards: [
        {
          photo: require("@/assets/img/blog-1.jpg"),
          photoGroup: require("@/assets/img/group__01.jpg"),
          signature: "Kitchan Design",
          text: "Let’s Get Solution For Building Construction Work",
          data: "26 December,2022",
          link: "#",
          tags: "Kitchen",
          group: "Kitchen",
        },
        {
          photo: require("@/assets/img/blog-2.jpg"),
          photoGroup: require("@/assets/img/group__02.jpg"),
          signature: "Living Design",
          text: "Low Cost Latest Invented Interior Designing Ideas.",
          data: "22 December,2022",
          link: "#",
          tags: "Building",
          group: "Kitchen",
        },
        {
          photo: require("@/assets/img/blog-3.jpg"),
          photoGroup: require("@/assets/img/group__03.jpg"),
          signature: "Interior Design",
          text: "Best For Any Office & Business Interior Solution",
          data: "25 December,2022",
          link: "#",
          tags: "Bedroom",
          group: "Bedroom",
        },
        {
          photo: require("@/assets/img/Photo-5.jpg"),
          photoGroup: require("@/assets/img/group__04.jpg"),
          signature: "Kitchan Design",
          text: "Let’s Get Solution For Building Construction Work",
          data: "26 December,2022",
          link: "#",
          tags: "Architecture",
          group: "Bedroom",
        },
        {
          photo: require("@/assets/img/Photo-6.jpg"),
          photoGroup: require("@/assets/img/group__05.jpg"),
          signature: "Living Design",
          text: "Low Cost Latest Invented Interior Designing Ideas.",
          data: "22 December,2022",
          link: "#",
          tags: "Kitchen Planning",
          group: "Bathroom",
        },
        {
          photo: require("@/assets/img/blog-3.jpg"),
          photoGroup: require("@/assets/img/group__06.jpg"),
          signature: "Interior Design",
          text: "Best For Any Office & Business Interior Solution",
          data: "25 December,2022",
          link: "#",
          tags: "Bedroom",
          group: "Bathroom",
        },
        {
          photo: require("@/assets/img/Photo-7.jpg"),
          photoGroup: require("@/assets/img/group__07.jpg"),
          signature: "Interior Design",
          text: "Best For Any Office & Business Interior Solution",
          data: "25 December,2022",
          link: "#",
          tags: "Bedroom Design",
          group: "Living Area",
        },
      ],
    };
  },
  components: {
    HeaderGlobal,
    FooterGlobal,
    TitleImagePageComponent,
  },
  computed: {
    filteredCards() {
      return this.designCards.filter(
        (card) => card.group === this.selectedGroup
      );
    },
    uniqueGroups() {
      this.uniqueGroups = new Set();
      this.designCards.forEach((card) => {
        this.uniqueGroups.add(card.group);
      });
      return Array.from(this.uniqueGroups);
    },
  },
};
</script>

<style lang="scss" scoped></style>

<template>
  <HeaderGlobal />
  <div class="title center">
    <div class="title__wrap">
      <div class="title__body d-flex flex-column">
        <h1 class="title__h1 text-serif">Let Your Home Be&nbsp;Unique</h1>
        <p class="title__text">
          There are many variations of&nbsp;the passages of&nbsp;lorem Ipsum
          fromavailable, majority.
        </p>
        <RouterLink to="/" class="btn title__btn">Get Started</RouterLink>
      </div>
    </div>
  </div>

  <div class="projects center new-el d-flex flex-column align-center">
    <h2 class="h2 text-serif">Follow Our Projects</h2>
    <p class="subtitle">
      It&nbsp;is&nbsp;a&nbsp;long established fact that a&nbsp;reader will
      be&nbsp;distracted by&nbsp;the of&nbsp;readable content of&nbsp;page
      lookings at&nbsp;its layouts points.
    </p>
    <div class="projects__wrap">
      <div
        :class="'item item-' + (index + 1) + ' d-flex flex-column'"
        v-for="(projectCard, index) in indexPageCards(4, 8, 11, 21)"
        :key="index"
      >
        <img :src="projectCard.photo" :alt="'item-' + projectCard.id" />
        <div class="projects__cart d-flex align-center">
          <div class="projects__text">
            <p class="projects__name text-serif">
              {{ projectCard.style }} {{ projectCard.group }}
            </p>
            <p class="projects__group">{{ projectCard.group }}</p>
          </div>
          <router-link :to="`/project/${projectCard.id}`" class="projects__btn"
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
              />
            </svg>
          </router-link>
        </div>
      </div>
    </div>
  </div>

  <div class="counter new-el">
    <ul class="counter__wrap center d-flex">
      <li class="counter__el d-flex align-center">
        <div class="counter__body d-flex flex-column align-center">
          <p class="counter__numb text-serif">12</p>
          <p class="counter__text">Years Of Experiance</p>
        </div>
        <div class="line"></div>
      </li>
      <li class="counter__el d-flex align-center">
        <div class="counter__body d-flex flex-column align-center">
          <p class="counter__numb text-serif">85</p>
          <p class="counter__text">Success Project</p>
        </div>
        <div class="line"></div>
      </li>
      <li class="counter__el d-flex align-center">
        <div class="counter__body d-flex flex-column align-center">
          <p class="counter__numb text-serif">15</p>
          <p class="counter__text">Active Project</p>
        </div>
        <div class="line"></div>
      </li>
      <li class="counter__el d-flex align-center">
        <div class="counter__body d-flex flex-column align-center">
          <p class="counter__numb text-serif">95</p>
          <p class="counter__text">Happy CUstomers</p>
        </div>
      </li>
    </ul>
  </div>

  <div class="blog center new-el d-flex flex-column align-center">
    <h2 class="h2 text-serif">Articles & News</h2>
    <p class="subtitle">
      It&nbsp;is&nbsp;a&nbsp;long established fact that a&nbsp;reader will
      be&nbsp;distracted by&nbsp;the of&nbsp;readable content
      of&nbsp;a&nbsp;page when lookings at&nbsp;its layouts the points
      of&nbsp;using.
    </p>
    <div class="blog__wrap d-flex">
      <div
        class="blog__card"
        v-for="card in indexPageCards(16, 10, 22)"
        :key="card.id"
      >
        <div class="blog__img">
          <img :src="card.photo" :alt="card.photo" />
          <p class="blog__sign">{{ card.group }} Design</p>
        </div>
        <p class="blog__name text-serif">
          {{ card.text }}
        </p>
        <div class="blog__footer d-flex align-center">
          <p class="blog__data">{{ card.data }}</p>
          <router-link :to="`/style/${card.id}`" class="blog__btn">
            <svg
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
              />
            </svg>
          </router-link>
        </div>
      </div>
    </div>
  </div>

  <FooterGlobal />
</template>

<script>
import HeaderGlobal from "@/components/HeaderGlobal.vue";
import FooterGlobal from "@/components/FooterGlobal.vue";
import { mapGetters } from "vuex";

export default {
  data() {
    return {
      projectCards: [
        {
          link: require("@/assets/img/Photo-1.jpg"),
          name: "Modern Kitchan",
          group: "Decor / Artchitecture",
        },
        {
          link: require("@/assets/img/Photo-2.jpg"),
          name: "Modern Kitchan",
          group: "Decor / Artchitecture",
        },
        {
          link: require("@/assets/img/Photo-3.jpg"),
          name: "Modern Kitchan",
          group: "Decor / Artchitecture",
        },
        {
          link: require("@/assets/img/Photo-4.jpg"),
          name: "Modern Kitchan",
          group: "Decor / Artchitecture",
        },
      ],
    };
  },
  components: {
    HeaderGlobal,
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

<style lang="scss"></style>

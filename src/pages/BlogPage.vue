<template>
  <HeaderGlobal />
  <TitleImagePageComponent
    :srcImg="titleImg"
    :header="'Articles & News'"
    :subtitle="'Home / Blog'"
  />

  <div class="post center d-flex flex-column">
    <h3 class="h2 text-serif post__header">Latest Post</h3>
    <div class="post__wrap">
      <div class="post__img">
        <img src="../assets/img/image-1.png" alt="design kitchen" />
      </div>
      <div class="post__body d-flex flex-column">
        <h4 class="projects__name text-serif">
          Low Cost Latest Invented Interior Designing Ideas
        </h4>
        <p>
          Lorem ipsum dolor sit amet, adipiscing Aliquam eu sem vitae turpis
          dignissim maximus.posuere in.Contrary to popular belief.
        </p>
        <p>
          Lorem Ipsum is not simply random text. It has roots in a piece of
          classica.
        </p>
        <div class="blog__footer d-flex align-center">
          <p class="blog__data">26 December,2022</p>
          <div class="blog__btn">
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
              ></path>
            </svg>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="post center d-flex flex-column mb-el new-el">
    <h3 class="h2 text-serif post__header">Articles & News</h3>
    <div class="blog__wrap d-flex" id="blogCards">
      <div
        class="blog__card d-flex flex-column"
        v-for="card in paginationCardsBlog"
      >
        <div class="blog__img">
          <img :src="card.photo" :alt="card.photo" />
          <p class="blog__sign">{{ card.group }} {{ card.style }}</p>
        </div>
        <p class="blog__name text-serif">{{ card.text }}</p>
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
              ></path>
            </svg>
          </router-link>
        </div>
      </div>
      <div class="pagination d-flex" v-if="totalPages > 1">
        <router-link
          v-for="pageNumber in totalPages"
          :key="pageNumber"
          :to="getPageLink(pageNumber)"
          class="pagination__link"
          :class="pageNumber === getCurrentPageNumber() ? 'active' : ''"
        >
          {{ pageNumber }}
        </router-link>
      </div>
    </div>
  </div>
  <FooterGlobal />
</template>

<script>
import FooterGlobal from "@/components/FooterGlobal.vue";
import HeaderGlobal from "@/components/HeaderGlobal.vue";
import titleImg from "@/assets/img/title-page.png";
import TitleImagePageComponent from "@/components/TitleImagePageComponent.vue";
import { mapGetters } from "vuex";

export default {
  data() {
    return {
      titleImg: titleImg,
      itemPerPage: 6,
      currentPage: 1,
    };
  },
  components: {
    HeaderGlobal,
    FooterGlobal,
    TitleImagePageComponent,
  },
  computed: {
    ...mapGetters(["getDesignCards"]),
    totalPages() {
      return Math.ceil(this.getDesignCards.length / this.itemPerPage);
    },
    paginationCardsBlog() {
      const pageNumber = this.getCurrentPageNumber();
      const startIndex = (pageNumber - 1) * this.itemPerPage;
      const endIndex = startIndex + this.itemPerPage;
      return this.getDesignCards.slice(startIndex, endIndex);
    },
  },
  methods: {
    getCurrentPageNumber() {
      const pageNumberParam = parseInt(this.$route.params.pageNumber);
      return isNaN(pageNumberParam) || pageNumberParam < 1
        ? 1
        : pageNumberParam;
    },
    getPageLink(pageNumber) {
      return `/blog/${pageNumber}`;
    },
  },
};
</script>

<style lang="scss" scoped></style>

<template>
  <HeaderGlobal />
  <div class="page d-flex align-center mb-el">
    <img :src="titleImg" alt="title-kitchen" class="page__img" />
    <div class="page__wrap d-flex flex-column align-center">
      <h2 class="h2 text-serif">Articles & News</h2>
      <p class="subtitle">Home / Blog</p>
    </div>
  </div>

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
          <a href="#" class="blog__btn">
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
          </a>
        </div>
      </div>
    </div>
  </div>

  <div class="post center d-flex flex-column mb-el new-el">
    <h3 class="h2 text-serif post__header">Articles & News</h3>
    <div class="blog__wrap d-flex" id="blogCards">
      <div class="blog__card" v-for="card in designCards">
        <div class="blog__img">
          <img :src="card.photo" :alt="card.photo" />
          <p class="blog__sign">{{ card.signature }}</p>
        </div>
        <p class="blog__name text-serif">{{ card.text }}</p>
        <div class="blog__footer d-flex align-center">
          <p class="blog__data">{{ card.data }}</p>
          <a :href="card.link" class="blog__btn">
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
import titleImg from "@/assets/img/title-page.png";

export default {
  data() {
    return {
      titleImg: titleImg,
      designCards: [
        {
          photo: require("@/assets/img/blog-1.jpg"),
          signature: "Kitchan Design",
          text: "Let’s Get Solution For Building Construction Work",
          data: "26 December,2022",
          link: "#",
        },
        {
          photo: require("@/assets/img/blog-2.jpg"),
          signature: "Living Design",
          text: "Low Cost Latest Invented Interior Designing Ideas.",
          data: "22 December,2022",
          link: "#",
        },
        {
          photo: require("@/assets/img/blog-3.jpg"),
          signature: "Interior Design",
          text: "Best For Any Office & Business Interior Solution",
          data: "25 December,2022",
          link: "#",
        },
        {
          photo: require("@/assets/img/Photo-5.jpg"),
          signature: "Kitchan Design",
          text: "Let’s Get Solution For Building Construction Work",
          data: "26 December,2022",
          link: "#",
        },
        {
          photo: require("@/assets/img/Photo-6.jpg"),
          signature: "Living Design",
          text: "Low Cost Latest Invented Interior Designing Ideas.",
          data: "22 December,2022",
          link: "#",
        },
        {
          photo: require("@/assets/img/Photo-7.jpg"),
          signature: "Interior Design",
          text: "Best For Any Office & Business Interior Solution",
          data: "25 December,2022",
          link: "#",
        },
      ],
    };
  },
  components: {
    HeaderGlobal,
    FooterGlobal,
  },
};
</script>

<style lang="scss" scoped></style>

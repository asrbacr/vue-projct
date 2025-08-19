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
        <a href="#" class="btn title__btn">Get Started</a>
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
        v-for="(projectCard, index) in projectCards"
        :key="index"
      >
        <img :src="projectCard.link" alt="item-{{index}}" />
        <div class="projects__cart d-flex align-center">
          <div class="projects__text">
            <p class="projects__name text-serif">{{ projectCard.name }}</p>
            <p class="projects__group">{{ projectCard.group }}</p>
          </div>
          <a href="#" class="projects__btn"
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
          </a>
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
      <div class="blog__card" v-for="(card, index) in designCards" :key="index">
        <div class="blog__img">
          <img :src="card.src" :alt="card.photo" />
          <p class="blog__sign">{{ card.signature }}</p>
        </div>
        <p class="blog__name text-serif">
          {{ card.text }}
        </p>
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
              />
            </svg>
          </a>
        </div>
      </div>
    </div>
  </div>

  <FooterGlobal />
</template>

<script>
import HeaderGlobal from "@/components/HeaderGlobal.vue";
import FooterGlobal from "@/components/FooterGlobal.vue";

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
      designCards: [
        {
          photo: "blog-1",
          src: require("@/assets/img/blog-1.jpg"),
          signature: "Kitchan Design",
          text: "Let’s Get Solution For Building Construction Work",
          data: "26 December,2022",
          link: "#",
          tags: "Kitchan Design",
        },
        {
          photo: "blog-2",
          src: require("@/assets/img/blog-2.jpg"),
          signature: "Living Design",
          text: "Low Cost Latest Invented Interior Designing Ideas.",
          data: "22 December,2022",
          link: "#",
          tags: "Living Design",
        },
        {
          photo: "blog-3",
          src: require("@/assets/img/blog-3.jpg"),
          signature: "Interior Design",
          text: "Best For Any Office & Business Interior Solution",
          data: "25 December,2022",
          link: "#",
          tags: "Interior Design",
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

<style lang="scss">
@use "@/assets/style/_variables.scss" as *;

.title {
  &__wrap {
    width: 100%;
    position: relative;
    background-image: url("@/assets/img/4264e5ce6ff1405bc9c6eff15df865f0cd6c8544.jpg");
    background-repeat: no-repeat;
    background-position: center;
    background-size: 100%;
    border-radius: 70px;
    padding: 208px 52px;
  }

  &__body {
    max-width: 500px;
    gap: 18px;
    align-items: flex-start;
  }

  &__h1 {
    font-size: 65px;
    font-weight: 400;
    line-height: 125%;
  }

  &__text {
    line-height: 150%;
  }
}

.projects {
  &__wrap {
    margin-top: 96px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: 1fr 1fr;
    gap: 56px 104px;
    grid-template-areas:
      "item-1 item-2"
      "item-3 item-4";

    .item img {
      max-width: 100%;
    }

    .item-1 {
      grid-area: item-1;

      img {
        border-top-right-radius: 80px;
      }
    }
    .item-2 {
      grid-area: item-2;

      img {
        border-top-left-radius: 80px;
      }
    }
    .item-3 {
      grid-area: item-3;

      img {
        border-bottom-right-radius: 80px;
      }
    }
    .item-4 {
      grid-area: item-4;

      img {
        border-bottom-left-radius: 80px;
      }
    }
  }

  &__cart {
    margin-top: 28px;
    justify-content: space-between;
  }

  &__name {
    font-size: 25px;
    font-weight: 400;
    line-height: 125%;
  }

  &__btn {
    padding: 20px 30px;
    background-color: $color-option;
    border-radius: 50%;
  }
}

.counter {
  background-color: $color-option;
  padding-top: 151px;
  padding-bottom: 151px;

  &__wrap {
    justify-content: space-around;
  }

  &__el {
    gap: 16px;
  }

  &__numb {
    font-size: 85px;
    color: $color;
  }

  .line {
    border-right: 1px solid $color;
    height: 120px;
    margin-left: 76px;
  }
}

.blog {
  &__wrap {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    grid-auto-rows: 1fr;
    gap: 27px;
    margin-top: 52px;
  }

  &__card {
    border: 1px solid #e7e7e7;
    padding: 21px;
    border-radius: 45px;

    &:hover {
      background-color: $color-option;

      .blog__btn {
        background-color: #fff;
      }
    }
  }

  &__img {
    position: relative;
    margin-bottom: 20px;

    img {
      width: 100%;
      border-top-left-radius: 45px;
      border-top-right-radius: 45px;
    }
  }

  &__sign {
    font-size: 16px;
    padding: 8px;
    background-color: #fff;
    border-top-left-radius: 8px;
    border-top-right-radius: 8px;
    border-bottom-right-radius: 8px;
    position: absolute;
    bottom: 20px;
    left: 20px;
  }

  &__name {
    font-size: 25px;
    line-height: 125%;
  }

  &__footer {
    justify-content: space-between;
    margin-top: 30px;
  }

  &__data {
    font-size: 16px;
  }

  &__btn {
    padding: 10px 20px;
    background-color: $color-option;
    border-radius: 50%;
  }
}
</style>

<template>
  <div>
    <HeaderGlobal />
    <TitleImagePageComponent :srcImg="titleImg" />

    <div class="blog-details center" id="blogDetails">
      <div class="blog-details__body d-flex flex-column" v-if="renderCard">
        <h2 class="h2 text-serif">{{ renderCard.text }}</h2>
        <img :src="renderCard.photo" :alt="renderCard.text" />
        <div class="blog__footer d-flex align-center">
          <p class="blog__data">{{ renderCard.data }}</p>
          <p>Interior / {{ renderCard.group }} / {{ renderCard.style }}</p>
        </div>
        <p v-html="renderCard.description"></p>
        <p>
          Embarrassing hidden in the middle of text. All the Lorem Ipsum
          generators on the Internet tend to repeat predefined chunks as
          necessary.
        </p>
        <div class="footnote d-flex align-center flex-column">
          <p class="blog-details__forging header-text text-serif">“</p>
          <p class="blog-details__forging text-serif">
            The details are not the details. They make the design.
          </p>
        </div>
        <h3 class="h2 text-serif">Design sprints are great</h3>
        <p>
          Lorem ipsum dolor sit amet, adipiscing Aliquam eu sem vitae
          turpmaximus.posuere in.Contrary to popular belief.There are many
          variations of passages of Lorem Ipsum available, but the majority have
          suffered.
        </p>
        <ol>
          <li>
            Contrary to popular belief.There are many variations of passages of
            Lorem Ipsum available, but the majority have suffered.
          </li>
          <li>
            Contrary to popular belief.There are many variations of passages of
            Lorem Ipsum available, but the majority have suffered.
          </li>
          <li>
            Contrary to popular belief.There are many variations of passages of
            Lorem Ipsum available, but the majority have suffered.
          </li>
        </ol>
        <img :src="renderCard.slider.photo_2" :alt="renderCard.photo" />
        <p>
          Lorem ipsum dolor sit amet, adipiscing Aliquam eu sem vitae
          turpmaximus.posuere in.Contrary to popular belief.There are many
          variations of passages of Lorem Ipsum available, but the majority have
          suffered.
        </p>
      </div>

      <div class="tags">
        <p class="tags__header text-serif">{{ selectedGroup }}</p>
        <div class="tags__list d-flex">
          <label
            class="tags__el"
            :class="{ active: card.id === selectedCardId }"
            v-for="card in renderCards"
            :key="card.id"
          >
            <input
              type="radio"
              :value="card.id"
              v-model="selectedCardId"
              class="d-none"
            />
            {{ card.style }}
          </label>
        </div>
      </div>
    </div>
    <FooterGlobal />
  </div>
</template>

<script>
import HeaderGlobal from "@/components/HeaderGlobal.vue";
import FooterGlobal from "@/components/FooterGlobal.vue";
import TitleImagePageComponent from "@/components/TitleImagePageComponent.vue";
import { mapGetters } from "vuex";

export default {
  data() {
    return {
      titleImg: require("@/assets/img/title-blog-details.png"),
      // selectedStyle: "",
      selectedGroup: "",
      selectedCardId: null,
    };
  },
  components: {
    HeaderGlobal,
    FooterGlobal,
    TitleImagePageComponent,
  },
  computed: {
    ...mapGetters(["getDesignCards"]),
    // Все карточки в той же группе
    renderCards() {
      return this.getDesignCards.filter(
        (card) => card.group === this.selectedGroup
      );
    },

    // Текущая выбранная карточка
    renderCard() {
      return this.getDesignCards.find(
        (card) => card.id === this.selectedCardId
      );
    },

    // // Стили только для этой группы
    // stylesByGroup() {
    //   return this.getDesignCards.filter(
    //     (card) => card.group === this.selectedGroup
    //   );
    // },
  },
  mounted() {
    this.setFromRoute();
  },
  watch: {
    // Следим за изменением выбранной карточки
    selectedCardId(newId) {
      if (newId && newId !== Number(this.$route.params.id)) {
        this.$router.push({ name: "blogDetails", params: { id: newId } });
      }
    },
    // Следим за сменой маршрута (если URL изменился вручную или по клику)
    "$route.params.id"() {
      this.setFromRoute();
    },
  },
  // mounted() {
  //   // Если нашли карточку — заполняем данные
  //   if (this.renderCard) {
  //     this.selectedGroup = this.renderCard.group;
  //     this.selectedStyle = this.renderCard.style;
  //   }
  //   // Если в query передали group — можно перезаписать (не обязательно)
  //   if (this.$route.query.group) {
  //     this.selectedGroup = this.$route.query.group;
  //   }
  // },
  methods: {
    setFromRoute() {
      const currentId = Number(this.$route.params.id);
      const current = this.getDesignCards.find((card) => card.id === currentId);
      if (current) {
        this.selectedGroup = current.group;
        this.selectedCardId = current.id;
      }
    },
  },
};
</script>

<style lang="scss" scoped></style>

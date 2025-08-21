<template>
  <div>
    <HeaderGlobal />
    <TitleImagePageComponent :srcImg="titleImg" />

    <div class="blog-details center" id="blog-details">
      <div class="blog-details__body" v-if="renderCard">
        <h2 class="h2 text-serif">{{ renderCard.text }}</h2>
        <img :src="renderCard.photo" :alt="renderCard.photo" />
        <p>
          Lorem ipsum dolor sit amet, consectetur adipisicing elit. Incidunt
          tempore cupiditate numquam reiciendis sequi sed necessitatibus aperiam
          hic unde excepturi, iure accusantium doloremque dignissimos corporis
          eveniet id nesciunt facilis commodi quidem, veniam, explicabo
          perspiciatis consequuntur exercitationem soluta. Nemo autem explicabo
          sit eveniet rem quaerat repellat repellendus neque assumenda? Error
          temporibus non minima aliquam? Neque repellendus magni, sequi
          blanditiis esse quisquam, totam quasi voluptatum, consectetur vel
          recusandae nobis debitis consequuntur aperiam soluta distinctio quas
          odio iste provident! Sapiente quia quo facere iste eius in vero illo
          nostrum voluptatem quam sequi ratione error assumenda, optio veniam
          dolore, minima porro fugit excepturi itaque provident accusantium
          praesentium? Illum, atque ex! Iusto repellat, porro et corrupti magnam
          eos dicta animi consequuntur accusamus dolorem autem, maiores
          recusandae laborum totam asperiores ipsum iure. Doloribus voluptates
          nihil veritatis eligendi maxime nemo sapiente perferendis et minima
          beatae necessitatibus quibusdam corrupti libero dolorem id harum
          autem, dolor minus quos reprehenderit labore rem numquam consequatur
          excepturi! Voluptas eos repellendus itaque id? Eius sapiente
          dignissimos vel inventore molestias officia nisi, alias tenetur
          deserunt distinctio doloribus accusantium corporis soluta saepe! Iste
          quis reiciendis animi eveniet placeat qui, tenetur possimus, repellat
          doloribus autem laboriosam rerum beatae, reprehenderit praesentium?
          Ratione facilis dicta distinctio deleniti molestias iusto dolorem
          exercitationem voluptatum odit dolorum sunt voluptatibus ad deserunt,
          aperiam quo, nobis beatae maiores totam explicabo? Explicabo hic nobis
          ut dolor laudantium odit ea, modi, minus repudiandae necessitatibus
          numquam accusamus atque! Doloremque, eius! Quo, fugiat?
          Necessitatibus, iste nostrum. Quidem iure libero laborum sapiente
          similique modi ratione repellat quia facilis labore, magnam
          laudantium, quod dolorum in, tempore atque suscipit earum odio numquam
          distinctio explicabo harum dicta quisquam. Obcaecati voluptas corrupti
          deserunt expedita consectetur aspernatur ipsam corporis nobis fugiat
          ducimus repellendus delectus veritatis quisquam, ullam praesentium
          magni exercitationem ad doloribus dignissimos quo dolorem quaerat. Quo
          id nostrum sit, ex consequuntur necessitatibus velit sapiente
          molestias illo. Fugit nam deleniti earum, quidem molestiae sunt
          explicabo tempore impedit aspernatur, suscipit quia magni
          necessitatibus eligendi rem adipisci dolor ipsa laborum expedita atque
          voluptas assumenda sapiente error. Eligendi officia fugit fugiat
          tenetur eos eveniet fuga ad doloremque ullam sit perferendis quam
          voluptatum beatae saepe blanditiis quasi, voluptate eaque, repellat
          numquam nobis doloribus. Harum, quod, iure earum magni eum ratione
          dolorum exercitationem deleniti quo eaque fuga error quam vero
          repellendus ullam aperiam aliquam? Quidem numquam minima eaque et
          ullam explicabo recusandae corporis consequuntur velit, illo a commodi
          placeat esse temporibus consectetur ratione harum! Quas nostrum ipsa
          dolore deleniti provident, tempore excepturi hic! Reprehenderit,
          delectus. Eius pariatur adipisci minus eaque repudiandae nihil
          laboriosam, quam itaque laborum quisquam voluptas excepturi natus
          neque quaerat iusto magni distinctio impedit corporis atque quo! Eos
          corrupti ducimus consequuntur impedit perspiciatis beatae quis! Ullam
          dolorum ratione hic aut omnis, recusandae perspiciatis, reprehenderit
          sit ipsam temporibus dolor! Id quas pariatur autem, expedita fugit
          quidem aliquid eos illum fuga? Obcaecati dicta officia deleniti
          reiciendis ad facere a nostrum repellat debitis repudiandae
          blanditiis, autem sed voluptates! Dolore eum itaque impedit odio
          facilis obcaecati dicta modi molestias laboriosam, accusamus
          consequatur nihil placeat numquam explicabo blanditiis illo corporis
          illum?
        </p>
      </div>
      <div class="tags">
        <p class="tags__header text-serif">Tags</p>
        <div class="tags__list d-flex">
          <label
            class="tags__el"
            :class="{ active: card.tags === selectedTag }"
            v-for="(card, index) in designCards"
          >
            <input
              type="radio"
              :value="card.tags"
              v-model="selectedTag"
              class="d-none"
            />
            {{ card.tags }}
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

export default {
  data() {
    return {
      titleImg: require("@/assets/img/title-blog-details.png"),
      designCards: [
        {
          photo: require("@/assets/img/blog-1.jpg"),
          signature: "Kitchan Design",
          text: "Let’s Get Solution For Building Construction Work",
          data: "26 December,2022",
          link: "#",
          tags: "Kitchen",
        },
        {
          photo: require("@/assets/img/blog-2.jpg"),
          signature: "Living Design",
          text: "Low Cost Latest Invented Interior Designing Ideas.",
          data: "22 December,2022",
          link: "#",
          tags: "Building",
        },
        {
          photo: require("@/assets/img/blog-3.jpg"),
          signature: "Interior Design",
          text: "Best For Any Office & Business Interior Solution",
          data: "25 December,2022",
          link: "#",
          tags: "Bedroom",
        },
        {
          photo: require("@/assets/img/Photo-5.jpg"),
          signature: "Kitchan Design",
          text: "Let’s Get Solution For Building Construction Work",
          data: "26 December,2022",
          link: "#",
          tags: "Architecture",
        },
        {
          photo: require("@/assets/img/Photo-6.jpg"),
          signature: "Living Design",
          text: "Low Cost Latest Invented Interior Designing Ideas.",
          data: "22 December,2022",
          link: "#",
          tags: "Kitchen Planning",
        },
        {
          photo: require("@/assets/img/Photo-7.jpg"),
          signature: "Interior Design",
          text: "Best For Any Office & Business Interior Solution",
          data: "25 December,2022",
          link: "#",
          tags: "Bedroom Design",
        },
      ],
      selectedTag: "",
    };
  },
  components: {
    HeaderGlobal,
    FooterGlobal,
    TitleImagePageComponent,
  },
  computed: {
    renderCard() {
      return this.designCards.find((card) => card.tags === this.selectedTag);
    },
  },
};
</script>

<style lang="scss" scoped></style>

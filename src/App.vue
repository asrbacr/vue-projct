<template>
  <IndexPage />
</template>

<script>
import IndexPage from "./pages/IndexPage.vue";

export default {
  components: {
    IndexPage,
  },
};
</script>

<style lang="scss">
@use "@/assets/style/_variables.scss" as *;
@import url("@/assets/font/dm-serif-display.css");
@import url("@/assets/font/jost.css");

* {
  margin: 0;
  padding: 0;
  list-style: none;
  text-decoration: none;
  box-sizing: border-box;
  color: $color-text;
}

body {
  font-family: "Jost", sans-serif;
  font-weight: 400;
  font-size: 22px;
  color: $color-text;
  overflow-x: hidden;
}

.center {
  padding-left: calc(50% - 1200px / 2);
  padding-right: calc(50% - 1200px / 2);
}

.text-serif {
  font-family: "DM Serif Display", serif;
}

.d-flex {
  display: flex;
}

.d-none {
  display: none;
}

.flex-column {
  flex-direction: column;
}

.align-center {
  align-items: center;
}

.btn {
  padding: 26px 49px;
  background-color: $color-text;
  color: #fff;
  border-radius: 18px;

  &::after {
    content: url("@/assets/img/arrow.svg");
    margin-left: 10px;
  }
}

.new-el {
  margin-top: 96px;
}

.mb-el {
  margin-bottom: 200px;
}

.h2 {
  font-size: 50px;
  line-height: 125%;
  text-align: center;
  margin-bottom: 8px;
  font-weight: 400;
}

.subtitle {
  line-height: 150%;
  text-align: center;
  width: 60%;
}
</style>

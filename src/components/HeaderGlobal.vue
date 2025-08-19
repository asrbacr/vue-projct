<template>
  <header class="header center d-flex align-center">
    <div class="header__logo d-flex align-center">
      <svg
        width="34"
        height="34"
        viewBox="0 0 34 34"
        fill="none"
        xmlns="http://www.w3.org/2000/svg"
      >
        <path
          d="M0 34.0003H13.4588V24.499C13.4588 22.4853 15.0898 20.8543 17.1035 20.8543C19.1172 20.8543 20.7482 22.4853 20.7482 24.499V34.0003H33.9975V0C15.2211 0 0 15.2211 0 34.0003Z"
          fill="#CDA274"
        />
      </svg>
      <p class="header__name text-serif">Interno</p>
    </div>
    <nav>
      <ul class="header__ul d-flex">
        <li><a href="#">Home</a></li>
        <li><a href="#">Project</a></li>
        <li><a href="#">Blog</a></li>
      </ul>
    </nav>
  </header>
</template>

<script>
export default {};
</script>

<style lang="scss">
@use "@/assets/style/_variables.scss" as *;

.header {
  justify-content: space-between;
  margin: 50px auto;

  &__logo {
    cursor: pointer;
    gap: 10px;

    svg path {
      fill: $color;
    }
  }

  &__name {
    font-size: 40px;
  }

  &__ul {
    gap: 20px;
  }
}
</style>

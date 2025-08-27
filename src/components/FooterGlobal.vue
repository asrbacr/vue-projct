<template>
  <footer class="footer center new-el">
    <div class="footer__left">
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
          ></path>
        </svg>
        <p class="header__name text-serif">Interno</p>
      </div>
      <p class="footer__text">
        It is a long established fact that a reader will be distracted lookings.
      </p>
      <br />
      <p>
        All photos on the website belong to
        <a href="https://www.behance.net/" class="text-center" target="_blank">
          <img
            src="https://a5.behance.net/a4ed801bf012b8101338db26f392dca2387e7713/img/site/favicon.png"
            alt="behance.net"
            width="30"
        /></a>
      </p>
      <div class="footer__links d-flex">
        <a href="https://t.me/asrbacr" target="_blank">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="30"
            height="27"
            viewBox="0 30 150 150"
            fill="none"
          >
            <path
              fill-rule="evenodd"
              clip-rule="evenodd"
              d="M76.33 132.14L62.5 143.73L58.59 144.26L49.84 114.11L19.06 104L113.82 67.8799L118.29 67.9799L103.36 149.19L76.33 132.14ZM100.03 83.1399L56.61 109.17L61.61 130.5L62.98 130.19L68.2 113.73L102.9 83.4799L100.03 83.1399Z"
              fill="#000000"
            />
          </svg>
        </a>
        <a href="https://yaroslavl.hh.ru/resume/5f767120ff09dacbdf0039ed1f44716e4a5a54" target="_blank">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="20"
            height="20"
            viewBox="0 0 70 70"
          >
            <g fill="none" fill-rule="evenodd">
              <g>
                <g>
                  <g>
                    <g>
                      <g transform="translate(0 0)">
                        <circle fill="#000" cx="35" cy="35" r="35" />
                        <path
                          d="M19.557 18.505V30.41c1.812-2.16 3.985-3.25 6.505-3.25 1.298 0 2.46.248 3.503.74 1.046.49 1.828 1.117 2.355 1.877.53.77.89 1.61 1.083 2.538.193.923.29 2.36.29 4.307v12.73H27.66V37.89c0-2.276-.102-3.717-.316-4.33-.214-.615-.59-1.1-1.13-1.457-.543-.365-1.22-.546-2.034-.546-.932 0-1.77.234-2.498.697-.742.467-1.278 1.165-1.615 2.097-.345.933-.516 2.31-.51 4.135l-.006 10.87h-5.624V18.506h5.63"
                          fill="#fff"
                        />
                        <path
                          d="M41.734 18.505V30.41c1.813-2.16 3.984-3.25 6.504-3.25 1.293 0 2.463.248 3.508.74 1.04.49 1.823 1.117 2.35 1.877.53.77.89 1.61 1.082 2.538.193.923.29 2.36.29 4.307v12.73H49.84V37.89c0-2.276-.104-3.717-.32-4.33-.214-.615-.59-1.1-1.132-1.457-.537-.365-1.218-.546-2.033-.546-.932 0-1.77.234-2.498.697-.734.467-1.27 1.165-1.614 2.097-.338.933-.51 2.31-.51 4.135v10.87H36.11V18.506h5.626"
                          fill="#fff"
                        />
                      </g>
                    </g>
                  </g>
                </g>
              </g>
            </g>
          </svg>
        </a>
      </div>
    </div>
    <div class="footer__ref d-flex flex-column">
      <h3 class="footer__h3 text-serif">Pages</h3>
      <RouterLink to="/" class="footer__link">Home</RouterLink>
      <RouterLink to="/project" class="footer__link">Project</RouterLink>
      <RouterLink to="/blog" class="footer__link">Blog</RouterLink>
    </div>
    <div class="footer__ref d-flex flex-column">
      <h3 class="footer__h3 text-serif">Contact</h3>
      <p class="footer__address">
        55 East Birchwood Ave. Brooklyn, New York 11201
      </p>
      <a href="mailto:contact@interno.com">contact@interno.com</a>
      <a href="tel:+11234567890">+1(123) 456 - 7890</a>
    </div>
  </footer>
</template>

<script>
export default {};
</script>

<style lang="scss"></style>

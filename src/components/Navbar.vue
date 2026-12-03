<template>
  <nav
    class="navbar fixed-top navbar-expand-lg navbar-dark scrolling-navbar"
    :class="{ 'top-nav-collapse': isScrolled }"
  >
    <div class="container">
      <a class="navbar-brand" href="#">
        <span class="font-earth brand-text">edgElEss</span>
      </a>
      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navbarSupportedContent"
        aria-controls="navbarSupportedContent"
        aria-expanded="false"
        aria-label="Toggle navigation"
      >
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <ul class="navbar-nav me-auto">
          <li v-for="link in navLinks" :key="link.href" class="nav-item">
            <a class="nav-link" :href="link.href" :target="link.target">{{ link.text }}</a>
          </li>
        </ul>
        <ThemeToggle />
        <ul class="navbar-nav nav-flex-icons">
          <li class="nav-item">
            <a
              :href="downloadLink.href"
              class="text-white hover:text-white font-500 px-1 py-1.5 border border-light rounded waves-effect waves-light px-3"
              >{{ downloadLink.text }}</a
            >
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";
import ThemeToggle from "./ThemeToggle.vue";

const isScrolled = ref(false);

const navLinks = [
  { text: "首页", href: "#" },
  { text: "特性", href: "#feature" },
  { text: "捐赠", href: "#donate" },
  { text: "文档", href: "https://wiki.edgeless.top/v2", target: "_blank" },
  { text: "GitHub", href: "https://github.com/EdgelessPE/Edgeless", target: "_blank" },
];

const downloadLink = { text: "下载", href: "#download" };

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50;
};

onMounted(() => {
  handleScroll();
  window.addEventListener("scroll", handleScroll);
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});
</script>

<style scoped>
.navbar {
  background: transparent;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  z-index: 1040;
  padding: 0.75rem 0;
}

.navbar.top-nav-collapse {
  background: var(--navbar-bg-95) !important;
  backdrop-filter: blur(10px);
  box-shadow: 0 4px 20px var(--black-15);
  padding: 0.5rem 0;
}

.scrolling-navbar {
  padding-top: 10px;
  padding-bottom: 10px;
}

.nav-link {
  position: relative;
  isolation: isolate;
  color: var(--white-9);
  font-weight: 500;
  font-size: 0.95rem;
  padding: 0.5rem 1rem !important;
  border-radius: var(--radius-sm);
  transition: color 0.2s ease;
}

.nav-link::before {
  content: "";
  position: absolute;
  inset: 0.375rem 0;
  z-index: -1;
  border-radius: inherit;
  background-color: var(--white-1);
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.2s ease;
}

.nav-link:hover::before,
.nav-link:focus-visible::before {
  opacity: 1;
}

.nav-link:hover,
.nav-link:focus-visible {
  color: var(--white);
}

.nav-link:focus-visible {
  outline: 2px solid var(--white-7);
  outline-offset: -2px;
  box-shadow: none;
}

.brand-text {
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: 0.05em;
  background: var(--white);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.navbar-toggler {
  border: none;
  padding: 0.5rem;
}

.navbar-toggler:focus {
  box-shadow: none;
}

@media (max-width: 991px) {
  .navbar-collapse {
    background: var(--navbar-bg-98);
    padding: 1rem;
    border-radius: 0 0 0.75rem 0.75rem;
    margin-top: 0.5rem;
  }
}
</style>

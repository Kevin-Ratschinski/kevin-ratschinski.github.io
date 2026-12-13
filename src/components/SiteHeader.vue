<script setup lang="ts">
const navLinks = [
  { label: "Projects", href: "#projects" },
  { label: "About", href: "#about" },
  { label: "Contact", href: "#contact" },
] as const;
</script>

<template>
  <header class="sticky top-0 z-50 border-b border-white/5 bg-black/60 backdrop-blur-md">
    <nav class="mx-auto flex max-w-6xl flex-wrap items-center justify-between px-4 py-2 sm:px-12 sm:py-4" aria-label="Main navigation">
      <a
        href="#hero"
        aria-label="Kevin Ratschinski – Home"
        class="inline-flex min-h-11 min-w-11 items-center whitespace-nowrap font-mono text-sm font-semibold tracking-tight text-white transition-colors hover:text-(--color-accent) sm:min-h-0"
      >
        <span class="min-[28rem]:hidden">kr</span>
        <span class="hidden min-[28rem]:inline">kevin-ratschinski</span>
        <span class="text-(--color-accent)">.</span>
      </a>

      <ul class="flex flex-wrap items-center gap-1 text-sm text-gray-300 sm:gap-2">
        <li v-for="link in navLinks" :key="link.href">
          <a :href="link.href" class="flex min-h-11 items-center rounded-md px-2 transition-colors hover:text-white sm:min-h-0 sm:px-3">
            {{ link.label }}
          </a>
        </li>
      </ul>
    </nav>
  </header>
</template>

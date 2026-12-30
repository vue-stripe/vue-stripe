<script setup lang="ts">
// Seasonal greeting, rendered in the layout-top slot: a small dialog that wishes visitors happy
// holidays and mentions GitHub Sponsors. It opens at most once per browser (STORAGE_KEY) and
// only from SHOW_FROM until SHOW_UNTIL in the visitor's local time, so it retires itself after
// the new year. To turn it off early, remove it from the layout-top slot in theme/index.ts. To
// reuse it next season, move the dates and rename STORAGE_KEY so returning visitors see it again.
// The browser-e2e fixtures set STORAGE_KEY so the greeting never covers the live demos.
import { nextTick, onMounted, ref } from 'vue'
import { withBase } from 'vitepress'
import { Heart } from '@lucide/vue'

const SHOW_FROM = new Date(2026, 11, 15) // December 15, 2026
const SHOW_UNTIL = new Date(2027, 0, 8) // hidden from January 8, 2027
const STORAGE_KEY = 'vue-stripe-holiday-greeting-2026'
const SPONSORS_URL = 'https://github.com/sponsors/jofftiquez'

const open = ref(false)
const dialog = ref<HTMLDialogElement>()

/** Records the visit, so the greeting shows once. Without storage it never shows. */
function seenBefore(): boolean {
  try {
    if (localStorage.getItem(STORAGE_KEY)) return true
    localStorage.setItem(STORAGE_KEY, new Date().toISOString())
    return false
  } catch {
    return true
  }
}

onMounted(async () => {
  const now = new Date()
  if (now < SHOW_FROM || now >= SHOW_UNTIL || seenBefore()) return
  open.value = true
  await nextTick()
  // A modal dialog moves focus inside, closes on Escape, makes the page inert behind it and
  // returns focus when it closes.
  dialog.value?.showModal()
})

const close = () => dialog.value?.close()

// A click on the dialog element itself, not its content, is a click on the backdrop.
function onClick(event: MouseEvent) {
  if (event.target === dialog.value) close()
}
</script>

<template>
  <dialog
    v-if="open"
    ref="dialog"
    class="holiday-greeting"
    aria-labelledby="holiday-greeting-title"
    aria-describedby="holiday-greeting-body"
    @click="onClick"
    @close="open = false"
  >
    <div class="holiday-greeting-content">
      <img
        class="holiday-greeting-logo"
        :src="withBase('/vue-stripe-logo-variant-1-small.png')"
        alt=""
        width="40"
        height="40"
      />
      <p class="holiday-greeting-eyebrow">Season's greetings</p>
      <h2 id="holiday-greeting-title" class="holiday-greeting-title">
        Happy holidays, and a happy new year
      </h2>
      <div id="holiday-greeting-body" class="holiday-greeting-body">
        <p>
          Thank you for building with Vue Stripe this year. Wishing you a restful break and a great
          start to 2027.
        </p>
        <p>
          If Vue Stripe has saved you some time and you'd like to say thanks, you can support its
          development through GitHub Sponsors. It's entirely optional, and it's just as nice to have
          you here.
        </p>
        <p class="holiday-greeting-signature">Joff</p>
      </div>
      <div class="holiday-greeting-actions">
        <button type="button" class="holiday-greeting-button" @click="close">Close</button>
        <a
          class="holiday-greeting-button holiday-greeting-sponsor"
          :href="SPONSORS_URL"
          target="_blank"
          rel="noopener"
          @click="close"
        >
          <Heart :size="16" aria-hidden="true" />
          Sponsor on GitHub
          <span class="visually-hidden">(opens in a new tab)</span>
        </a>
      </div>
    </div>
  </dialog>
</template>

<style scoped>
.holiday-greeting {
  width: calc(100% - 32px);
  max-width: 440px;
  padding: 0;
  border: 1px solid var(--vp-c-divider);
  border-radius: 16px;
  color: var(--vp-c-text-1);
  background-color: var(--vp-c-bg-elv);
  box-shadow: var(--vp-shadow-4);
}

.holiday-greeting::backdrop {
  background-color: rgba(0, 0, 0, 0.45);
}

.dark .holiday-greeting::backdrop {
  background-color: rgba(0, 0, 0, 0.7);
}

@media (prefers-reduced-motion: no-preference) {
  .holiday-greeting[open] {
    animation: holiday-greeting-in 0.2s ease-out;
  }

  .holiday-greeting[open]::backdrop {
    animation: holiday-greeting-fade 0.2s ease-out;
  }
}

@keyframes holiday-greeting-in {
  from {
    opacity: 0;
    transform: translateY(8px) scale(0.98);
  }
}

@keyframes holiday-greeting-fade {
  from {
    opacity: 0;
  }
}

.holiday-greeting-content {
  padding: 28px 28px 24px;
}

.holiday-greeting-logo {
  display: block;
  margin-bottom: 16px;
}

.holiday-greeting-eyebrow {
  margin: 0 0 4px;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.02em;
  text-transform: uppercase;
  color: var(--vp-c-brand-1);
}

.holiday-greeting-title {
  margin: 0 0 12px;
  font-size: 22px;
  font-weight: 600;
  line-height: 1.3;
  text-wrap: balance;
  color: var(--vp-c-text-1);
}

.holiday-greeting-body p {
  margin: 0 0 12px;
  font-size: 15px;
  line-height: 1.6;
  color: var(--vp-c-text-2);
}

.holiday-greeting-body .holiday-greeting-signature {
  margin-bottom: 0;
  font-weight: 500;
  color: var(--vp-c-text-1);
}

.holiday-greeting-actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 24px;
}

.holiday-greeting-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  min-height: 40px;
  padding: 0 18px;
  border: 1px solid var(--vp-c-divider);
  border-radius: 20px;
  font-size: 14px;
  font-weight: 500;
  color: var(--vp-c-text-1);
  background-color: var(--vp-c-bg-soft);
  text-decoration: none;
  cursor: pointer;
  transition:
    border-color 0.2s ease,
    background-color 0.2s ease;
}

.holiday-greeting-button:hover {
  border-color: var(--vp-c-brand-1);
}

.holiday-greeting-button:focus-visible {
  outline: 2px solid var(--vp-c-brand-1);
  outline-offset: 2px;
}

.holiday-greeting-sponsor {
  border-color: transparent;
  color: var(--vp-button-brand-text);
  background-color: var(--vp-button-brand-bg);
}

.holiday-greeting-sponsor:hover {
  border-color: transparent;
  color: var(--vp-button-brand-hover-text);
  background-color: var(--vp-button-brand-hover-bg);
}

@media (max-width: 480px) {
  .holiday-greeting-content {
    padding: 24px 20px 20px;
  }

  .holiday-greeting-actions {
    flex-direction: column-reverse;
  }

  .holiday-greeting-button {
    width: 100%;
  }
}
</style>

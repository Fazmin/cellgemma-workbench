<script lang="ts">
  // A cell: membrane ring, one half shaded in the "induced" colour, and a nucleus
  // in the "repressed" colour.
  let { size = 20 }: { size?: number } = $props();
</script>

<svg width={size} height={size} viewBox="0 0 20 20" aria-hidden="true" class="shrink-0">
  <circle cx="10" cy="10" r="8.25" fill="none" stroke="var(--c-ink)" stroke-width="1.5" />
  <path d="M10 1.75a8.25 8.25 0 0 1 0 16.5z" fill="var(--c-up)" />
  <circle cx="10" cy="10" r="3" fill="var(--c-down)" />
</svg>

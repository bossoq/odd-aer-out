<script lang="ts">
  export let url: string
  export let title: string

  $: encodedUrl = encodeURIComponent(url)
  $: encodedTitle = encodeURIComponent(title)
  $: links = [
    {
      name: 'Facebook',
      href: `https://www.facebook.com/sharer/sharer.php?u=${encodedUrl}&quote=${encodedTitle}`,
      bg: 'bg-[#3b5998]',
      path: 'M18.77 7.46H14.5v-1.9c0-.9.6-1.1 1-1.1h3V.5h-4.33C10.24.5 9.5 3.44 9.5 5.32v2.15h-3v4h3v12h5v-12h3.85l.42-4z'
    },
    {
      name: 'X (Twitter)',
      href: `https://twitter.com/intent/tweet?url=${encodedUrl}&text=${encodedTitle}`,
      bg: 'bg-black',
      path: 'M18.24 2.25h3.31l-7.23 8.26 8.5 11.24h-6.65l-5.21-6.82-5.97 6.82H1.68l7.73-8.84L1.25 2.25h6.83l4.71 6.23 5.45-6.23zm-1.16 17.52h1.83L7.08 4.13H5.12l11.96 15.64z'
    },
    {
      name: 'LINE',
      href: `https://social-plugins.line.me/lineit/share?url=${encodedUrl}`,
      bg: 'bg-[#00b900]',
      path: 'M12 2C6.48 2 2 5.64 2 10.13c0 4.02 3.56 7.39 8.37 8.03.33.07.77.22.88.5.1.26.07.66.03.92l-.14.85c-.04.26-.2 1 .87.55 1.08-.45 5.8-3.42 7.91-5.85C21.37 13.52 22 11.9 22 10.13 22 5.64 17.52 2 12 2z'
    }
  ]
</script>

{#if url}
  <div
    class="w-full fixed top-auto bottom-4 center flex gap-2 pr-4 sm:pr-0 justify-end sm:justify-center"
  >
    {#each links as link (link.name)}
      <!-- eslint-disable svelte/no-navigation-without-resolve -- external share URL -->
      <a
        href={link.href}
        target="_blank"
        rel="noopener noreferrer"
        aria-label="Share on {link.name}"
        class="h-10 w-10 rounded-full flex items-center justify-center text-white {link.bg}"
      >
        <svg viewBox="0 0 24 24" class="h-5 w-5" fill="currentColor" aria-hidden="true">
          <path d={link.path} />
        </svg>
      </a>
      <!-- eslint-enable svelte/no-navigation-without-resolve -->
    {/each}
  </div>
{/if}

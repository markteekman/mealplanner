<script>
  import { onMount } from 'svelte'

  onMount(() => {
    const openAdmin = () => window.location.assign('/admin/')
    const listen = () => window.netlifyIdentity?.on('login', openAdmin)

    // The deferred widget may finish loading after this component mounts.
    if (window.netlifyIdentity) {
      listen()
    } else {
      window.addEventListener('load', listen, { once: true })
    }

    return () => {
      window.removeEventListener('load', listen)
      window.netlifyIdentity?.off('login', openAdmin)
    }
  })
</script>

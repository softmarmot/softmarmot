<script>
    let {
        href,
        isActive = false,
        children,
        ...restAttrs // Catches any extra attributes like class, id, or data-*
    } = $props();
</script>

<li class:active={isActive} {...restAttrs}>
    <a {href}
       aria-current={isActive ? 'location' : undefined}
       class="flex gap-2 items-center hover:text-indigo-300 focus-visible:text-indigo-300 aria-[current]:text-indigo-300 transition-colors duration-300">
        <span class="hash text-indigo-400 text-2xl">#</span>
        <span>{@render children?.()}</span>
    </a>
</li>

<style>
    /* The current section's # glows like a lit neon tube */
    .hash {
        transition: text-shadow 0.3s;
    }

    a[aria-current] .hash {
        text-shadow:
                0 0 4px rgb(129 140 248 / 0.9),
                0 0 12px rgb(129 140 248 / 0.5);
    }
</style>

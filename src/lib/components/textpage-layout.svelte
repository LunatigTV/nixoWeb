<script lang="ts">
    import type {Snippet} from 'svelte';

    interface Props {
        title: string;
        subtitle?: string;
        children: Snippet;
        footerNotice?: Snippet;
    }

    let {title, subtitle, children, footerNotice}: Props = $props();
</script>

<section class="container mx-auto max-w-5xl px-4 py-4">
    <div class="mb-8 text-center">
        <h1 class="text-3xl font-extrabold">{title}</h1>
        {#if subtitle}
            <p class="mt-2 text-sm">{subtitle}</p>
        {/if}
    </div>

    <div class="space-y-6">
        {@render children()}
    </div>

    {#if footerNotice}
        {@render footerNotice()}
    {/if}
</section>
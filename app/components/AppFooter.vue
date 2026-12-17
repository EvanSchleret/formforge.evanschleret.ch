<script setup lang="ts">
const github = useRuntimeConfig().public.github
const year = new Date().getFullYear()
const columns = [
    {
        title: 'Documentation',
        links: [
            { label: 'Getting started', to: '/docs/getting-started' },
            { label: 'Laravel backend', to: '/docs/backend/overview' },
            { label: 'Nuxt client', to: '/docs/client/overview' },
            { label: 'Integration guides', to: '/docs/how-do-i' },
            { label: 'MCP and AI', to: '/docs/mcp-ai' }
        ]
    },
    {
        title: 'Community',
        links: [
            { label: 'Project status', to: '/docs/open-source' },
            { label: 'Releases', to: '/docs/open-source/releases' },
            { label: 'Roadmap', to: '/docs/open-source/roadmap' },
            { label: 'Contributing', to: '/docs/open-source/contributing' },
            { label: 'Get help', to: '/docs/open-source/getting-help' }
        ]
    },
    {
        title: 'Ecosystem',
        links: [
            ...ecosystemFilters,
            { label: 'Packagist', to: 'https://packagist.org/packages/evanschleret/formforge' },
            { label: 'npm', to: 'https://www.npmjs.com/package/@evanschleret/formforgeclient' }
        ]
    }
]

const socials = [
    { label: 'GitHub', icon: 'i-simple-icons-github', to: github.profile },
    { label: 'LinkedIn', icon: 'i-lucide-linkedin', to: 'https://www.linkedin.com/in/evanschleret' },
    { label: 'X', icon: 'i-simple-icons-x', to: 'https://twitter.com/EvanSchleret' }
]
</script>

<template>
    <footer class="border-t border-default bg-muted">
        <UContainer class="home-shell">
            <div class="grid gap-y-10 gap-x-5 grid-cols-2 lg:grid-cols-[1.5fr_1fr_1fr_1fr] py-12 lg:py-16">
                <div class="col-span-2 lg:col-span-1">
                    <NuxtLink
                        to="/"
                        class="inline-flex items-center gap-2 text-xl font-bold tracking-tight text-highlighted"
                    >
                        <img
                            src="/mark.svg"
                            width="32"
                            height="32"
                            alt=""
                        >
                        FormForge
                    </NuxtLink>
                    <p class="text-sm mt-4 text-toned leading-relaxed">
                        Dynamic forms for Laravel and Nuxt.<br>
                        Built by <NuxtLink
                            to="https://evanschleret.ch"
                            class="font-medium hover:underline text-highlighted"
                        >Evan Schleret</NuxtLink>.
                    </p>
                    <div class="mt-4 flex gap-1 -ms-2">
                        <UButton
                            v-for="social in socials"
                            :key="social.label"
                            :to="social.to"
                            :icon="social.icon"
                            :aria-label="social.label"
                            color="neutral"
                            variant="ghost"
                        />
                    </div>
                </div>
                <nav
                    v-for="column in columns"
                    :key="column.title"
                    :aria-label="column.title + ' links'"
                    class="flex flex-col items-start gap-3 text-sm"
                >
                    <h2 class="text-highlighted font-semibold mb-1">
                        {{ column.title }}
                    </h2>
                    <NuxtLink
                        v-for="link in column.links"
                        :key="link.to"
                        :to="link.to"
                        class="text-toned hover:text-primary inline-flex items-center gap-1"
                    >
                        {{ link.label }}
                        <UIcon
                            v-if="link.to.startsWith('https:')"
                            name="i-lucide-arrow-up-right"
                            class="size-3.5"
                        />
                    </NuxtLink>
                </nav>
            </div>
            <div class="border-t border-default flex items-center gap-4 flex-wrap py-5 text-sm text-muted">
                <span class="me-auto">© {{ year }} Evan Schleret</span>
                <NuxtLink
                    to="https://github.com/EvanSchleret/FormForge/blob/main/LICENSE"
                    class="hover:text-primary"
                >MIT License</NuxtLink>
                <UColorModeButton />
            </div>
        </UContainer>
    </footer>
</template>

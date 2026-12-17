<script setup lang="ts">
import { useClipboard } from '@vueuse/core'

const packages = [
    {
        name: 'Laravel backend',
        icon: 'i-simple-icons-laravel',
        color: 'text-red-500',
        description: 'Define schemas, validate submissions and manage revisions in Laravel.',
        command: 'composer require evanschleret/formforge',
        to: '/docs/getting-started/installation/backend'
    },
    {
        name: 'Nuxt client',
        icon: 'i-simple-icons-nuxt',
        color: 'text-emerald-500',
        description: 'Build and render forms with Vue components and typed composables.',
        command: 'bun add @evanschleret/formforgeclient',
        to: '/docs/getting-started/installation/client'
    }
]

const guides = [
    { label: 'How forms work', icon: 'i-lucide-workflow', to: '/docs/concepts', text: 'Follow a schema from draft to submission.' },
    { label: 'Integration guides', icon: 'i-lucide-book-open', to: '/docs/how-do-i', text: 'Find a recipe for your application.' },
    { label: 'MCP and AI', icon: 'i-lucide-bot', to: '/docs/mcp-ai', text: 'Connect your assistant to these docs.' },
    { label: 'Upgrade to v3', icon: 'i-lucide-git-branch', to: '/docs/getting-started/migration-v3', text: 'Migrate existing forms and editors.' }
]

const { copy, copied, text } = useClipboard({ legacy: true })
const toast = useToast()

async function copyCommand(command: string) {
    try {
        await copy(command)
    } catch {
        toast.add({ title: 'Select and copy the command manually', color: 'error' })
    }
}
</script>

<template>
    <UContainer class="home-shell">
        <section class="home-hero">
            <div class="relative z-10">
                <NuxtLink
                    to="/docs/open-source/releases"
                    class="release-link"
                >
                    <UIcon
                        name="i-lucide-git-pull-request"
                        class="size-4"
                    />
                    FormForge v3
                    <span class="text-toned font-normal">What’s new</span>
                    <UIcon
                        name="i-lucide-chevron-right"
                        class="size-3.5"
                    />
                </NuxtLink>
                <h1>
                    <slot
                        name="title"
                        mdc-unwrap="p"
                    />
                </h1>
                <p class="hero-intro">
                    <slot
                        name="description"
                        mdc-unwrap="p"
                    />
                </p>
                <div class="flex flex-wrap gap-3">
                    <UButton
                        to="/docs/getting-started"
                        size="xl"
                        trailing-icon="i-lucide-arrow-right"
                        class="hero-button bg-primary text-inverted"
                    >
                        Get started
                    </UButton>
                    <UButton
                        to="/docs/client/components/formforge-builder-demo"
                        color="neutral"
                        variant="outline"
                        icon="i-lucide-play"
                        size="xl"
                        class="hero-button"
                    >
                        Try the builder
                    </UButton>
                </div>
            </div>
            <div class="diagram-stage">
                <FormDiagram />
            </div>
        </section>

        <section
            aria-label="Install packages"
            class="package-grid"
        >
            <article
                v-for="pkg in packages"
                :key="pkg.name"
                class="package"
            >
                <NuxtLink
                    :to="pkg.to"
                    class="group flex items-center gap-3"
                >
                    <UIcon
                        :name="pkg.icon"
                        class="size-7"
                        :class="pkg.color"
                    />
                    <h2 class="text-highlighted group-hover:text-primary">{{ pkg.name }}</h2>
                    <UIcon
                        name="i-lucide-arrow-up-right"
                        class="ms-auto size-5 text-muted group-hover:text-primary"
                    />
                </NuxtLink>
                <p class="text-toned">
                    {{ pkg.description }}
                </p>
                <div class="install-command">
                    <span
                        aria-hidden="true"
                        class="text-primary"
                    >$</span>
                    <code>{{ pkg.command }}</code>
                    <UButton
                        :icon="copied && text === pkg.command ? 'i-lucide-check' : 'i-lucide-copy'"
                        :aria-label="copied && text === pkg.command ? 'Copied' : 'Copy ' + pkg.name + ' command'"
                        color="neutral"
                        variant="ghost"
                        class="ms-auto shrink-0"
                        @click="copyCommand(pkg.command)"
                    />
                </div>
            </article>
        </section>

        <section class="guide-section">
            <h2>Explore the docs</h2>
            <div class="grid md:grid-cols-2 gap-x-14">
                <NuxtLink
                    v-for="guide in guides"
                    :key="guide.to"
                    :to="guide.to"
                    class="group flex items-center gap-4 py-5 border-t border-default"
                >
                    <UIcon
                        :name="guide.icon"
                        class="size-6 shrink-0 text-primary"
                    />
                    <div>
                        <h3 class="font-semibold text-highlighted group-hover:text-primary">{{ guide.label }}</h3>
                        <p class="mt-1 text-sm text-toned">{{ guide.text }}</p>
                    </div>
                    <UIcon
                        name="i-lucide-arrow-right"
                        class="ms-auto size-4 shrink-0 text-muted group-hover:text-primary"
                    />
                </NuxtLink>
            </div>
        </section>
    </UContainer>
</template>

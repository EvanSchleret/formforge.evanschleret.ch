<script setup lang="ts">
import type { NavigationMenuItem } from '@nuxt/ui'

const githubProfile = useRuntimeConfig().public.github.profile
const route = useRoute()
const mobileOpen = ref(false)
const ecosystemOpen = ref(false)

const navigationItems = computed<NavigationMenuItem[]>(() => [
    { label: 'Documentation', to: '/docs/getting-started', active: route.path.startsWith('/docs/') && !route.path.startsWith('/docs/open-source/releases') && !route.path.endsWith('-demo') },
    { label: 'Playground', to: '/docs/client/components/formforge-builder-demo' },
    { label: 'Releases', to: '/docs/open-source/releases' }
])

const { data: githubStars } = useLazyFetch('/api/github-stars', { server: false, key: 'ecosystem-metadata' })
</script>

<template>
    <UHeader
        v-model:open="mobileOpen"
        :ui="{
            root: 'border-b border-default bg-default/90 backdrop-blur',
            left: 'min-w-0 lg:flex-none lg:me-6',
            center: 'hidden lg:flex min-w-0',
            right: 'items-center gap-1.5 lg:flex-1 lg:justify-end',
            body: 'space-y-6'
        }"
    >
        <template #left>
            <NuxtLink
                to="/"
                class="flex items-center gap-2"
            >
                <img
                    src="/mark.svg"
                    width="34"
                    height="34"
                    alt=""
                >
                <span class="text-xl font-bold tracking-tight text-highlighted">FormForge</span>
            </NuxtLink>
        </template>

        <template #default>
            <UNavigationMenu
                color="neutral"
                variant="link"
                :items="navigationItems"
                class="hidden lg:flex"
            />
            <UPopover
                v-model:open="ecosystemOpen"
                :content="{ sideOffset: 17, collisionPadding: 16 }"
                :ui="{ content: 'w-[56rem] max-h-[var(--reka-popover-content-available-height)] overflow-y-auto rounded-2xl shadow-xl' }"
            >
                <UButton
                    variant="ghost"
                    color="neutral"
                    trailing-icon="i-lucide-chevron-down"
                    class="text-toned"
                    :class="{ 'text-highlighted': route.path === '/ecosystem' }"
                    :ui="{ trailingIcon: ecosystemOpen ? 'size-4 rotate-180' : 'size-4' }"
                >
                    Ecosystem
                </UButton>
                <template #content>
                    <EcosystemMenu @navigate="ecosystemOpen = false" />
                </template>
            </UPopover>
        </template>

        <template #right>
            <UContentSearchButton
                :collapsed="false"
                label="Search docs"
                class="hidden xl:flex w-56 bg-elevated/50 rounded-lg me-2"
            />
            <UContentSearchButton
                class="xl:hidden"
                :collapsed="true"
                color="neutral"
                variant="ghost"
            />

            <UColorModeButton />

            <UButton
                color="neutral"
                variant="ghost"
                icon="i-lucide-github"
                :to="githubProfile"
                target="_blank"
                :label="githubStars?.total?.toString()"
                aria-label="GitHub profile"
                class="hidden sm:inline-flex"
            />
        </template>

        <template #body>
            <UNavigationMenu
                color="neutral"
                variant="link"
                :items="navigationItems"
                highlight
                orientation="vertical"
                class="-mx-2.5 lg:hidden"
            />
            <UCollapsible class="-mt-5">
                <UButton
                    label="Ecosystem"
                    color="neutral"
                    variant="ghost"
                    trailing-icon="i-lucide-chevron-down"
                    class="w-full justify-between px-0"
                />
                <template #content>
                    <div class="pt-3">
                        <EcosystemMenu @navigate="mobileOpen = false" />
                    </div>
                </template>
            </UCollapsible>
            <USeparator />
            <DocsNavigation />
        </template>
    </UHeader>
</template>

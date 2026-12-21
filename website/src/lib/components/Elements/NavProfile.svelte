<script lang="ts">
    import Icon from "@iconify/svelte"

    import * as DropdownMenu from "#lib/components/ui/dropdown-menu/index.ts"

    import ProfilePicPlaceholder from "#lib/assets/images/placeholder/profile.webp"
    import { authClient } from "#lib/modules/auth-client.ts"
    import { GlobalIconography, getApplication } from "#lib/modules/app.svelte.ts"

    const app = getApplication()

    async function logOut() {
        await authClient.signOut()
        app.setSessionToken("")
        window.location.href = "/"
    }
</script>

<DropdownMenu.Root>
    <DropdownMenu.Trigger
        class="cursor-pointer hover:bg-white/7 rounded-full w-10 overflow-hidden md:w-12 flex items-center"
    >
        {#if app.user?.image}
            <img referrerpolicy="no-referrer" alt={`${app.user?.username}'s profile`} class="rounded-full pointer-events-none md:w-12" src={app.user?.image} />
        {:else}
            <img referrerpolicy="no-referrer" alt="Your Profile-Pic" class="rounded-full pointer-events-none md:w-12" src={ProfilePicPlaceholder} />
        {/if}
    </DropdownMenu.Trigger>

    <DropdownMenu.Content align="end" class="text-[#FFFFFFB3] w-45 bg-neutral-800 p-2 shadow-lg border-none">
        {#if app.user}
            <DropdownMenu.Group>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    {#snippet child({ props })}
                        <a {...props} href={`/user/${app.user?.username}`}>
                            <Icon class="text-[13px]" icon={GlobalIconography["Profile"]} /> Profile
                        </a>
                    {/snippet}
                </DropdownMenu.Item>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent md:hidden gap-1.5 text-[12px] cursor-pointer">
                    <Icon class="text-[13px]" icon={GlobalIconography["Create"]} /> Create
                </DropdownMenu.Item>
            </DropdownMenu.Group>

            <DropdownMenu.Separator class="bg-white/15 mx-0.5 my-2" />

            <DropdownMenu.Group>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    <Icon class="text-[13px]" icon={GlobalIconography["Your Novels"]} /> Your Novels
                </DropdownMenu.Item>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    <Icon class="text-[13px]" icon={GlobalIconography["Dashboard"]} /> Dashboard
                </DropdownMenu.Item>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    <Icon class="text-[13px]" icon={GlobalIconography["Analytics"]} /> Analytics
                </DropdownMenu.Item>
            </DropdownMenu.Group>

            <DropdownMenu.Separator class="bg-white/15 mx-0.5 my-2" />

            <DropdownMenu.Group>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    {#snippet child({ props })}
                        <a {...props} href="/terms-of-use/community-guidelines">
                            <Icon class="text-[13px]" icon={GlobalIconography["Community Guidelines"]} /> Community Guide
                        </a>
                    {/snippet}
                </DropdownMenu.Item>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    {#snippet child({ props })}
                        <a {...props} href="/terms-of-use/community-guidelines">
                            <Icon class="text-[13px]" icon={GlobalIconography["Publishing Guidelines"]} /> Publish Guidelines
                        </a>
                    {/snippet}
                </DropdownMenu.Item>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    <Icon class="text-[13px]" icon={GlobalIconography["Content Rules"]} /> Content Rules
                </DropdownMenu.Item>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    {#snippet child({ props })}
                        <a {...props} href="/terms-of-use/privacy-policy">
                            <Icon class="text-[13px]" icon={GlobalIconography["Privacy Policy"]} /> Privacy Policy
                        </a>
                    {/snippet}
                </DropdownMenu.Item>
            </DropdownMenu.Group>

            <DropdownMenu.Separator class="bg-white/15 mx-0.5 my-2" />

            <DropdownMenu.Group>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    <Icon class="text-[13px]" icon="material-symbols:bookmark" /> Bookmarks
                </DropdownMenu.Item>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    <Icon class="text-[13px]" icon="material-symbols:temp-preferences-eco" /> Site Preferences
                </DropdownMenu.Item>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    <Icon class="text-[13px]" icon="material-symbols:settings" /> Settings
                </DropdownMenu.Item>
                <DropdownMenu.Item
                    onSelect={logOut}
                    class="gap-1.5 text-[12px] data-[highlighted]:bg-transparent cursor-pointer hover:text-red-500 focus:text-red-500"
                >
                    <Icon class="text-[13px]" icon="material-symbols:logout-rounded" /> Log Out
                </DropdownMenu.Item>
            </DropdownMenu.Group>
        {:else}
            <DropdownMenu.Group>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    {#snippet child({ props })}
                        <a {...props} href="/login">
                            <Icon class="text-[13px]" icon="material-symbols:login" /> Login
                        </a>
                    {/snippet}
                </DropdownMenu.Item>
                <DropdownMenu.Item class="data-[highlighted]:opacity-100 data-highlighted:text-white font-ui data-[highlighted]:bg-transparent gap-1.5 text-[12px] cursor-pointer">
                    {#snippet child({ props })}
                        <a {...props} href="/sign-up">
                            <Icon class="text-[13px]" icon="material-symbols:person-add-rounded" /> Create Account
                        </a>
                    {/snippet}
                </DropdownMenu.Item>
            </DropdownMenu.Group>
        {/if}
    </DropdownMenu.Content>
</DropdownMenu.Root>
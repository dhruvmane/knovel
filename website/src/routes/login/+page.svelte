<script lang="ts">
  import Icon from "@iconify/svelte";
  import { authClient } from "#lib/modules/auth-client.ts";
  import KnovelWordmark from "#lib/assets/images/knovel/logo.svg"
  
  
  let loadingProvider = $state<"google" | "discord" | null>(null);
  async function providerAuth(provider: "google" | "discord") {
    loadingProvider = provider;
    await authClient.signIn.social({ provider, callbackURL: "/" });
  }

  let usernameOrEmail = $state("");
  let isEmail = $derived((usernameOrEmail.indexOf('@') > 0))
  let username = $derived(!isEmail ? usernameOrEmail : "");
  let email = $derived( isEmail ? usernameOrEmail : "");
  let password = $state("");

  let error = $state("");
  let loading = $state(false);
  
  async function signIn(e: SubmitEvent) {
    e.preventDefault();
    error = "";

    // check if string is username or email:
    usernameOrEmail
    
    loading = true;
    // if not username
    if (!(usernameOrEmail.indexOf('@') < 0)) {
      const { error: err } = await authClient.signIn.email({
        email,
        password,
        callbackURL: "/",
      });
    } else {
      const { error: err } = await authClient.signIn.username({
        password,
        username,
        callbackURL: "/",
      });
    }
    loading = false;
  }

  
</script>


<div class="flex flex-col mx-auto">
  <div class="flex flex-col my-15">
    <div class="w-12"><img src={KnovelWordmark} alt="knovel"></div>
    <h1 class="font-title text-5xl">Login</h1>
  </div>

  <main class="flex flex-col gap-2">
    <form onsubmit={signIn} class="flex flex-col gap-2">
        
      <label class="flex flex-col gap-1 opacity-70">
        Enter Username or Email
        <input bind:value={usernameOrEmail} required type="text" class="px-3 py-1.5 text-white bg-white/5 outline-0" />
      </label>

      <label class="flex flex-col gap-1 opacity-70">
        Enter Password
        <input bind:value={password} required minlength="8" type="password" class="px-3 py-1.5 text-white bg-white/5 outline-0" />
      </label>

      {#if error}<p class="text-red-400 text-sm">{error}</p>{/if}

      <button
        type="submit"
        class="cursor-pointer px-3 py-1.5 text-center bg-white/5 hover:bg-white/30 rounded-md w-full opacity-70 disabled:opacity-30"
      >
        {loading ? "Logging In..." : "Login"}
      </button>
    </form>

    <h1 class="text-center text-[12px] opacity-70 my-2">Or Sign Up by Other Methods</h1>
    <div class="flex flex-col gap-1">
      <button
        onclick={() => providerAuth("discord")}
        disabled={loadingProvider !== null}
        class="cursor-pointer flex min-h-8 items-center gap-2 justify-center px-3 py-1.5 text-center bg-white/5 hover:bg-white/30 rounded-md w-full opacity-70 disabled:cursor-not-allowed disabled:opacity-50"
      >
        {#if loadingProvider === "discord"}
          {@render spinner()}
        {:else}
        <Icon icon="akar-icons:discord-fill" />
          Discord
        {/if}
      </button>
    
      <button
        onclick={() => providerAuth("google")}
        disabled={loadingProvider !== null}
        class="cursor-pointer flex min-h-8 items-center gap-2 justify-center px-3 py-1.5 text-center bg-white/5 hover:bg-white/30 rounded-md w-full opacity-70 disabled:cursor-not-allowed disabled:opacity-50"
      >
        {#if loadingProvider === "google"}
          {@render spinner()}
        {:else}
        <Icon icon="akar-icons:google-fill" />
          Google
        {/if}
      </button>
    </div>
    
    {#snippet spinner()}
      <svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 24 24">
        <path d="M0 0h24v24H0z" fill="none" />
        <g fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2">
          <path stroke-dasharray="18" d="M12 3c4.97 0 9 4.03 9 9">
            <animate fill="freeze" attributeName="stroke-dashoffset" dur="0.3s" values="18;0" />
            <animateTransform attributeName="transform" dur="1.5s" repeatCount="indefinite" type="rotate" values="0 12 12;360 12 12" />
          </path>
          <path stroke-dasharray="60" d="M12 3c4.97 0 9 4.03 9 9c0 4.97 -4.03 9 -9 9c-4.97 0 -9 -4.03 -9 -9c0 -4.97 4.03 -9 9 -9Z" opacity=".3">
            <animate fill="freeze" attributeName="stroke-dashoffset" dur="1.2s" values="60;0" />
          </path>
        </g>
      </svg>
    {/snippet}
  </main>
</div>
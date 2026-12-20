<script lang="ts">
  import Icon from "@iconify/svelte";
  import { authClient } from "#lib/modules/auth-client.ts";
  import KnovelWordmark from "#lib/assets/images/knovel/logo.svg"
  
  let loadingProvider = $state<"google" | "discord" | null>(null);
  async function providerAuth(provider: "google" | "discord", username: string) {
    loadingProvider = provider;
    await authClient.signIn.social({ provider, callbackURL: "/" });
    await authClient.updateUser({
      username,
      displayUsername: username
    })
  }

  let username = $state("");
  let email = $state("");
  let password = $state("");
  let confirmPassword = $state("");

  let usernameAvailable = $state<boolean | null>(null);
  let error = $state("");
  let loading = $state(false);
  let passwordsMatch = $derived<boolean | null>(
      confirmPassword.length === 0 ? null : password === confirmPassword
    );
  let timer: ReturnType<typeof setTimeout>;
  let latestCheck = 0;

  function onUsernameInput() {
    clearTimeout(timer);
    usernameAvailable = null;
    if (username.length < 3) return;

    timer = setTimeout(async () => {
      const id = ++latestCheck;
      const { data } = await authClient.isUsernameAvailable({ username });
      if (id !== latestCheck) return; // stale response
      usernameAvailable = data?.available ?? false;
    }, 400);
  }

  let emailSent = $state(false);
  let resendCooldown = $state(false);
  
  async function signUp(e: SubmitEvent) {
    e.preventDefault();
    error = "";

    if (passwordsMatch === false) {
          error = "Passwords don't match";
          return;
    }
    if (usernameAvailable === false) {
      error = "That username is taken";
      return;
    }

    loading = true;
    const { error: err } = await authClient.signUp.email({
      email,
      password,
      name: username,
      username,
      callbackURL: "/",
    });
    loading = false;

    if (err) error = err.message ?? "Something went wrong";
    emailSent = true;
  }
  
  async function resend() {
      resendCooldown = true;
      await authClient.sendVerificationEmail({ email, callbackURL: "/" });
      setTimeout(() => (resendCooldown = false), 30_000);
  }

</script>


<div class="flex flex-col mx-auto">
    {#if emailSent}
    <div class="flex flex-col gap-3 mt-5 text-center min-w-0 ">
      <h2 class="font-title text-3xl">Check your email</h2>
      <p class="opacity-70 text-sm w-50 min-w-0">
        We sent a verification link to <strong>{email}</strong>. Click it to finish creating your account.
      </p>
      <button
        onclick={resend}
        disabled={resendCooldown}
        class="cursor-pointer px-3 py-1.5 bg-white/5 hover:bg-white/30 rounded-md opacity-70 disabled:opacity-30"
      >
        {resendCooldown ? "Sent, check your inbox" : "Resend email"}
      </button>
    </div>
    {/if}
  <div class="flex flex-col my-15">
    <div class="w-12"><img src={KnovelWordmark} alt="Knovel" /></div>
    <h1 class="font-title text-5xl">Create Account</h1>
  </div>

  <main>
    <form onsubmit={signUp} class="flex flex-col gap-2">
      <label class="flex flex-col gap-1 opacity-70">
        Enter Username
        <input
          bind:value={username}
          oninput={onUsernameInput}
          required
          minlength="3"
          type="text"
          class="px-3 py-1.5 text-white bg-white/5 outline-1
            {usernameAvailable === true ? 'outline-green-400' : ''}
            {usernameAvailable === false ? 'outline-red-500' : ''}
            {usernameAvailable === null ? 'outline-transparent' : ''}"
        />
      </label>

      <label class="flex flex-col gap-1 opacity-70">
        Enter Email
        <input bind:value={email} required type="email" class="px-3 py-1.5 text-white bg-white/5 outline-0" />
      </label>

      <label class="flex flex-col gap-1 opacity-70">
        Enter Password
        <input bind:value={password} required minlength="8" type="password" class="px-3 py-1.5 text-white bg-white/5 outline-0" />
      </label>

      <label class="flex flex-col gap-1 opacity-70">
        Re-enter Password
        <input
          bind:value={confirmPassword}
          required
          type="password"
          class="px-3 py-1.5 text-white bg-white/5 outline-1
            {passwordsMatch === true ? 'outline-green-400' : ''}
            {passwordsMatch === false ? 'outline-red-500' : ''}
            {passwordsMatch === null ? 'outline-transparent' : ''}"
        />
      </label>

      {#if error}<p class="text-red-400 text-sm">{error}</p>{/if}

      <button
        type="submit"
        disabled={loading || usernameAvailable === false}
        class="cursor-pointer px-3 py-1.5 text-center bg-white/5 hover:bg-white/30 rounded-md w-full opacity-70 disabled:opacity-30"
      >
        {loading ? "Creating..." : "Sign Up"}
      </button>
    </form>

    <h1 class="text-center text-[12px] opacity-70 my-2">Or Sign Up by Other Methods</h1>
    <div class="flex flex-col gap-1">
      <button
        onclick={() => providerAuth("discord", username)}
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
        onclick={() => providerAuth("google", username)}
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
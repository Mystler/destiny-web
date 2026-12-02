<script lang="ts">
  // Disable ESLint alert for using @html because highlight.js will sanitize
  /* eslint svelte/no-at-html-tags: 0 */

  import { slide } from "#lib/Animations.js";
  import Card from "#lib/components/Card.svelte";
  import {
    addSequencePrefix,
    copyAgeFile,
    copySdlFile,
    getOnlineList,
    getPlayerList,
    getServerLogs,
    getServerStatus,
    removeSequencePrefix,
    restartDirtsand,
    toggleBanUser,
    updateFanAgeLink,
    viewAgeUpload,
  } from "./admin.remote";
  import hljs from "highlight.js/lib/core";
  import diff from "highlight.js/lib/languages/diff";
  import "highlight.js/styles/github-dark-dimmed.css";
  import { createPatch, OMIT_HEADERS } from "diff";

  hljs.registerLanguage("diff", diff);
  const SDLVersionRegex = /({[^}]+})/gm;

  let { data } = $props();
  let showPlayerBrowser = $state(false);
  let showServerLog = $state(false);
  let selectedLog = $state(0);
  let playerSearch = $state("");
  const status = $derived(await getServerStatus());
  let sdlVersionDiff = $state(false);

  function makeDiff(oldStr: string, newStr: string) {
    if (oldStr === "---" && newStr === "---") return "Nothing to diff.";
    if (oldStr === "---") return "Not installed on server. The file is new.";
    if (newStr === "---") return "No file uploaded.";
    return hljs.highlight(
      createPatch("", oldStr, newStr, undefined, undefined, {
        headerOptions: OMIT_HEADERS,
        stripTrailingCr: true,
        ignoreWhitespace: true,
      }),
      { language: "diff" },
    ).value;
  }
</script>

<svelte:head>
  <title>DestinyURU Admin Panel</title>
  <meta name="description" content="The DestinyURU view for admin stuff." />
</svelte:head>

<h1>Admin Panel</h1>

<div class="p-1">
  {#if status.online}
    <p>🟢 Destiny is online<br /><span class="text-xs text-slate-500">Uptime {status.uptime}</span></p>
  {:else}
    <p>🔴 Destiny is offline</p>
  {/if}
  <p>
    <button type="button" class="link-btn" onclick={() => (showServerLog = !showServerLog)}>Show Server Log</button>
  </p>
  {#if showServerLog}
    {const logs = $derived(await getServerLogs())}
    <div transition:slide class="mx-auto w-full max-w-(--breakpoint-xl) p-2 text-left">
      {#if logs && logs.length > 1}
        <div class="mb-1 flex flex-wrap justify-end gap-2">
          {#each logs as log, idx (log[0])}
            <button class="link-btn" onclick={() => (selectedLog = idx)}>{log[0]}</button>
          {/each}
        </div>
      {/if}
      <code class="block max-h-128 w-full overflow-y-auto rounded-xl bg-slate-700 p-2 whitespace-pre-wrap">
        {logs?.[selectedLog][1] ?? "No logfile found."}
      </code>
    </div>
  {/if}
  <p>{data.stats?.players} avatars on {data.stats?.accounts} accounts.</p>
  <div class="mx-auto max-w-xl p-1">
    <Card>
      <h3>Online Avatars</h3>
      {const avatars = $derived(await getOnlineList())}
      {#if !avatars || avatars.length === 0}
        <p>Nobody is online right now!</p>
      {:else}
        <div class="flex flex-col gap-2">
          <div>{avatars.length} online</div>
          {#each avatars as avatar (avatar.PlayerIdx)}
            <div class="flex flex-wrap items-center gap-4">
              <div>🟢 {avatar.PlayerName}</div>
              <div class="text-xs text-slate-500">(KI# {avatar.PlayerIdx})</div>
              {#if avatar.Location}
                <div class="text-xs text-slate-500">Currently online in {avatar.Location}</div>
              {/if}
            </div>
          {/each}
        </div>
      {/if}
    </Card>
  </div>
  <p>
    <button type="button" class="link-btn" onclick={() => (showPlayerBrowser = !showPlayerBrowser)}>
      Show All Players
    </button>
  </p>
  {#if showPlayerBrowser}
    <div transition:slide class="mx-auto max-w-xl p-1">
      <Card>
        <h3>Player Browser</h3>
        {const avatars = $derived(
          (await getPlayerList())?.filter(
            (x) =>
              x.PlayerName.toLowerCase().includes(playerSearch.toLowerCase()) ||
              x.UserName.toLowerCase().includes(playerSearch.toLowerCase()),
          ),
        )}
        <div class="mb-2">
          <label>Search: <input type="search" class="p-1" bind:value={playerSearch} /></label>
        </div>
        {#if !avatars || avatars.length === 0}
          <p>Nobody is online right now!</p>
        {:else}
          <div class="flex flex-col gap-2">
            {#each avatars as avatar (avatar.PlayerIdx)}
              <div class="flex flex-wrap items-center gap-4">
                <div>{avatar.Online ? "🟢" : "🔴"} {avatar.PlayerName} ({avatar.UserName})</div>
                {#if avatar.AcctFlags & 0x10000}
                  <div class="text-red-400">ACCOUNT BANNED</div>
                {/if}
                <div class="text-xs text-slate-500">(KI# {avatar.PlayerIdx})</div>
                {#if avatar.Online && avatar.Location}
                  <div class="text-xs text-slate-500">
                    Currently online in {avatar.Location}{avatar.InstanceId ? " (" + avatar.InstanceId + ")" : ""}
                  </div>
                {/if}
              </div>
            {/each}
          </div>
        {/if}
      </Card>
    </div>
  {/if}
  <div class="p-1">
    <Card>
      <h3>Age Upload Viewer</h3>
      <div class="flex flex-col gap-2 text-left">
        <form {...viewAgeUpload} class="mb-2">
          <label>Age: <input required {...viewAgeUpload.fields.ageName.as("text")} /></label>
          <input type="submit" value="Check" />
        </form>
        {#each viewAgeUpload.fields.allIssues() as issue (issue.path)}
          <p class="error">{issue.message}</p>
        {/each}
        {#if viewAgeUpload.result}
          <div>Age Diff</div>
          <code class="max-h-128 overflow-y-auto rounded-xl bg-slate-700 p-2 whitespace-pre-wrap">
            {@html makeDiff(viewAgeUpload.result.liveAge, viewAgeUpload.result.age)}
          </code>
          <div>
            SDL Diff <button class="link-btn text-xs" onclick={() => (sdlVersionDiff = false)}>File</button>
            <button class="link-btn text-xs" onclick={() => (sdlVersionDiff = true)}>Version</button>
          </div>
          <code class="max-h-128 overflow-y-auto rounded-xl bg-slate-700 p-2 whitespace-pre-wrap">
            {@html makeDiff(
              sdlVersionDiff
                ? (viewAgeUpload.result.liveSdl.match(SDLVersionRegex)?.pop() ?? "---")
                : viewAgeUpload.result.liveSdl,
              sdlVersionDiff
                ? (viewAgeUpload.result.sdl.match(SDLVersionRegex)?.pop() ?? "---")
                : viewAgeUpload.result.sdl,
            )}
          </code>
          <div>Uploaded Age</div>
          <code class="max-h-128 overflow-y-auto rounded-xl bg-slate-700 p-2 whitespace-pre-wrap">
            {viewAgeUpload.result.age}
          </code>
          {#if viewAgeUpload.result.age !== "---"}
            <input
              type="button"
              class="self-end"
              onclick={async () => {
                if (!confirm("Do you really want to copy this age file?")) return;
                if (!viewAgeUpload.result?.ageName) return;
                try {
                  await copyAgeFile(viewAgeUpload.result?.ageName);
                } catch {
                  alert("Errror copying age file!");
                }
              }}
              value="Copy Age File"
            />
          {/if}
          <div>Uploaded SDL</div>
          <code class="max-h-128 overflow-y-auto rounded-xl bg-slate-700 p-2 whitespace-pre-wrap">
            {viewAgeUpload.result.sdl}
          </code>
          {#if viewAgeUpload.result.sdl !== "---"}
            <input
              type="button"
              class="self-end"
              onclick={async () => {
                if (!confirm("Do you really want to copy this SDL file?")) return;
                if (!viewAgeUpload.result?.ageName) return;
                try {
                  await copySdlFile(viewAgeUpload.result?.ageName);
                } catch {
                  alert("Errror copying SDL file!");
                }
              }}
              value="Copy SDL File"
            />
          {/if}
        {/if}
      </div>
    </Card>
  </div>
  <div class="p-1">
    <Card>
      <h3>Sequence Prefixes</h3>
      <div class="flex flex-col text-left">
        {#each addSequencePrefix.fields.allIssues() as issue (issue.path)}
          <p class="error">{issue.message}</p>
        {/each}
        {#if addSequencePrefix.result?.error}
          <p class="error">{addSequencePrefix.result.error}</p>
        {/if}
        {#if addSequencePrefix.result?.success}
          <p class="success">{addSequencePrefix.result.success}</p>
        {/if}
        <form {...addSequencePrefix}>
          <label class="text-nowrap">
            Sequence Prefix: <input class="w-32" required {...addSequencePrefix.fields.seqPrefix.as("number")} />
          </label>
          <label class="text-nowrap">Age: <input required {...addSequencePrefix.fields.ageName.as("text")} /></label>
          <input type="submit" value="Add" />
        </form>
        {#each updateFanAgeLink.fields.allIssues() as issue (issue.path)}
          <p class="error">{issue.message}</p>
        {/each}
        {#if updateFanAgeLink.result?.error}
          <p class="error">{updateFanAgeLink.result.error}</p>
        {/if}
        {#if updateFanAgeLink.result?.success}
          <p class="success">{updateFanAgeLink.result.success}</p>
        {/if}
        <form {...updateFanAgeLink}>
          <label class="text-nowrap">
            Sequence Prefix: <input class="w-32" required {...updateFanAgeLink.fields.seqPrefix.as("number")} />
          </label>
          <label class="text-nowrap">URL: <input {...updateFanAgeLink.fields.link.as("text")} /></label>
          <input type="submit" value="Set" />
        </form>
        {#each removeSequencePrefix.fields.allIssues() as issue (issue.path)}
          <p class="error">{issue.message}</p>
        {/each}
        {#if removeSequencePrefix.result?.error}
          <p class="error">{removeSequencePrefix.result.error}</p>
        {/if}
        {#if removeSequencePrefix.result?.success}
          <p class="success">{removeSequencePrefix.result.success}</p>
        {/if}
        <form {...removeSequencePrefix}>
          <label>
            Sequence Prefix: <input class="w-32" required {...removeSequencePrefix.fields.seqPrefix.as("number")} />
          </label>
          <input type="submit" value="Remove" />
        </form>
      </div>
    </Card>
  </div>
  <div class="p-1">
    <Card>
      <h3>Users</h3>
      <div class="flex flex-col text-left">
        {#each toggleBanUser.fields.allIssues() as issue (issue.path)}
          <p class="error">{issue.message}</p>
        {/each}
        {#if toggleBanUser.result?.error}
          <p class="error">{toggleBanUser.result.error}</p>
        {/if}
        {#if toggleBanUser.result?.success}
          <p class="success">{toggleBanUser.result.success}</p>
        {/if}
        <form {...toggleBanUser}>
          <label>
            User: <input required {...toggleBanUser.fields.username.as("text")} />
          </label>
          <input type="submit" value="Ban" />
        </form>
      </div>
    </Card>
  </div>
  <div class="p-1">
    <input
      type="button"
      onclick={async () => {
        if (!confirm("Do you really want to restart the Destiny server?")) return;
        try {
          await restartDirtsand();
        } catch {
          alert("Errror restarting Destiny server!");
        }
      }}
      value="Restart Destiny"
    />
  </div>
</div>

<script lang="ts">
  import { config } from "$lib/config.svelte";
  import { providers } from "$lib/providers.svelte";
  import { isOnPrimaryMonitor } from "$lib/utils/glaze_wm_utils.svelte";
  import Pause from "@lucide/svelte/icons/pause";
  import Play from "@lucide/svelte/icons/play";
  import SkipBack from "@lucide/svelte/icons/skip-back";
  import SkipForward from "@lucide/svelte/icons/skip-forward";
  import { fly } from "svelte/transition";
  import Meter from "./Meter.svelte";
  import SmoothDiv from "./SmoothDiv.svelte";
  import type { MediaSession } from "zebar";
  import { untrack } from "svelte";
  import { toggleModes } from "$lib/binding_modes.svelte";

  let media = $derived(providers.media);
  let mediaTimeout: number | null = null;
  let shownSession = $state<MediaSession | null>(null);

  $effect(() => {
    const session = media?.currentSession;
    const prevSession: MediaSession | null = untrack(() => shownSession);
    if (session) {
      if (mediaTimeout) {
        clearTimeout(mediaTimeout);
        mediaTimeout = null;
      }
      shownSession = session;
      return;
    }
    if (prevSession) {
      if (mediaTimeout) {
        return;
      }
      mediaTimeout = setTimeout(() => {
        shownSession = null;
      }, 2000);
    } else {
      shownSession = null;
    }
  });

  const BAR_COUNT = 5;
</script>

<style>
  .eq-bar {
    width: 3px;
    height: 4px;
    border-radius: 9999px;
    background: currentColor;
    color: inherit;
    transition: height 0.15s;
  }

  .eq-container .eq-bar:nth-child(1) { --d: 0.6s; }
  .eq-container .eq-bar:nth-child(2) { --d: 0.45s; }
  .eq-container .eq-bar:nth-child(3) { --d: 0.7s; }
  .eq-container .eq-bar:nth-child(4) { --d: 0.5s; }
  .eq-container .eq-bar:nth-child(5) { --d: 0.8s; }

  .eq-container .eq-bar:nth-child(1) { --delay: 0s; }
  .eq-container .eq-bar:nth-child(2) { --delay: 0.12s; }
  .eq-container .eq-bar:nth-child(3) { --delay: 0.24s; }
  .eq-container .eq-bar:nth-child(4) { --delay: 0.08s; }
  .eq-container .eq-bar:nth-child(5) { --delay: 0.2s; }

  .eq-bar.playing {
    animation-name: eq-bounce;
    animation-duration: var(--d, 0.6s);
    animation-timing-function: ease-in-out;
    animation-iteration-count: infinite;
    animation-direction: alternate;
    animation-delay: var(--delay, 0s);
  }

  @keyframes eq-bounce {
    0% { height: 4px; }
    100% { height: 20px; }
  }
</style>

<SmoothDiv outerClass="flex justify-end">
  {#if isOnPrimaryMonitor() && media && shownSession}
    <div
      transition:fly={{ y: 20, duration: config.transitionDuration }}
      class="flex items-stretch relative"
    >
      {#if !toggleModes.clickThrough}
        <button
          class="transition hover:text-zb-accent hover:scale-125 relative flex justify-end items-center"
          aria-label="Previous"
          onclick={() => media.previous()}
          transition:fly={{ y: 20, duration: config.transitionDuration }}
        >
          <SkipBack class="{toggleModes.clickThrough ? 'absolute' : ''} mx-2" />
        </button>
      {/if}
      <button
        class="relative px-1 gap-x-2 overflow-hidden inline-flex items-center justify-center group transition hover:text-zb-accent"
        aria-label="Toggle"
        onclick={() => media.togglePlayPause()}
      >
        <Meter
          animate={false}
          class="stroke-zb-accent h-8"
          percent={Math.round(
            (shownSession.position / shownSession.endTime) * 100
          )}
        >
          {#if shownSession.isPlaying}
            <Pause class="transition transform group-hover:scale-125" />
          {:else}
            <Play class="transition transform group-hover:scale-125" />
          {/if}
        </Meter>
        <div class="flex items-end gap-[3px] h-5 ml-2 eq-container">
          {#each Array(BAR_COUNT) as _, i}
            <div
              class="eq-bar"
              class:playing={shownSession.isPlaying}

            ></div>
          {/each}
        </div>
      </button>
      <SmoothDiv
        height={false}
        outerClass="flex justify-end"
        innerClass="flex justify-end"
      >
        {#if !toggleModes.clickThrough}
          <button
            class="transition h-full hover:text-zb-accent hover:scale-125 relative flex items-center justify-end"
            aria-label="Next"
            onclick={() => media.next()}
            transition:fly={{ y: 20, duration: config.transitionDuration }}
          >
            <SkipForward
              class="{toggleModes.clickThrough ? 'absolute' : ''} mx-2"
            />
          </button>
        {/if}
      </SmoothDiv>
    </div>
  {/if}
</SmoothDiv>

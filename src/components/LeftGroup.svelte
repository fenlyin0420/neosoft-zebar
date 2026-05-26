<script lang="ts">
  import { isOnPrimaryMonitor } from "$lib/utils/glaze_wm_utils.svelte";
  import Battery from "@lucide/svelte/icons/battery";
  import BatteryCharging from "@lucide/svelte/icons/battery-charging";
  import BatteryFull from "@lucide/svelte/icons/battery-full";
  import BatteryLow from "@lucide/svelte/icons/battery-low";
  import BatteryMedium from "@lucide/svelte/icons/battery-medium";
  import BatteryWarning from "@lucide/svelte/icons/battery-warning";
  import ChevronsDown from "@lucide/svelte/icons/chevrons-down";
  import ChevronsUp from "@lucide/svelte/icons/chevrons-up";
  import Cpu from "@lucide/svelte/icons/cpu";
  import EthernetPort from "@lucide/svelte/icons/ethernet-port";
  import MemoryStick from "@lucide/svelte/icons/memory-stick";
  import Wifi from "@lucide/svelte/icons/wifi";
  import WifiHigh from "@lucide/svelte/icons/wifi-high";
  import WifiLow from "@lucide/svelte/icons/wifi-low";
  import GlobeOff from "@lucide/svelte/icons/globe-off";
  import WifiZero from "@lucide/svelte/icons/wifi-zero";
  import CircleQuestionMark from "@lucide/svelte/icons/circle-question-mark";
  import LogOut from "@lucide/svelte/icons/log-out";
  import RotateCcw from "@lucide/svelte/icons/rotate-ccw";
  import Power from "@lucide/svelte/icons/power";
  import Button from "./Button.svelte";
  import Meter from "./Meter.svelte";
  import * as zebar from "zebar";

  import IconHeartFilled from "@tabler/icons-svelte/icons/heart-filled";
  import { config } from "$lib/config.svelte";
  import { providers } from "$lib/providers.svelte";

  let memory = $derived(providers.memory);
  let cpu = $derived(providers.cpu);
  let battery = $derived(providers.battery);
  let network = $derived(providers.network);

  let powerMenuOpen = $state(false);

  $effect(() => {
    if (powerMenuOpen) {
      function close(e: MouseEvent) {
        const target = e.target as HTMLElement;
        if (!target.closest(".power-dropdown")) {
          powerMenuOpen = false;
        }
      }
      window.addEventListener("click", close);
      return () => window.removeEventListener("click", close);
    }
  });

  function formatNetworkValue(value: number): string {
    let expanded = value.toFixed(4);
    if (value >= 1000) {
      return " " + expanded.slice(0, 4);
    } else {
      return expanded.slice(0, 5);
    }
  }

  async function handlePowerAction(action: string) {
    powerMenuOpen = false;
    try {
      switch (action) {
        case "shutdown":
          await zebar.shellExec("shutdown", ["/s"]);
          break;
        case "restart":
          await zebar.shellExec("shutdown", ["/r"]);
          break;
        case "logout":
          await zebar.shellExec("shutdown", ["/l"]);
          break;
      }
    } catch (err) {
      console.error(`${action} command failed`, err);
    }
  }

  function togglePowerMenu() {
    powerMenuOpen = !powerMenuOpen;
  }
</script>

<div class="flex flex-row gap-3 items-center">
  {#if config.showShutdownButton}
    <div class="relative power-dropdown">
      <Button class="text-zb-icon" callback={togglePowerMenu}>
        <Power class="text-zb-icon" />
      </Button>
      {#if powerMenuOpen}
        <div
          class="absolute top-full left-1/2 -translate-x-1/2 mt-2 min-w-32 bg-zb-base border border-zb-border rounded-base shadow-bar z-50"
        >
          <button
            class="flex items-center gap-2 w-full px-3 py-2 text-zb-text text-sm hover:bg-blend-30 transition-colors"
            onclick={() => handlePowerAction("logout")}
          >
            <LogOut class="w-4 h-4" />
            <span>注销</span>
          </button>
          <button
            class="flex items-center gap-2 w-full px-3 py-2 text-zb-text text-sm hover:bg-blend-30 transition-colors"
            onclick={() => handlePowerAction("restart")}
          >
            <RotateCcw class="w-4 h-4" />
            <span>重启</span>
          </button>
          <button
            class="flex items-center gap-2 w-full px-3 py-2 text-zb-text text-sm hover:bg-blend-30 transition-colors"
            onclick={() => handlePowerAction("shutdown")}
          >
            <Power class="w-4 h-4" />
            <span>关机</span>
          </button>
        </div>
      {/if}
    </div>
  {/if}
  {#if config.showHeartButton}
    <Button
      class="text-zb-icon"
      callback={() => {
        zebar.shellExec("cmd", ["/c", "start", "https://www.bilibili.com"]);
      }}
    >
      <IconHeartFilled class="text-zb-icon" />
    </Button>
  {/if}
  {#if config.showCpuSection}
    <Meter class="stroke-zb-cpu h-8" percent={Math.round(cpu?.usage ?? 0)}>
      <Cpu />
    </Meter>
  {/if}
  {#if config.showMemorySection}
    <Meter
      class="stroke-zb-memory h-8"
      percent={Math.round(memory?.usage ?? 0)}
    >
      <MemoryStick />
    </Meter>
  {/if}
  {#if config.showBatterySection && battery?.state}
    <Meter
      class="stroke-zb-battery-good h-8"
      percent={Math.round(battery?.chargePercent ?? 100)}
    >
      {#if battery?.state === "charging"}
        <BatteryCharging />
      {:else if (battery?.chargePercent ?? 0) < 20}
        <BatteryWarning />
      {:else if (battery?.chargePercent ?? 0) < 50}
        <BatteryLow />
      {:else if (battery?.chargePercent ?? 0) < 80}
        <BatteryMedium />
      {:else if (battery?.chargePercent ?? 0) <= 100}
        <BatteryFull />
      {:else}
        <Battery />
      {/if}
    </Meter>
  {/if}
  {#if config.showNetworkSection && isOnPrimaryMonitor()}
    {#if config.showNetworkSection !== "statistics"}
      <div class="flex flex-row pl-2 items-center gap-1">
        {#if network?.defaultInterface?.type === "ethernet"}
          <EthernetPort />
        {:else if network?.defaultInterface?.type === "wifi"}
          {#if network.defaultGateway!.signalStrength! >= 75}
            <Wifi />
          {:else if network.defaultGateway!.signalStrength! >= 50}
            <WifiHigh />
          {:else if network.defaultGateway!.signalStrength! >= 25}
            <WifiLow />
          {:else}
            <WifiZero />
          {/if}
          {network.defaultGateway?.ssid}
        {:else if network?.defaultInterface!.type}
          <CircleQuestionMark />
        {:else}
          <GlobeOff />
        {/if}
      </div>
    {/if}
    {#if config.showNetworkSection !== "interface" && network?.traffic}
      <div class="flex flex-row items-center gap-2 font-mono">
        {#if network.traffic.received}
          <div class="flex flex-row items-center">
            <ChevronsDown />
            <div class="flex flex-row items-center gap-1">
              <span class="inline-block text-right align-middle min-w-12">
                {formatNetworkValue(network.traffic.received.iecValue)}
              </span>
              <span class="inline-block align-middle min-w-7">
                {network.traffic.received.iecUnit}
              </span>
            </div>
          </div>
        {/if}
        {#if network.traffic.transmitted}
          <div class="flex flex-row items-center">
            <ChevronsUp />
            <div class="flex flex-row items-center gap-1">
              <span class="inline-block text-right align-middle min-w-12">
                {formatNetworkValue(network.traffic.transmitted.iecValue)}
              </span>
              <span class="inline-block align-middle min-w-7">
                {network.traffic.transmitted.iecUnit}
              </span>
            </div>
          </div>
        {/if}
      </div>
    {/if}
  {/if}
</div>

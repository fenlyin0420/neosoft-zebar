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

  // When a VPN/TUN/proxy is active, defaultInterface may be a virtual adapter
  // or null. Try defaultInterface first, then physical wifi/ethernet, then any
  // non-loopback interface with an IP address.
  let networkInterface = $derived(
    network?.defaultInterface ??
    network?.interfaces?.find(
      (i) => i.type === "wifi" || i.type === "ethernet",
    ) ??
    network?.interfaces?.find(
      (i) =>
        i.type !== "loopback" &&
        (i.ipv4Addresses.length > 0 || i.ipv6Addresses.length > 0),
    ) ??
    null,
  );

  // Fallback traffic monitoring via netstat -e. netstat reports total bytes
  // sent/received since boot; we compute per-second deltas between polls.
  let fallbackTraffic = $state<{
    received: { iecValue: number; iecUnit: string };
    transmitted: { iecValue: number; iecUnit: string };
  } | null>(null);

  let netstatOnline = $state(false);
  let prevNetBytes = $state<{
    received: number;
    sent: number;
    ts: number;
  } | null>(null);

  $effect(() => {
    async function poll() {
      try {
        const result = await zebar.shellExec("cmd", ["/c", "netstat -e"]);
        const lines = (result.stdout || "").split("\n");
        for (const line of lines) {
          const nums = line
            .trim()
            .split(/\s+/)
            .filter((p) => !isNaN(Number(p)) && Number(p) > 0)
            .map(Number);
          if (nums.length >= 2 && Math.max(...nums) > 1_000_000) {
            const now = Date.now();
            const received = nums[nums.length - 2];
            const sent = nums[nums.length - 1];
            if (prevNetBytes && prevNetBytes.ts > 0) {
              const elapsed = (now - prevNetBytes.ts) / 1000;
              if (elapsed > 0) {
                fallbackTraffic = {
                  received: formatTraffic(
                    Math.max(0, (received - prevNetBytes.received) / elapsed),
                  ),
                  transmitted: formatTraffic(
                    Math.max(0, (sent - prevNetBytes.sent) / elapsed),
                  ),
                };
              }
            }
            prevNetBytes = { received, sent, ts: now };
            netstatOnline = true;
            break;
          }
        }
      } catch {
        netstatOnline = false;
      }
    }

    poll();
    const interval = setInterval(poll, 2000);
    return () => clearInterval(interval);
  });

  let isNetworkConnected = $derived(
    !!networkInterface ||
    !!network?.traffic ||
    !!network?.defaultGateway ||
    (network?.interfaces?.some(
      (i) =>
        i.type !== "loopback" &&
        (i.ipv4Addresses.length > 0 || i.ipv6Addresses.length > 0),
    ) ??
      false) ||
    netstatOnline,
  );

  function formatTraffic(bytesPerSec: number) {
    const units = ["B", "KiB", "MiB", "GiB"];
    let unitIdx = 0;
    let value = bytesPerSec;
    while (value >= 1024 && unitIdx < units.length - 1) {
      value /= 1024;
      unitIdx++;
    }
    return { iecValue: value, iecUnit: units[unitIdx] };
  }

  let displayTraffic = $derived(network?.traffic ?? fallbackTraffic);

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
        {#if networkInterface?.type === "ethernet"}
          <EthernetPort />
        {:else if networkInterface?.type === "wifi"}
          {#if (network?.defaultGateway?.signalStrength ?? 0) >= 75}
            <Wifi />
          {:else if (network?.defaultGateway?.signalStrength ?? 0) >= 50}
            <WifiHigh />
          {:else if (network?.defaultGateway?.signalStrength ?? 0) >= 25}
            <WifiLow />
          {:else}
            <WifiZero />
          {/if}
          {network?.defaultGateway?.ssid}
        {:else if isNetworkConnected}
          <CircleQuestionMark />
        {:else}
          <GlobeOff />
        {/if}
      </div>
    {/if}
    {#if config.showNetworkSection !== "interface" && displayTraffic}
      <div class="flex flex-row items-center gap-2 font-mono">
        {#if displayTraffic.received}
          <div class="flex flex-row items-center">
            <ChevronsDown />
            <div class="flex flex-row items-center gap-1">
              <span class="inline-block text-right align-middle min-w-12">
                {formatNetworkValue(displayTraffic.received.iecValue)}
              </span>
              <span class="inline-block align-middle min-w-7">
                {displayTraffic.received.iecUnit}
              </span>
            </div>
          </div>
        {/if}
        {#if displayTraffic.transmitted}
          <div class="flex flex-row items-center">
            <ChevronsUp />
            <div class="flex flex-row items-center gap-1">
              <span class="inline-block text-right align-middle min-w-12">
                {formatNetworkValue(displayTraffic.transmitted.iecValue)}
              </span>
              <span class="inline-block align-middle min-w-7">
                {displayTraffic.transmitted.iecUnit}
              </span>
            </div>
          </div>
        {/if}
      </div>
    {/if}
  {/if}
</div>

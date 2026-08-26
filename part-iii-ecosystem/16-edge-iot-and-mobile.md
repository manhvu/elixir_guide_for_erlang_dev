# Chapter 16 — Edge, IoT & Mobile

OTP is not limited to servers. Three stacks push BEAM toward hardware — each
keeps the same process/supervision model at different scales.

## 16.1 Mental Model First

> - **Nerves** = BEAM on Linux (full OS)
> - **AtomVM** = BEAM on microcontrollers (no OS)
> - **Mob/Dala** = BEAM inside mobile apps (native UI)

```mermaid
flowchart TD
    SRC["Elixir / Erlang source"]
    SRC --> NERVES["Nerves<br/>(Buildroot Linux)"]
    SRC --> ATOM["AtomVM<br/>(compact BEAM)"]
    SRC --> MOB["Mob/Dala<br/>(BEAM embedded)"]
    NERVES --> LINUX["Linux device<br/>RPi · BeagleBone · custom boards"]
    ATOM --> MCU["MCU<br/>ESP32 · STM32 · RP2040"]
    MOB --> MOBILE["iOS / Android<br/>native UI"]
```

## 16.2 Nerves — Embedded Linux Firmware

Nerves cross-compiles your Elixir app + BEAM + a minimal Linux (Buildroot)
into a firmware image. Boots straight into your supervision tree in ~3
seconds.

```mermaid
flowchart TD
    EX["Elixir"] --> NR["Nerves<br/>Buildroot + tooling"]
    NR --> DEV["Linux device"]
    DEV --> HW["GPIO · Sensors ·<br/>Network · Storage"]
```

Key libraries:

| Package | Role |
|---------|------|
| `nerves_runtime` | firmware info, hardware access |
| `vintage_net` | network configuration |
| `circuits_gpio` / `circuits_i2c` / `circuits_spi` | hardware buses |
| `nerves_pack` / `ring_logger` | networking defaults, ring logging |

Step-by-step first firmware:

```bash
mix archive.install hex nerves_bootstrap
mix nerves.new my_device
cd my_device
export MIX_TARGET=rpi4          # Raspberry Pi 4 target
mix deps.get
mix firmware                     # produces .fw image
mix burn <sd-card-device>        # write to SD card, boot the device
```

Great fits: industrial gateways, robotics, edge nodes, kiosks, device
telemetry.

### Targets, Toolchains, and What's in a .fw

Each `MIX_TARGET` pulls a prebuilt **system** — Buildroot Linux + BEAM for
that board — plus a cross-**toolchain**, cached under `~/.nerves` and
versioned in `mix.exs`. Your app cross-compiles against them and **fwup**
assembles the `.fw` image:

| Target | Board class | Notes |
|--------|-------------|-------|
| `rpi0` / `rpi` / `rpi4` | Raspberry Pi family | the usual starters |
| `bbb` | BeagleBone Black | industrial I/O heritage |
| `grisp2` | GRiSP2 | purpose-built OTP hardware |
| `x86_64` | generic PC/VM | kiosks, laptop dev |

Inside the image: a minimal read-only rootfs, your release, and fwup
**slots** — A/B partitions enabling atomic upgrades and rollback, which is
what the update story below leans on.

### Network Config and Reaching the Device

`vintage_net` models interfaces as supervised processes — each NIC is a
child whose configuration is a plain map:

```elixir
# config/target.exs (evaluated on-device)
config :vintage_net,
  regulatory_domain: "US",
  config: [
    {"eth0", %{type: VintageNetEthernet, ipv4: %{method: :dhcp}}},
    {"wlan0",
     %{
       type: VintageNetWiFi,
       vintage_net_wifi: %{
         networks: [%{key_mgmt: :wpa_psk, ssid: "shop-floor", psk: "..."}]
       },
       ipv4: %{method: :dhcp}
     }}
  ]
```

Inspect at runtime like any process state:
`VintageNet.get_by_prefix(["interface"])`. Once booted, the device is just a
BEAM node on your LAN:

```bash
ssh nerves.local                    # drops straight into IEx on the device
iex> Nerves.Runtime.KV.get_all_active()   # firmware provenance
```

No adb, no serial-console ritual (though UART remains the rescue hatch) —
it's `remsh` with a power plug.

## 16.3 AtomVM — Microcontrollers, No OS

AtomVM is a compact BEAM implementation (~200KB flash, ~100KB RAM) running
directly on ESP32, STM32, RP2040:

- Preemptive scheduler, GenServers, supervisors — yes, really
- Native modules written in C/Rust for hardware access
- No operating system; boots to OTP semantics on bare metal

```mermaid
flowchart TD
    SRC["Elixir / Erlang"] --> AVM["AtomVM<br/>compact BEAM"]
    AVM --> MCU["Microcontroller<br/>ESP32 / STM32 / RP2040"]
    MCU --> IO["Sensors · Actuators ·<br/>BLE · WiFi"]
```

Use when Linux is too heavy: battery sensors, small actuators, BLE devices.

### Constraints vs the Full BEAM

AtomVM is a reimplementation, not a port — plan around the deltas:

| Capability | Full BEAM (Nerves) | AtomVM |
|------------|--------------------|--------|
| Processes, supervisors, GenServer | yes | yes |
| Binary/term semantics | complete | core subset |
| Distribution (`net_kernel`) | yes | no — raw sockets instead |
| OTP breadth (crypto, ssl, …) | extensive | selective per platform |
| RAM floor | tens of MB (Linux) | ~100 KB class |

Hardware access follows the Erlang tradition of thin native edges: C/Rust
native modules compiled into the VM image, reached from ordinary Elixir
calls. The architectural pattern from servers holds here too — keep native
code dumb and narrow, model the device as a supervised process (§16.5), and
let restarts absorb flaky buses. When a sensor fleet outgrows MCU limits the
escape hatch is architectural, not linguistic: AtomVM nodes report to a
Nerves gateway, which reports to your cluster.

## 16.4 Mobile — Mob & Dala

Both embed BEAM inside native iOS/Android apps with real native UI (not web
views):

| | Mob | Dala |
|-|-----|------|
| Approach | BEAM/OTP inside the app | Rust-powered native layer + BEAM + Edge AI |
| UI | SwiftUI / Jetpack Compose | SwiftUI / Jetpack Compose |
| Status | Active, used in production | Emerging, Rust-based |
| Integration | NIFs for platform APIs | Rust NIFs, unified layer |

Pipelines:

```mermaid
flowchart LR
    subgraph MOBPIPE["Mob"]
        E1["Elixir → OTP/BEAM"] --> M1["Mob"] --> U1["Native UI<br/>iOS / Android"]
    end
    subgraph DALAPIPE["Dala"]
        E2["Elixir/OTP → BEAM"] --> R2["Rust native layer"] --> U2["Native UI<br/>iOS / Android"]
    end
```

Your OTP skills apply directly: offline state machines, background sync, and
fault-tolerant local services inside the app.

## 16.5 The Same OTP Model Represents a Device

The pattern that transfers: **a peripheral is a process.**

```elixir
defmodule TemperatureSensor do
  use GenServer

  def start_link(opts \\ []),
    do: GenServer.start_link(__MODULE__, opts, name: __MODULE__)

  def read, do: GenServer.call(__MODULE__, :read)

  @impl true
  def init(_opts) do
    # On real hardware: {:ok, ref} = Circuits.GPIO.open(pin, :input)
    {:ok, %{value: 23.5, unit: :celsius}}
  end

  @impl true
  def handle_call(:read, _from, state), do: {:reply, state.value, state}

  @impl true
  def handle_info(:tick, state) do
    new_value = state.value + Enum.random(-5..5) / 10   # drift ±0.5°
    Process.send_after(self(), :tick, 1000)
    {:noreply, %{state | value: new_value}}
  end
end

{:ok, _pid} = TemperatureSensor.start_link()
Process.send_after(TemperatureSensor, :tick, 1000)
TemperatureSensor.read()      #=> 23.5 (then watch it drift via :sys.get_state/1)
```

Fully runnable in IEx or a Livebook cell. Note `Enum.random/1` picks from
the range — `:rand.uniform/1` only accepts a positive integer bound, so
`:rand.uniform(-5..5)` would crash. On real hardware the state represents a
sensor, actuator, connection, or device controller — all supervised,
fault-tolerant, distributable.

## 16.6 Supervision Tree for a Device

```mermaid
flowchart TD
    APP["Device Application"] --> SUP["Device.Supervisor"]
    SUP --> TS["TemperatureSensor<br/>GenServer"]
    SUP --> HS["HumiditySensor<br/>GenServer"]
    SUP --> MOTOR["MotorController<br/>GenServer"]
    SUP --> MQTT["MQTTClient → Cloud"]
    SUP --> OTA["OTAUpdater → firmware"]
    SUP --> WD["Watchdog<br/>hardware watchdog"]
    APP --> RUNTIME["Nerves.Runtime<br/>firmware · network · hw"]
```

A watchdog restarting a hung motor controller is `:one_for_one` — no special
embedded framework required. The tree you've drawn a hundred times for
servers *is* the firmware architecture.

### Firmware Updates: burn, Upload, OTA

Three escalation levels, all fwup underneath:

```bash
mix burn <sd-card-device>    # factory install — SD card in hand
mix upload nerves.local      # push over SSH: build, stream, swap slot;
                             # device reboots into the new slot atomically
```

True OTA swaps only the transport, not the mechanism: the device polls a
firmware server (or subscribes over MQTT), downloads the `.fw`, and fwup
validates signatures before touching slots. A failed upgrade falls back to
the previous slot — the supervisor's crash-recovery instinct, applied to
images. Because slots make upgrades atomic you ship often; because the BEAM
is there, you can also hot-patch *inside* a running slot when a restart
would drop live connections.

## Checkpoint

1. Which stack would you pick for a $2 microcontroller? A gateway box?
2. What replaces "driver code" in the AtomVM world?
3. How does a crashed sensor process recover?

<details><summary>Answers</summary>

1. AtomVM for bare-metal MCUs; Nerves for Linux-class devices/gateways.
2. Native modules in C/Rust exposed to the VM.
3. Its supervisor restarts it per strategy; siblings continue untouched.
</details>

## Explore More

- [Nerves getting started](https://hexdocs.pm/nerves/getting-started.html) —
  install the toolchain, blink an LED, burn real firmware
- [Nerves projects list](https://nerves-project.org/) — hardware targets,
  community firmware examples
- [AtomVM docs](https://www.atomvm.net/) — ESP32 port guides and the
  Erlang/Elixir API subset supported
- [vintage_net docs](https://hexdocs.pm/vintage_net/) — network configuration
  you'll configure on every real device
- Exercise idea: take Ch 09's release workflow knowledge to hardware —
  `mix firmware` is `mix release` with a Buildroot rootfs; diff the two trees

**Next:** [Chapter 17 — Nx Fundamentals](../part-iv-ai/17-nx-fundamentals.md)

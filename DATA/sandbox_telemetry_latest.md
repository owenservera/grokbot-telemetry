# sandbox_telemetry_parse — 2026-12-11 19:02:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4283018 lines=9614
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9437 |
| `store_fuse_start` | 159 |
| `egress_tunnel` | 13 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 9437} |
| `chromeGpuPssKb` | {'int': 9437} |
| `chromeOtherPssKb` | {'int': 9437} |
| `chromeProcesses` | {'int': 9437} |
| `chromeProfiles` | {'int': 9437} |
| `chromeRendererMaxPssKb` | {'int': 9437} |
| `chromeRendererPssKb` | {'int': 9437} |
| `chromeRenderers` | {'int': 9437} |
| `chromeTabs` | {'int': 9437} |
| `chromeTabsProbedProfiles` | {'int': 9437} |
| `chromeUtilityPssKb` | {'int': 9437} |
| `desktopPssKb` | {'int': 9437} |
| `hostPssKb` | {'int': 9437} |
| `kind` | {'str': 9437} |
| `memAvailableKb` | {'int': 9437} |
| `memTotalKb` | {'int': 9437} |
| `otherPssKb` | {'int': 9437} |
| `processes` | {'int': 9437} |
| `pssFallbackProcesses` | {'int': 9437} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 159} |
| `kind` | {'str': 159} |
| `source` | {'str': 159} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-11 22:46:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4349749 lines=9790
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9579 |
| `store_fuse_start` | 193 |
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
| `chromeBrowserPssKb` | {'int': 9579} |
| `chromeGpuPssKb` | {'int': 9579} |
| `chromeOtherPssKb` | {'int': 9579} |
| `chromeProcesses` | {'int': 9579} |
| `chromeProfiles` | {'int': 9579} |
| `chromeRendererMaxPssKb` | {'int': 9579} |
| `chromeRendererPssKb` | {'int': 9579} |
| `chromeRenderers` | {'int': 9579} |
| `chromeTabs` | {'int': 9579} |
| `chromeTabsProbedProfiles` | {'int': 9579} |
| `chromeUtilityPssKb` | {'int': 9579} |
| `desktopPssKb` | {'int': 9579} |
| `hostPssKb` | {'int': 9579} |
| `kind` | {'str': 9579} |
| `memAvailableKb` | {'int': 9579} |
| `memTotalKb` | {'int': 9579} |
| `otherPssKb` | {'int': 9579} |
| `processes` | {'int': 9579} |
| `pssFallbackProcesses` | {'int': 9579} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 193} |
| `kind` | {'str': 193} |
| `source` | {'str': 193} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

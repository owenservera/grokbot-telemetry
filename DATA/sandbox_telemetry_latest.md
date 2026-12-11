# sandbox_telemetry_parse — 2026-12-11 09:35:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4112758 lines=9169
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9074 |
| `store_fuse_start` | 77 |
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
| `chromeBrowserPssKb` | {'int': 9074} |
| `chromeGpuPssKb` | {'int': 9074} |
| `chromeOtherPssKb` | {'int': 9074} |
| `chromeProcesses` | {'int': 9074} |
| `chromeProfiles` | {'int': 9074} |
| `chromeRendererMaxPssKb` | {'int': 9074} |
| `chromeRendererPssKb` | {'int': 9074} |
| `chromeRenderers` | {'int': 9074} |
| `chromeTabs` | {'int': 9074} |
| `chromeTabsProbedProfiles` | {'int': 9074} |
| `chromeUtilityPssKb` | {'int': 9074} |
| `desktopPssKb` | {'int': 9074} |
| `hostPssKb` | {'int': 9074} |
| `kind` | {'str': 9074} |
| `memAvailableKb` | {'int': 9074} |
| `memTotalKb` | {'int': 9074} |
| `otherPssKb` | {'int': 9074} |
| `processes` | {'int': 9074} |
| `pssFallbackProcesses` | {'int': 9074} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 77} |
| `kind` | {'str': 77} |
| `source` | {'str': 77} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-11 07:48:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4086012 lines=9094
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9018 |
| `store_fuse_start` | 58 |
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
| `chromeBrowserPssKb` | {'int': 9018} |
| `chromeGpuPssKb` | {'int': 9018} |
| `chromeOtherPssKb` | {'int': 9018} |
| `chromeProcesses` | {'int': 9018} |
| `chromeProfiles` | {'int': 9018} |
| `chromeRendererMaxPssKb` | {'int': 9018} |
| `chromeRendererPssKb` | {'int': 9018} |
| `chromeRenderers` | {'int': 9018} |
| `chromeTabs` | {'int': 9018} |
| `chromeTabsProbedProfiles` | {'int': 9018} |
| `chromeUtilityPssKb` | {'int': 9018} |
| `desktopPssKb` | {'int': 9018} |
| `hostPssKb` | {'int': 9018} |
| `kind` | {'str': 9018} |
| `memAvailableKb` | {'int': 9018} |
| `memTotalKb` | {'int': 9018} |
| `otherPssKb` | {'int': 9018} |
| `processes` | {'int': 9018} |
| `pssFallbackProcesses` | {'int': 9018} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 58} |
| `kind` | {'str': 58} |
| `source` | {'str': 58} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

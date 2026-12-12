# sandbox_telemetry_parse — 2026-12-12 09:44:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4531126 lines=10288
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9961 |
| `store_fuse_start` | 309 |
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
| `chromeBrowserPssKb` | {'int': 9961} |
| `chromeGpuPssKb` | {'int': 9961} |
| `chromeOtherPssKb` | {'int': 9961} |
| `chromeProcesses` | {'int': 9961} |
| `chromeProfiles` | {'int': 9961} |
| `chromeRendererMaxPssKb` | {'int': 9961} |
| `chromeRendererPssKb` | {'int': 9961} |
| `chromeRenderers` | {'int': 9961} |
| `chromeTabs` | {'int': 9961} |
| `chromeTabsProbedProfiles` | {'int': 9961} |
| `chromeUtilityPssKb` | {'int': 9961} |
| `desktopPssKb` | {'int': 9961} |
| `hostPssKb` | {'int': 9961} |
| `kind` | {'str': 9961} |
| `memAvailableKb` | {'int': 9961} |
| `memTotalKb` | {'int': 9961} |
| `otherPssKb` | {'int': 9961} |
| `processes` | {'int': 9961} |
| `pssFallbackProcesses` | {'int': 9961} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 309} |
| `kind` | {'str': 309} |
| `source` | {'str': 309} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-12 12:01:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4571807 lines=10398
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10047 |
| `store_fuse_start` | 333 |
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
| `chromeBrowserPssKb` | {'int': 10047} |
| `chromeGpuPssKb` | {'int': 10047} |
| `chromeOtherPssKb` | {'int': 10047} |
| `chromeProcesses` | {'int': 10047} |
| `chromeProfiles` | {'int': 10047} |
| `chromeRendererMaxPssKb` | {'int': 10047} |
| `chromeRendererPssKb` | {'int': 10047} |
| `chromeRenderers` | {'int': 10047} |
| `chromeTabs` | {'int': 10047} |
| `chromeTabsProbedProfiles` | {'int': 10047} |
| `chromeUtilityPssKb` | {'int': 10047} |
| `desktopPssKb` | {'int': 10047} |
| `hostPssKb` | {'int': 10047} |
| `kind` | {'str': 10047} |
| `memAvailableKb` | {'int': 10047} |
| `memTotalKb` | {'int': 10047} |
| `otherPssKb` | {'int': 10047} |
| `processes` | {'int': 10047} |
| `pssFallbackProcesses` | {'int': 10047} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 333} |
| `kind` | {'str': 333} |
| `source` | {'str': 333} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

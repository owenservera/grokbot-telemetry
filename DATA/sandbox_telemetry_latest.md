# sandbox_telemetry_parse — 2026-12-11 08:22:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4093242 lines=9115
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9033 |
| `store_fuse_start` | 64 |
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
| `chromeBrowserPssKb` | {'int': 9033} |
| `chromeGpuPssKb` | {'int': 9033} |
| `chromeOtherPssKb` | {'int': 9033} |
| `chromeProcesses` | {'int': 9033} |
| `chromeProfiles` | {'int': 9033} |
| `chromeRendererMaxPssKb` | {'int': 9033} |
| `chromeRendererPssKb` | {'int': 9033} |
| `chromeRenderers` | {'int': 9033} |
| `chromeTabs` | {'int': 9033} |
| `chromeTabsProbedProfiles` | {'int': 9033} |
| `chromeUtilityPssKb` | {'int': 9033} |
| `desktopPssKb` | {'int': 9033} |
| `hostPssKb` | {'int': 9033} |
| `kind` | {'str': 9033} |
| `memAvailableKb` | {'int': 9033} |
| `memTotalKb` | {'int': 9033} |
| `otherPssKb` | {'int': 9033} |
| `processes` | {'int': 9033} |
| `pssFallbackProcesses` | {'int': 9033} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 64} |
| `kind` | {'str': 64} |
| `source` | {'str': 64} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

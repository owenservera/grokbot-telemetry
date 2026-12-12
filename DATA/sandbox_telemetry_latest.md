# sandbox_telemetry_parse — 2026-12-12 14:03:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4606386 lines=10492
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10120 |
| `store_fuse_start` | 354 |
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
| `chromeBrowserPssKb` | {'int': 10120} |
| `chromeGpuPssKb` | {'int': 10120} |
| `chromeOtherPssKb` | {'int': 10120} |
| `chromeProcesses` | {'int': 10120} |
| `chromeProfiles` | {'int': 10120} |
| `chromeRendererMaxPssKb` | {'int': 10120} |
| `chromeRendererPssKb` | {'int': 10120} |
| `chromeRenderers` | {'int': 10120} |
| `chromeTabs` | {'int': 10120} |
| `chromeTabsProbedProfiles` | {'int': 10120} |
| `chromeUtilityPssKb` | {'int': 10120} |
| `desktopPssKb` | {'int': 10120} |
| `hostPssKb` | {'int': 10120} |
| `kind` | {'str': 10120} |
| `memAvailableKb` | {'int': 10120} |
| `memTotalKb` | {'int': 10120} |
| `otherPssKb` | {'int': 10120} |
| `processes` | {'int': 10120} |
| `pssFallbackProcesses` | {'int': 10120} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 354} |
| `kind` | {'str': 354} |
| `source` | {'str': 354} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

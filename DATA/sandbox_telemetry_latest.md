# sandbox_telemetry_parse — 2026-12-12 13:35:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4598406 lines=10471
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10103 |
| `store_fuse_start` | 350 |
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
| `chromeBrowserPssKb` | {'int': 10103} |
| `chromeGpuPssKb` | {'int': 10103} |
| `chromeOtherPssKb` | {'int': 10103} |
| `chromeProcesses` | {'int': 10103} |
| `chromeProfiles` | {'int': 10103} |
| `chromeRendererMaxPssKb` | {'int': 10103} |
| `chromeRendererPssKb` | {'int': 10103} |
| `chromeRenderers` | {'int': 10103} |
| `chromeTabs` | {'int': 10103} |
| `chromeTabsProbedProfiles` | {'int': 10103} |
| `chromeUtilityPssKb` | {'int': 10103} |
| `desktopPssKb` | {'int': 10103} |
| `hostPssKb` | {'int': 10103} |
| `kind` | {'str': 10103} |
| `memAvailableKb` | {'int': 10103} |
| `memTotalKb` | {'int': 10103} |
| `otherPssKb` | {'int': 10103} |
| `processes` | {'int': 10103} |
| `pssFallbackProcesses` | {'int': 10103} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 350} |
| `kind` | {'str': 350} |
| `source` | {'str': 350} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

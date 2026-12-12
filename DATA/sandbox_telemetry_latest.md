# sandbox_telemetry_parse — 2026-12-12 14:48:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4620776 lines=10528
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10151 |
| `store_fuse_start` | 359 |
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
| `chromeBrowserPssKb` | {'int': 10151} |
| `chromeGpuPssKb` | {'int': 10151} |
| `chromeOtherPssKb` | {'int': 10151} |
| `chromeProcesses` | {'int': 10151} |
| `chromeProfiles` | {'int': 10151} |
| `chromeRendererMaxPssKb` | {'int': 10151} |
| `chromeRendererPssKb` | {'int': 10151} |
| `chromeRenderers` | {'int': 10151} |
| `chromeTabs` | {'int': 10151} |
| `chromeTabsProbedProfiles` | {'int': 10151} |
| `chromeUtilityPssKb` | {'int': 10151} |
| `desktopPssKb` | {'int': 10151} |
| `hostPssKb` | {'int': 10151} |
| `kind` | {'str': 10151} |
| `memAvailableKb` | {'int': 10151} |
| `memTotalKb` | {'int': 10151} |
| `otherPssKb` | {'int': 10151} |
| `processes` | {'int': 10151} |
| `pssFallbackProcesses` | {'int': 10151} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 359} |
| `kind` | {'str': 359} |
| `source` | {'str': 359} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-11 23:51:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4367300 lines=9838
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9616 |
| `store_fuse_start` | 204 |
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
| `chromeBrowserPssKb` | {'int': 9616} |
| `chromeGpuPssKb` | {'int': 9616} |
| `chromeOtherPssKb` | {'int': 9616} |
| `chromeProcesses` | {'int': 9616} |
| `chromeProfiles` | {'int': 9616} |
| `chromeRendererMaxPssKb` | {'int': 9616} |
| `chromeRendererPssKb` | {'int': 9616} |
| `chromeRenderers` | {'int': 9616} |
| `chromeTabs` | {'int': 9616} |
| `chromeTabsProbedProfiles` | {'int': 9616} |
| `chromeUtilityPssKb` | {'int': 9616} |
| `desktopPssKb` | {'int': 9616} |
| `hostPssKb` | {'int': 9616} |
| `kind` | {'str': 9616} |
| `memAvailableKb` | {'int': 9616} |
| `memTotalKb` | {'int': 9616} |
| `otherPssKb` | {'int': 9616} |
| `processes` | {'int': 9616} |
| `pssFallbackProcesses` | {'int': 9616} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 204} |
| `kind` | {'str': 204} |
| `source` | {'str': 204} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

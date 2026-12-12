# sandbox_telemetry_parse — 2026-12-12 07:26:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4490377 lines=10177
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9875 |
| `store_fuse_start` | 284 |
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
| `chromeBrowserPssKb` | {'int': 9875} |
| `chromeGpuPssKb` | {'int': 9875} |
| `chromeOtherPssKb` | {'int': 9875} |
| `chromeProcesses` | {'int': 9875} |
| `chromeProfiles` | {'int': 9875} |
| `chromeRendererMaxPssKb` | {'int': 9875} |
| `chromeRendererPssKb` | {'int': 9875} |
| `chromeRenderers` | {'int': 9875} |
| `chromeTabs` | {'int': 9875} |
| `chromeTabsProbedProfiles` | {'int': 9875} |
| `chromeUtilityPssKb` | {'int': 9875} |
| `desktopPssKb` | {'int': 9875} |
| `hostPssKb` | {'int': 9875} |
| `kind` | {'str': 9875} |
| `memAvailableKb` | {'int': 9875} |
| `memTotalKb` | {'int': 9875} |
| `otherPssKb` | {'int': 9875} |
| `processes` | {'int': 9875} |
| `pssFallbackProcesses` | {'int': 9875} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 284} |
| `kind` | {'str': 284} |
| `source` | {'str': 284} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

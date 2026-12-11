# sandbox_telemetry_parse — 2026-12-12 00:32:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4376942 lines=9866
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9636 |
| `store_fuse_start` | 212 |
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
| `chromeBrowserPssKb` | {'int': 9636} |
| `chromeGpuPssKb` | {'int': 9636} |
| `chromeOtherPssKb` | {'int': 9636} |
| `chromeProcesses` | {'int': 9636} |
| `chromeProfiles` | {'int': 9636} |
| `chromeRendererMaxPssKb` | {'int': 9636} |
| `chromeRendererPssKb` | {'int': 9636} |
| `chromeRenderers` | {'int': 9636} |
| `chromeTabs` | {'int': 9636} |
| `chromeTabsProbedProfiles` | {'int': 9636} |
| `chromeUtilityPssKb` | {'int': 9636} |
| `desktopPssKb` | {'int': 9636} |
| `hostPssKb` | {'int': 9636} |
| `kind` | {'str': 9636} |
| `memAvailableKb` | {'int': 9636} |
| `memTotalKb` | {'int': 9636} |
| `otherPssKb` | {'int': 9636} |
| `processes` | {'int': 9636} |
| `pssFallbackProcesses` | {'int': 9636} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 212} |
| `kind` | {'str': 212} |
| `source` | {'str': 212} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-12 11:27:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4561866 lines=10371
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 10026 |
| `store_fuse_start` | 327 |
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
| `chromeBrowserPssKb` | {'int': 10026} |
| `chromeGpuPssKb` | {'int': 10026} |
| `chromeOtherPssKb` | {'int': 10026} |
| `chromeProcesses` | {'int': 10026} |
| `chromeProfiles` | {'int': 10026} |
| `chromeRendererMaxPssKb` | {'int': 10026} |
| `chromeRendererPssKb` | {'int': 10026} |
| `chromeRenderers` | {'int': 10026} |
| `chromeTabs` | {'int': 10026} |
| `chromeTabsProbedProfiles` | {'int': 10026} |
| `chromeUtilityPssKb` | {'int': 10026} |
| `desktopPssKb` | {'int': 10026} |
| `hostPssKb` | {'int': 10026} |
| `kind` | {'str': 10026} |
| `memAvailableKb` | {'int': 10026} |
| `memTotalKb` | {'int': 10026} |
| `otherPssKb` | {'int': 10026} |
| `processes` | {'int': 10026} |
| `pssFallbackProcesses` | {'int': 10026} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 327} |
| `kind` | {'str': 327} |
| `source` | {'str': 327} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-11 20:38:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4314424 lines=9696
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9504 |
| `store_fuse_start` | 174 |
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
| `chromeBrowserPssKb` | {'int': 9504} |
| `chromeGpuPssKb` | {'int': 9504} |
| `chromeOtherPssKb` | {'int': 9504} |
| `chromeProcesses` | {'int': 9504} |
| `chromeProfiles` | {'int': 9504} |
| `chromeRendererMaxPssKb` | {'int': 9504} |
| `chromeRendererPssKb` | {'int': 9504} |
| `chromeRenderers` | {'int': 9504} |
| `chromeTabs` | {'int': 9504} |
| `chromeTabsProbedProfiles` | {'int': 9504} |
| `chromeUtilityPssKb` | {'int': 9504} |
| `desktopPssKb` | {'int': 9504} |
| `hostPssKb` | {'int': 9504} |
| `kind` | {'str': 9504} |
| `memAvailableKb` | {'int': 9504} |
| `memTotalKb` | {'int': 9504} |
| `otherPssKb` | {'int': 9504} |
| `processes` | {'int': 9504} |
| `pssFallbackProcesses` | {'int': 9504} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 174} |
| `kind` | {'str': 174} |
| `source` | {'str': 174} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

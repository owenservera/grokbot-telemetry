# sandbox_telemetry_parse — 2026-12-11 06:18:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4055429 lines=9018
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8952 |
| `store_fuse_start` | 48 |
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
| `chromeBrowserPssKb` | {'int': 8952} |
| `chromeGpuPssKb` | {'int': 8952} |
| `chromeOtherPssKb` | {'int': 8952} |
| `chromeProcesses` | {'int': 8952} |
| `chromeProfiles` | {'int': 8952} |
| `chromeRendererMaxPssKb` | {'int': 8952} |
| `chromeRendererPssKb` | {'int': 8952} |
| `chromeRenderers` | {'int': 8952} |
| `chromeTabs` | {'int': 8952} |
| `chromeTabsProbedProfiles` | {'int': 8952} |
| `chromeUtilityPssKb` | {'int': 8952} |
| `desktopPssKb` | {'int': 8952} |
| `hostPssKb` | {'int': 8952} |
| `kind` | {'str': 8952} |
| `memAvailableKb` | {'int': 8952} |
| `memTotalKb` | {'int': 8952} |
| `otherPssKb` | {'int': 8952} |
| `processes` | {'int': 8952} |
| `pssFallbackProcesses` | {'int': 8952} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 48} |
| `kind` | {'str': 48} |
| `source` | {'str': 48} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

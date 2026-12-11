# sandbox_telemetry_parse — 2026-12-11 04:54:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4032156 lines=8954
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8903 |
| `store_fuse_start` | 33 |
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
| `chromeBrowserPssKb` | {'int': 8903} |
| `chromeGpuPssKb` | {'int': 8903} |
| `chromeOtherPssKb` | {'int': 8903} |
| `chromeProcesses` | {'int': 8903} |
| `chromeProfiles` | {'int': 8903} |
| `chromeRendererMaxPssKb` | {'int': 8903} |
| `chromeRendererPssKb` | {'int': 8903} |
| `chromeRenderers` | {'int': 8903} |
| `chromeTabs` | {'int': 8903} |
| `chromeTabsProbedProfiles` | {'int': 8903} |
| `chromeUtilityPssKb` | {'int': 8903} |
| `desktopPssKb` | {'int': 8903} |
| `hostPssKb` | {'int': 8903} |
| `kind` | {'str': 8903} |
| `memAvailableKb` | {'int': 8903} |
| `memTotalKb` | {'int': 8903} |
| `otherPssKb` | {'int': 8903} |
| `processes` | {'int': 8903} |
| `pssFallbackProcesses` | {'int': 8903} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 33} |
| `kind` | {'str': 33} |
| `source` | {'str': 33} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

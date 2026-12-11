# sandbox_telemetry_parse — 2026-12-11 18:34:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4275854 lines=9594
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9422 |
| `store_fuse_start` | 154 |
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
| `chromeBrowserPssKb` | {'int': 9422} |
| `chromeGpuPssKb` | {'int': 9422} |
| `chromeOtherPssKb` | {'int': 9422} |
| `chromeProcesses` | {'int': 9422} |
| `chromeProfiles` | {'int': 9422} |
| `chromeRendererMaxPssKb` | {'int': 9422} |
| `chromeRendererPssKb` | {'int': 9422} |
| `chromeRenderers` | {'int': 9422} |
| `chromeTabs` | {'int': 9422} |
| `chromeTabsProbedProfiles` | {'int': 9422} |
| `chromeUtilityPssKb` | {'int': 9422} |
| `desktopPssKb` | {'int': 9422} |
| `hostPssKb` | {'int': 9422} |
| `kind` | {'str': 9422} |
| `memAvailableKb` | {'int': 9422} |
| `memTotalKb` | {'int': 9422} |
| `otherPssKb` | {'int': 9422} |
| `processes` | {'int': 9422} |
| `pssFallbackProcesses` | {'int': 9422} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 154} |
| `kind` | {'str': 154} |
| `source` | {'str': 154} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

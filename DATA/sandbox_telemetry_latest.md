# sandbox_telemetry_parse — 2026-12-11 02:29:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3988260 lines=8837
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8810 |
| `egress_tunnel` | 13 |
| `store_fuse_start` | 9 |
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
| `chromeBrowserPssKb` | {'int': 8810} |
| `chromeGpuPssKb` | {'int': 8810} |
| `chromeOtherPssKb` | {'int': 8810} |
| `chromeProcesses` | {'int': 8810} |
| `chromeProfiles` | {'int': 8810} |
| `chromeRendererMaxPssKb` | {'int': 8810} |
| `chromeRendererPssKb` | {'int': 8810} |
| `chromeRenderers` | {'int': 8810} |
| `chromeTabs` | {'int': 8810} |
| `chromeTabsProbedProfiles` | {'int': 8810} |
| `chromeUtilityPssKb` | {'int': 8810} |
| `desktopPssKb` | {'int': 8810} |
| `hostPssKb` | {'int': 8810} |
| `kind` | {'str': 8810} |
| `memAvailableKb` | {'int': 8810} |
| `memTotalKb` | {'int': 8810} |
| `otherPssKb` | {'int': 8810} |
| `processes` | {'int': 8810} |
| `pssFallbackProcesses` | {'int': 8810} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 9} |
| `kind` | {'str': 9} |
| `source` | {'str': 9} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

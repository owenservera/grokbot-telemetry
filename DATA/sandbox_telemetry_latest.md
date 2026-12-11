# sandbox_telemetry_parse — 2026-12-11 05:13:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4037353 lines=8968
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8914 |
| `store_fuse_start` | 36 |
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
| `chromeBrowserPssKb` | {'int': 8914} |
| `chromeGpuPssKb` | {'int': 8914} |
| `chromeOtherPssKb` | {'int': 8914} |
| `chromeProcesses` | {'int': 8914} |
| `chromeProfiles` | {'int': 8914} |
| `chromeRendererMaxPssKb` | {'int': 8914} |
| `chromeRendererPssKb` | {'int': 8914} |
| `chromeRenderers` | {'int': 8914} |
| `chromeTabs` | {'int': 8914} |
| `chromeTabsProbedProfiles` | {'int': 8914} |
| `chromeUtilityPssKb` | {'int': 8914} |
| `desktopPssKb` | {'int': 8914} |
| `hostPssKb` | {'int': 8914} |
| `kind` | {'str': 8914} |
| `memAvailableKb` | {'int': 8914} |
| `memTotalKb` | {'int': 8914} |
| `otherPssKb` | {'int': 8914} |
| `processes` | {'int': 8914} |
| `pssFallbackProcesses` | {'int': 8914} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 36} |
| `kind` | {'str': 36} |
| `source` | {'str': 36} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

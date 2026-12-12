# sandbox_telemetry_parse — 2026-12-12 05:04:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4447067 lines=10062
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9783 |
| `store_fuse_start` | 261 |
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
| `chromeBrowserPssKb` | {'int': 9783} |
| `chromeGpuPssKb` | {'int': 9783} |
| `chromeOtherPssKb` | {'int': 9783} |
| `chromeProcesses` | {'int': 9783} |
| `chromeProfiles` | {'int': 9783} |
| `chromeRendererMaxPssKb` | {'int': 9783} |
| `chromeRendererPssKb` | {'int': 9783} |
| `chromeRenderers` | {'int': 9783} |
| `chromeTabs` | {'int': 9783} |
| `chromeTabsProbedProfiles` | {'int': 9783} |
| `chromeUtilityPssKb` | {'int': 9783} |
| `desktopPssKb` | {'int': 9783} |
| `hostPssKb` | {'int': 9783} |
| `kind` | {'str': 9783} |
| `memAvailableKb` | {'int': 9783} |
| `memTotalKb` | {'int': 9783} |
| `otherPssKb` | {'int': 9783} |
| `processes` | {'int': 9783} |
| `pssFallbackProcesses` | {'int': 9783} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 261} |
| `kind` | {'str': 261} |
| `source` | {'str': 261} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-11 13:39:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4185384 lines=9358
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9229 |
| `store_fuse_start` | 111 |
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
| `chromeBrowserPssKb` | {'int': 9229} |
| `chromeGpuPssKb` | {'int': 9229} |
| `chromeOtherPssKb` | {'int': 9229} |
| `chromeProcesses` | {'int': 9229} |
| `chromeProfiles` | {'int': 9229} |
| `chromeRendererMaxPssKb` | {'int': 9229} |
| `chromeRendererPssKb` | {'int': 9229} |
| `chromeRenderers` | {'int': 9229} |
| `chromeTabs` | {'int': 9229} |
| `chromeTabsProbedProfiles` | {'int': 9229} |
| `chromeUtilityPssKb` | {'int': 9229} |
| `desktopPssKb` | {'int': 9229} |
| `hostPssKb` | {'int': 9229} |
| `kind` | {'str': 9229} |
| `memAvailableKb` | {'int': 9229} |
| `memTotalKb` | {'int': 9229} |
| `otherPssKb` | {'int': 9229} |
| `processes` | {'int': 9229} |
| `pssFallbackProcesses` | {'int': 9229} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 111} |
| `kind` | {'str': 111} |
| `source` | {'str': 111} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

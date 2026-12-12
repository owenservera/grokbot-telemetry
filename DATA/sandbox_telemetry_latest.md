# sandbox_telemetry_parse — 2026-12-12 07:19:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4487518 lines=10169
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9869 |
| `store_fuse_start` | 282 |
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
| `chromeBrowserPssKb` | {'int': 9869} |
| `chromeGpuPssKb` | {'int': 9869} |
| `chromeOtherPssKb` | {'int': 9869} |
| `chromeProcesses` | {'int': 9869} |
| `chromeProfiles` | {'int': 9869} |
| `chromeRendererMaxPssKb` | {'int': 9869} |
| `chromeRendererPssKb` | {'int': 9869} |
| `chromeRenderers` | {'int': 9869} |
| `chromeTabs` | {'int': 9869} |
| `chromeTabsProbedProfiles` | {'int': 9869} |
| `chromeUtilityPssKb` | {'int': 9869} |
| `desktopPssKb` | {'int': 9869} |
| `hostPssKb` | {'int': 9869} |
| `kind` | {'str': 9869} |
| `memAvailableKb` | {'int': 9869} |
| `memTotalKb` | {'int': 9869} |
| `otherPssKb` | {'int': 9869} |
| `processes` | {'int': 9869} |
| `pssFallbackProcesses` | {'int': 9869} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 282} |
| `kind` | {'str': 282} |
| `source` | {'str': 282} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-11 19:33:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4294693 lines=9644
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9462 |
| `store_fuse_start` | 164 |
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
| `chromeBrowserPssKb` | {'int': 9462} |
| `chromeGpuPssKb` | {'int': 9462} |
| `chromeOtherPssKb` | {'int': 9462} |
| `chromeProcesses` | {'int': 9462} |
| `chromeProfiles` | {'int': 9462} |
| `chromeRendererMaxPssKb` | {'int': 9462} |
| `chromeRendererPssKb` | {'int': 9462} |
| `chromeRenderers` | {'int': 9462} |
| `chromeTabs` | {'int': 9462} |
| `chromeTabsProbedProfiles` | {'int': 9462} |
| `chromeUtilityPssKb` | {'int': 9462} |
| `desktopPssKb` | {'int': 9462} |
| `hostPssKb` | {'int': 9462} |
| `kind` | {'str': 9462} |
| `memAvailableKb` | {'int': 9462} |
| `memTotalKb` | {'int': 9462} |
| `otherPssKb` | {'int': 9462} |
| `processes` | {'int': 9462} |
| `pssFallbackProcesses` | {'int': 9462} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 164} |
| `kind` | {'str': 164} |
| `source` | {'str': 164} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

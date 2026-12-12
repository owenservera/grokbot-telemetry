# sandbox_telemetry_parse — 2026-12-12 07:57:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4497609 lines=10198
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 9890 |
| `store_fuse_start` | 290 |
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
| `chromeBrowserPssKb` | {'int': 9890} |
| `chromeGpuPssKb` | {'int': 9890} |
| `chromeOtherPssKb` | {'int': 9890} |
| `chromeProcesses` | {'int': 9890} |
| `chromeProfiles` | {'int': 9890} |
| `chromeRendererMaxPssKb` | {'int': 9890} |
| `chromeRendererPssKb` | {'int': 9890} |
| `chromeRenderers` | {'int': 9890} |
| `chromeTabs` | {'int': 9890} |
| `chromeTabsProbedProfiles` | {'int': 9890} |
| `chromeUtilityPssKb` | {'int': 9890} |
| `desktopPssKb` | {'int': 9890} |
| `hostPssKb` | {'int': 9890} |
| `kind` | {'str': 9890} |
| `memAvailableKb` | {'int': 9890} |
| `memTotalKb` | {'int': 9890} |
| `otherPssKb` | {'int': 9890} |
| `processes` | {'int': 9890} |
| `pssFallbackProcesses` | {'int': 9890} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 290} |
| `kind` | {'str': 290} |
| `source` | {'str': 290} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

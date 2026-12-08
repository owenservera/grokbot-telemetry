# sandbox_telemetry_parse — 2026-12-08 19:23:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2881626 lines=6381
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6367 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6367} |
| `chromeGpuPssKb` | {'int': 6367} |
| `chromeOtherPssKb` | {'int': 6367} |
| `chromeProcesses` | {'int': 6367} |
| `chromeProfiles` | {'int': 6367} |
| `chromeRendererMaxPssKb` | {'int': 6367} |
| `chromeRendererPssKb` | {'int': 6367} |
| `chromeRenderers` | {'int': 6367} |
| `chromeTabs` | {'int': 6367} |
| `chromeTabsProbedProfiles` | {'int': 6367} |
| `chromeUtilityPssKb` | {'int': 6367} |
| `desktopPssKb` | {'int': 6367} |
| `hostPssKb` | {'int': 6367} |
| `kind` | {'str': 6367} |
| `memAvailableKb` | {'int': 6367} |
| `memTotalKb` | {'int': 6367} |
| `otherPssKb` | {'int': 6367} |
| `processes` | {'int': 6367} |
| `pssFallbackProcesses` | {'int': 6367} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

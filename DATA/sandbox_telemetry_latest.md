# sandbox_telemetry_parse — 2026-12-04 23:51:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1103582 lines=2450
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2438 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 2438} |
| `chromeGpuPssKb` | {'int': 2438} |
| `chromeOtherPssKb` | {'int': 2438} |
| `chromeProcesses` | {'int': 2438} |
| `chromeProfiles` | {'int': 2438} |
| `chromeRendererMaxPssKb` | {'int': 2438} |
| `chromeRendererPssKb` | {'int': 2438} |
| `chromeRenderers` | {'int': 2438} |
| `chromeTabs` | {'int': 2438} |
| `chromeTabsProbedProfiles` | {'int': 2438} |
| `chromeUtilityPssKb` | {'int': 2438} |
| `desktopPssKb` | {'int': 2438} |
| `hostPssKb` | {'int': 2438} |
| `kind` | {'str': 2438} |
| `memAvailableKb` | {'int': 2438} |
| `memTotalKb` | {'int': 2438} |
| `otherPssKb` | {'int': 2438} |
| `processes` | {'int': 2438} |
| `pssFallbackProcesses` | {'int': 2438} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

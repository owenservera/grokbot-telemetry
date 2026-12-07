# sandbox_telemetry_parse — 2026-12-07 19:05:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2387231 lines=5287
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5275 |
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
| `chromeBrowserPssKb` | {'int': 5275} |
| `chromeGpuPssKb` | {'int': 5275} |
| `chromeOtherPssKb` | {'int': 5275} |
| `chromeProcesses` | {'int': 5275} |
| `chromeProfiles` | {'int': 5275} |
| `chromeRendererMaxPssKb` | {'int': 5275} |
| `chromeRendererPssKb` | {'int': 5275} |
| `chromeRenderers` | {'int': 5275} |
| `chromeTabs` | {'int': 5275} |
| `chromeTabsProbedProfiles` | {'int': 5275} |
| `chromeUtilityPssKb` | {'int': 5275} |
| `desktopPssKb` | {'int': 5275} |
| `hostPssKb` | {'int': 5275} |
| `kind` | {'str': 5275} |
| `memAvailableKb` | {'int': 5275} |
| `memTotalKb` | {'int': 5275} |
| `otherPssKb` | {'int': 5275} |
| `processes` | {'int': 5275} |
| `pssFallbackProcesses` | {'int': 5275} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

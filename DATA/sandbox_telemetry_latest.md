# sandbox_telemetry_parse — 2026-12-08 03:48:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2571988 lines=5695
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5683 |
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
| `chromeBrowserPssKb` | {'int': 5683} |
| `chromeGpuPssKb` | {'int': 5683} |
| `chromeOtherPssKb` | {'int': 5683} |
| `chromeProcesses` | {'int': 5683} |
| `chromeProfiles` | {'int': 5683} |
| `chromeRendererMaxPssKb` | {'int': 5683} |
| `chromeRendererPssKb` | {'int': 5683} |
| `chromeRenderers` | {'int': 5683} |
| `chromeTabs` | {'int': 5683} |
| `chromeTabsProbedProfiles` | {'int': 5683} |
| `chromeUtilityPssKb` | {'int': 5683} |
| `desktopPssKb` | {'int': 5683} |
| `hostPssKb` | {'int': 5683} |
| `kind` | {'str': 5683} |
| `memAvailableKb` | {'int': 5683} |
| `memTotalKb` | {'int': 5683} |
| `otherPssKb` | {'int': 5683} |
| `processes` | {'int': 5683} |
| `pssFallbackProcesses` | {'int': 5683} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

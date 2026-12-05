# sandbox_telemetry_parse — 2026-12-05 21:44:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1488845 lines=3302
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3290 |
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
| `chromeBrowserPssKb` | {'int': 3290} |
| `chromeGpuPssKb` | {'int': 3290} |
| `chromeOtherPssKb` | {'int': 3290} |
| `chromeProcesses` | {'int': 3290} |
| `chromeProfiles` | {'int': 3290} |
| `chromeRendererMaxPssKb` | {'int': 3290} |
| `chromeRendererPssKb` | {'int': 3290} |
| `chromeRenderers` | {'int': 3290} |
| `chromeTabs` | {'int': 3290} |
| `chromeTabsProbedProfiles` | {'int': 3290} |
| `chromeUtilityPssKb` | {'int': 3290} |
| `desktopPssKb` | {'int': 3290} |
| `hostPssKb` | {'int': 3290} |
| `kind` | {'str': 3290} |
| `memAvailableKb` | {'int': 3290} |
| `memTotalKb` | {'int': 3290} |
| `otherPssKb` | {'int': 3290} |
| `processes` | {'int': 3290} |
| `pssFallbackProcesses` | {'int': 3290} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
